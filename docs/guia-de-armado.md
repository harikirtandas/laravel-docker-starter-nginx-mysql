# Starter: Laravel + Docker (Nginx + PHP-FPM + MySQL)

Repo plantilla para crear proyectos Laravel dockerizados con una arquitectura cercana a producción: Nginx como servidor web, PHP-FPM procesando el código, y MySQL como base de datos persistente.

## Filosofía

Igual que la versión SQLite: el repo **no contiene Laravel**, solo el andamiaje Docker. Laravel se genera con un comando, siempre en su última versión estable.

## Diferencias clave frente a la versión de un solo contenedor

- PHP pasa de `cli` a `fpm`: ya no sirve páginas por sí mismo, solo procesa `.php`. Nginx recibe el HTTP y se lo pasa por el puerto 9000.
- La raíz web es `public/`, no la raíz del proyecto. Es lo que evita que se pueda leer el `.env` desde el navegador.
- MySQL necesita `healthcheck`: tarda unos segundos en aceptar conexiones, y las migraciones fallan si corren antes de que esté lista.

---

## 1. Estructura del repo

```
laravel-docker-starter-mysql/
├── .gitignore
├── docker/
│   ├── Dockerfile
│   └── nginx/
│       └── default.conf
├── docker-compose.yml
├── Makefile
├── CLAUDE.md
└── README.md
```

## 2. Crear los archivos

```bash
mkdir laravel-docker-starter-mysql && cd laravel-docker-starter-mysql
mkdir -p docker/nginx
```

### `docker/Dockerfile`

```dockerfile
FROM php:8.4-fpm

RUN apt-get update && apt-get install -y \
    libzip-dev unzip git \
    && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-install pdo_mysql bcmath zip

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
```

Sin `CMD`: la imagen `php-fpm` ya arranca el proceso FPM sola.

### `docker/nginx/default.conf`

```nginx
server {
    listen 80;
    root /var/www/html/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

`try_files ... /index.php?$query_string` es lo que hace funcionar el routing de Laravel. `fastcgi_pass app:9000` usa el nombre del servicio de Compose como hostname — Docker resuelve el DNS interno solo.

### `docker-compose.yml`

```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile
    volumes:
      - ./src:/var/www/html
    environment:
      DB_CONNECTION: mysql
      DB_HOST: mysql
      DB_PORT: 3306
      DB_DATABASE: laravel
      DB_USERNAME: laravel
      DB_PASSWORD: secret
    depends_on:
      mysql:
        condition: service_healthy

  nginx:
    image: nginx:alpine
    ports:
      - "${APP_PORT:-8000}:80"
    volumes:
      - ./src:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app

  mysql:
    image: mysql:8
    environment:
      MYSQL_DATABASE: laravel
      MYSQL_USER: laravel
      MYSQL_PASSWORD: secret
      MYSQL_ROOT_PASSWORD: secret
    ports:
      - "${DB_PORT:-3306}:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-psecret"]
      interval: 5s
      retries: 10

volumes:
  mysql-data:
```

Notas:

- **Nginx también monta `./src`**: necesita leer archivos estáticos (CSS, imágenes) directamente, sin pasar por PHP.
- **`mysql-data` es un volumen nombrado**: la base sobrevive a `docker compose down`. Solo se borra con `docker compose down -v`.
- **El puerto 3306 está expuesto**: podés conectar TablePlus desde la Mac a `127.0.0.1:3306`, usuario `laravel`, password `secret`.
- **Las credenciales de MySQL van en `environment:` del servicio `app`, no en el `.env`**: Laravel usa `phpdotenv`, que prioriza las variables de entorno reales del sistema por sobre lo que haya escrito en `.env`. Como Docker Compose inyecta ese `environment:` como variables de entorno reales dentro del contenedor, no hace falta tocar el `.env` para nada — Laravel las toma solas. Esto evita mantener la config de la base en dos lugares (el `.env` generado por Composer y el `docker-compose.yml`) y elimina el riesgo de que un `sed` no matchee una línea o que ambas copias queden desincronizadas con el tiempo. El `.env` que genera `composer create-project` queda con los valores de SQLite comentados/por defecto, y simplemente no se usan para la conexión a la base.

### `Makefile`

> ⚠️ La indentación de cada línea de comando debe ser con **TAB**, no espacios.

```makefile
.PHONY: install up down shell mysql fresh logs

