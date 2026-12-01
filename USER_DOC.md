# User Documentation — Inception

## Services Provided by the Stack

When running, this project provides a self-hosted WordPress website accessible over HTTPS:

* **NGINX (`nginx`)**: Acts as the HTTPS reverse proxy and static web server on port `443` (`TLSv1.2` and `TLSv1.3`).
* **WordPress (`wordpress`)**: Runs the WordPress application with PHP 8.2-FPM on internal port `9000`.
* **MariaDB (`mariadb`)**: Hosts the relational database (`wordpress_db`) storing site content, settings, and user accounts on internal port `3306`.

## Starting and Stopping the Project

All management commands are run from the root of the repository via the `Makefile`:

* **Build and start the services**:
  ```bash
  make
  ```
  *(or `make up`)*

* **Stop the containers and remove the network**:
  ```bash
  make down
  ```

* **Stop containers and clean unused Docker images/cache**:
  ```bash
  make clean
  ```

* **Full reset (stops containers, removes volumes, and wipes `/home/aarab/data/*`)**:
  ```bash
  make fclean
  ```

* **Rebuild the entire infrastructure from scratch**:
  ```bash
  make re
  ```

## Accessing the Website and Administration Panel

1. Ensure your local `/etc/hosts` file resolves `aarab.42.fr` to `127.0.0.1`:
   ```bash
   echo "127.0.0.1 aarab.42.fr" | sudo tee -a /etc/hosts
   ```
2. Open **`https://aarab.42.fr`** in your browser.
   * Because the TLS certificate is self-signed, your browser will display a security warning. Accept the risk / proceed to access the website.
3. Open **`https://aarab.42.fr/wp-admin`** (or `https://aarab.42.fr/wp-login.php`) to log in to the WordPress dashboard:
   * **Administrator account**: `bossman`
   * **Author account**: `Pablo`

## Locating and Managing Credentials

* All credentials and domain settings are stored locally in **`srcs/.env`** (excluded from version control via `.gitignore`).
* To update database or WordPress user credentials:
  1. Edit the corresponding variables inside `srcs/.env`.
  2. Run `make fclean && make` to reinitialize the database and WordPress installation with the new values (existing installations are preserved across normal restarts if `wp-config.php` and `/var/lib/mysql/mysql` already exist).
* Inside MariaDB (`wordpress_db.wp_users`), WordPress user passwords are stored exclusively as cryptographic hashes.

## Checking That Services Are Running Correctly

* **Verify container status and port exposure**:
  ```bash
  docker ps
  ```
  All three containers (`nginx`, `wordpress`, `mariadb`) should be `Up`, with only `0.0.0.0:443->443/tcp` published on `nginx`.

* **Verify HTTPS connection**:
  ```bash
  curl -kI https://aarab.42.fr
  ```
  Should return an HTTP `200 OK` or `301`/`302` response over TLS.

* **Verify HTTP (port 80) is closed**:
  ```bash
  curl -I http://aarab.42.fr
  ```
  Should fail with `Connection refused`.

* **Verify database tables and WordPress users**:
  ```bash
  docker exec -it mariadb mariadb -u root -p -e "SHOW DATABASES; SELECT ID, user_login, user_email FROM wordpress_db.wp_users;"
  ```