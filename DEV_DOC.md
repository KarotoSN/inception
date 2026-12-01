# Developer Documentation — Inception

## Setting Up the Environment from Scratch

### Prerequisites

* A Linux Virtual Machine (Debian / `debian:bookworm` target environment) with `sudo` access.
* `docker` and the `docker compose` plugin installed and active.
* `make` and `git` installed.
* Local DNS mapping in `/etc/hosts` pointing `aarab.42.fr` to `127.0.0.1`.

### Configuration Files & Environment Variables

* **`srcs/.env`**: Required at runtime and ignored by Git (`.gitignore`). Must be placed in `srcs/.env` before running `make`, defining:
  * `DOMAIN_NAME=aarab.42.fr`
  * MariaDB settings: `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`
  * WordPress settings: `WP_ADMIN_USER`, `WP_ADMIN_PASSWORD`, `WP_ADMIN_EMAIL`, `WP_USER_LOGIN`, `WP_USER_PASSWORD`, `WP_USER_EMAIL`
* **Service configurations (`srcs/requirements/`)**:
  * `mariadb/conf/50-server.cnf`: Sets `bind-address = 0.0.0.0` so MariaDB listens on all interfaces inside the `inception` Docker network on port `3306`.
  * `nginx/conf/nginx.conf`: Listens solely on port `443 ssl` (`TLSv1.2 TLSv1.3`), loads `/etc/nginx/ssl/inception.crt` and `inception.key`, sets `root /var/www/wordpress`, and proxies `.php` requests to `wordpress:9000` via FastCGI.
  * `wordpress/conf/www.conf`: Configures PHP-FPM (`www-data`) to listen on TCP port `9000` with `clear_env = no`.

## Building and Launching the Project

* Running `make` (or `make up`) at the repository root performs two actions:
  1. Creates the host persistence directories `/home/aarab/data/mariadb` and `/home/aarab/data/wordpress`.
  2. Executes `docker compose -f ./srcs/docker-compose.yml up -d --build`.
* Each service builds its own image from `debian:bookworm` via its dedicated `Dockerfile` (`mariadb`, `wordpress`, `nginx`) and runs its primary process in the foreground as PID 1 (`exec mysqld`, `exec /usr/sbin/php-fpm8.2 -F`, `nginx -g "daemon off;"`).
* During startup, `srcs/requirements/wordpress/tools/init.sh` waits until MariaDB responds to SQL queries before running WP-CLI (`wp core download`, `wp config create`, `wp core install`, `wp user create`) if `/var/www/wordpress/wp-config.php` does not yet exist.

## Managing Containers, Networks, and Volumes

* **List running containers**:
  ```bash
  docker ps
  ```
* **List built images**:
  ```bash
  docker images
  ```
* **Inspect the bridge network**:
  ```bash
  docker network ls
  docker network inspect srcs_inception
  ```
* **Inspect volumes**:
  ```bash
  docker volume ls
  docker volume inspect srcs_mariadb_vol srcs_wordpress_vol
  ```
* **View service logs**:
  ```bash
  docker logs mariadb
  docker logs wordpress
  docker logs nginx
  ```
* **Lifecycle targets (`Makefile`)**: `make down`, `make clean`, `make fclean`, `make re`.

## Data Storage and Persistence

* Persistent storage is backed by two named volumes defined in `srcs/docker-compose.yml` (`mariadb_vol` and `wordpress_vol`) configured with `driver: local`, `type: 'none'`, and `o: 'bind'`:
  * **`/home/aarab/data/mariadb`** $\rightarrow$ mounted at `/var/lib/mysql` in `mariadb` (stores database tables and InnoDB data).
  * **`/home/aarab/data/wordpress`** $\rightarrow$ mounted at `/var/www/wordpress` in both `wordpress` and `nginx` (stores WordPress core files, themes, uploads, and `wp-config.php`).
* Combined with `restart: unless-stopped` on all services, application data and container states persist across `make down`, container crashes, and VM reboots until explicitly cleared with `make fclean`.