install:
	@mkdir -p src
	@if [ ! -f src/artisan ]; then \
		echo "==> src/ vacío: creando proyecto Laravel..."; \
		docker run --rm -v "$(PWD)/src":/app -w /app composer:latest \
			create-project laravel/laravel . ; \
	elif [ ! -d src/vendor ]; then \
		echo "==> Proyecto existente sin vendor/: instalando dependencias..."; \
		docker run --rm -v "$(PWD)/src":/app -w /app composer:latest install; \
		[ -f src/.env ] || cp src/.env.example src/.env; \
	else \
		echo "==> Proyecto ya instalado, solo levantando."; \
	fi
	docker compose up -d --build
	docker compose exec app php artisan migrate
	@echo "Listo -> http://localhost:8000"

up:
	docker compose up -d

down:
	docker compose down

shell:
	docker compose exec app bash

mysql:
	docker compose exec mysql mysql -ularavel -psecret laravel

fresh:
	@read -p "Esto borra todos los datos. Escribí 'yes' para continuar: " confirm; \
	if [ "$$confirm" = "yes" ]; then \
		docker compose exec app php artisan migrate:fresh --seed; \
	else \
		echo "Cancelado."; \
	fi

logs:
	docker compose logs -f
```

**Por qué el guard en `install`:** igual razón que en la versión SQLite — `composer create-project` falla si el directorio no está vacío, así que sin el guard un `make install` repetido (por ejemplo tras un corte a mitad de camino) te deja varado. El guard distingue tres casos: proyecto inexistente (crear desde cero), proyecto clonado sin `vendor/` (solo `composer install`), o proyecto ya listo (solo levantar). Notá que ya no hace falta tocar el `.env` en ningún caso: las credenciales de MySQL llegan por `environment:` en el `docker-compose.yml` (ver sección anterior), así que el `.env` que trae Laravel de fábrica queda intacto y sin usar para la conexión a la base.

**Ojo con `DB_HOST=mysql`:** dentro de la red de Docker el host es el *nombre del servicio*, no `localhost` — es el error más común al armar esto a mano, tanto si se define en `.env` como en `environment:`.

**Por qué el `read -p` en `fresh`:** `migrate:fresh` dropea todas las tablas. El confirm interactivo previene el accidente real (tipear `make fresh` por reflejo) sin cambiar el hábito muscular del comando. Si no escribís exactamente `yes`, se cancela sin tocar nada.

### `.gitignore`

```
src/
```

### `CLAUDE.md`

```markdown
# Convenciones de este proyecto

- Laravel vive en `src/`, no en la raíz del repo.
- Todo comando de artisan o composer se corre con `docker compose exec app ...`.
- Base de datos: MySQL 8, servicio `mysql`. `DB_HOST` es `mysql`, NUNCA `localhost`
  (dentro de la red de Docker, el host es el nombre del servicio).
- Credenciales de desarrollo: usuario `laravel`, password `secret`, base `laravel`.
- Las credenciales de MySQL se definen en `environment:` del servicio `app` en
  `docker-compose.yml`, NO en `src/.env`. phpdotenv prioriza variables de entorno reales
  por sobre el `.env`, así que Docker Compose las inyecta solas. No edites `src/.env` para
  cambiar la conexión a la base: cambiá el `docker-compose.yml`.
- El volumen `mysql-data` persiste entre reinicios. Solo se borra con `docker compose down -v`.
- No commitear `src/` (ver .gitignore).
```

### `README.md`

```markdown
# Laravel Docker Starter (Nginx + PHP-FPM + MySQL)

Starter con arquitectura cercana a producción: Nginx + PHP-FPM + MySQL 8.

## Requisitos

- Docker Desktop corriendo.
- GitHub CLI (`gh`) si vas a crear proyectos desde este template.

## Crear un proyecto nuevo

\`\`\`bash
gh repo create mi-proyecto --template TU_USUARIO/laravel-docker-starter-mysql --private --clone
cd mi-proyecto
make install
\`\`\`

Abrí http://localhost:8000

## Comandos

| Comando       | Qué hace                                                        |
|---------------|-------------------------------------------------------------------|
| `make install`| Crea el proyecto (si no existe), configura `.env`, levanta y migra |
| `make up`     | Levanta los contenedores                                           |
| `make down`   | Baja los contenedores (la base persiste)                          |
| `make shell`  | Abre una bash dentro del contenedor `app`                         |
| `make mysql`  | Abre un cliente MySQL dentro del contenedor `mysql`               |
| `make fresh`  | Recrea la base de datos (pide confirmación)                       |
| `make logs`   | Sigue los logs en vivo de todos los servicios                     |

## Configuración de la base de datos

Las credenciales de MySQL **no viven en `src/.env`**, viven en `environment:` del
servicio `app` dentro de `docker-compose.yml`. Laravel las toma de ahí porque
`phpdotenv` prioriza variables de entorno reales del sistema por sobre el `.env`.
Para cambiar usuario, password o nombre de base, editá el `docker-compose.yml`
(servicios `app` y `mysql` deben quedar en sync) y corré `docker compose up -d --build`.

## Conectar TablePlus / cliente externo

- Host: `127.0.0.1`
- Puerto: `3306`
- Usuario: `laravel`
- Password: `secret`
- Base: `laravel`

## Troubleshooting

- **502 Bad Gateway**: Nginx arrancó antes que PHP-FPM. Probá `make down && make up`.
- **Error de conexión a la base en las migraciones**: confirmá que `DB_HOST=mysql` en el `.env`
  (no `localhost`, no `127.0.0.1`).
- **Permisos en `storage/`**: si ves errores de escritura, entrá con `make shell` y corré
  `chmod -R 775 storage bootstrap/cache`.
```

---

## 3. Subir a GitHub

```bash
brew install gh          # si no lo tenés
gh auth login

git init
git add .
git commit -m "Laravel + Docker starter (Nginx + PHP-FPM + MySQL)"
gh repo create laravel-docker-starter-mysql --public --source=. --push
```

## 4. Marcarlo como template

```bash
gh repo edit --template
```

---

## 5. Flujo de uso para cada proyecto nuevo

```bash
gh repo create mi-proyecto --template TU_USUARIO/laravel-docker-starter-mysql --private --clone
cd mi-proyecto
make install
```

Día a día:

```bash
make up        # levantar
make shell     # entrar al contenedor de la app
make mysql     # entrar al cliente MySQL
make down      # apagar todo (la base persiste)
```

Cualquier comando de Artisan o Composer:

```bash
docker compose exec app php artisan make:controller MiControlador
docker compose exec app composer require algun/paquete
```

Para borrar la base completamente (además de la data, ojo):

```bash
docker compose down -v
```

---

## Prompts para Claude CLI

**Generar el starter entero de una:**

> Creá un starter de Laravel dockerizado con Nginx + PHP-FPM + MySQL en esta carpeta. `docker/Dockerfile` basado en `php:8.4-fpm` con extensiones `pdo_mysql`, `bcmath` y `zip`, y Composer copiado desde la imagen oficial. `docker/nginx/default.conf` con root en `/var/www/html/public`, `try_files` para el front controller de Laravel, y `fastcgi_pass app:9000`. `docker-compose.yml` con servicios `app` (con `environment:` inyectando `DB_CONNECTION`, `DB_HOST=mysql`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` directamente — NO tocar el `.env` del proyecto, phpdotenv prioriza variables de entorno reales), `nginx` (puerto vía `APP_PORT`, default 8000, bind mount de `./src` en ambos) y `mysql:8` con named volume y healthcheck de `mysqladmin ping`, con `app` dependiendo de `service_healthy`. `Makefile` con targets `install` (con guard de tres ramas: crear si no existe `src/artisan`, `composer install` si existe pero falta `vendor/`, solo levantar si ya está listo — sin ningún paso de edición del `.env`), `up`, `down`, `shell`, `mysql`, `fresh` (con `read -p` pidiendo escribir 'yes' antes de correr `migrate:fresh`) y `logs`. `.gitignore` que ignore `src/`. Agregá `CLAUDE.md` documentando que Laravel vive en `src/`, que `DB_HOST` es `mysql` y no `localhost`, que las credenciales de la base viven en `environment:` del `docker-compose.yml` y no en `src/.env`, y que el volumen `mysql-data` persiste salvo `down -v`. Laravel no se commitea.

**Migrar un proyecto de la versión SQLite a esta:**

> Tengo un proyecto Laravel corriendo con el starter de un solo contenedor + SQLite. Quiero migrarlo a esta arquitectura de Nginx + PHP-FPM + MySQL sin perder los datos. Ayudame a: exportar los datos actuales de SQLite, armar la estructura de Nginx y MySQL sobre el `docker-compose.yml` existente, y escribir un seeder o script de importación para volcar los datos a MySQL.
