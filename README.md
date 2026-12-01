*This project has been created as part of the 42 curriculum by aarab.*

# Inception - 42cursus

## Description

The **Inception** project is designed to deepen your understanding of **Docker** by building custom Docker images and orchestrating them with **Docker Compose**. You will set up a self-contained infrastructure composed of dedicated services—including **NGINX**, **WordPress with php-fpm**, and **MariaDB**—while following strict security rules and Docker best practices.

## Project Objectives & Architecture

The goal of this project is to configure and deploy a containerized service architecture inside a virtual machine (`debian:bookworm`), with each service running in its own dedicated container:

1. **NGINX**: A Docker container running NGINX with **TLSv1.2** or **TLSv1.3** only as the single entry point on port `443`.

2. **WordPress + php-fpm**: A Docker container running **WordPress** and **php-fpm** (without NGINX), provisioned via WP-CLI.

3. **MariaDB**: A Docker container running **MariaDB** (without NGINX) to host the WordPress database (`wordpress_db`).

4. **Docker Volumes**:

   * A volume (`mariadb_vol`) for the WordPress database stored in `/home/aarab/data/mariadb`.

   * A volume (`wordpress_vol`) for the WordPress website files stored in `/home/aarab/data/wordpress`.

5. **Docker Network**: A custom bridge network (`inception`) interconnecting all containers so they communicate by service name.

### Technical Design Choices & Comparisons

* **Virtual Machines vs Docker**: A Virtual Machine virtualizes hardware via a hypervisor and runs a complete guest OS with its own kernel, consuming significant RAM and CPU. Docker containers share the host Linux kernel while isolating processes, filesystems, and networks through Linux namespaces and cgroups, making them lightweight and fast to start.

* **Secrets vs Environment Variables**: Environment variables (loaded here from `srcs/.env`) configure runtime behavior across containers cleanly, whereas dedicated secret files restrict sensitive credentials from appearing in process environments or inspection outputs. To prevent leaks, `srcs/.env` is kept strictly local and ignored via `.gitignore`.

* **Docker Network vs Host Network**: A custom `bridge` network isolates container communication on a private virtual network with internal DNS resolution (`mariadb`, `wordpress`, `nginx`) and exposes only port `443:443` to the host. Using `network: host` removes network isolation by binding containers directly to the host's network interfaces and is strictly forbidden.

* **Docker Volumes vs Bind Mounts**: Standard Docker volumes are managed internally under `/var/lib/docker/volumes`, whereas bind mounts map an explicit host path into containers. This project configures named volumes using `driver: local`, `type: 'none'`, and `o: 'bind'` targeting `/home/aarab/data/mariadb` and `/home/aarab/data/wordpress` for direct host persistence.

## Prerequisites

* Mandatory use of **Docker Compose** (`srcs/docker-compose.yml`) orchestrated from the root `Makefile`.

* Each service isolated in its own container with a custom `Dockerfile` built from `debian:bookworm` (no pre-built service images or `:latest` tags).

* Use of environment variables (`srcs/.env` excluded from Git via `.gitignore`).

* Execution inside a **Virtual Machine** with domain resolution (`aarab.42.fr` pointing to `127.0.0.1` in `/etc/hosts`).

## Main Features

* **Secure NGINX Entry Point**: Configured to accept only **TLSv1.2** or **TLSv1.3** connections on port `443` using a self-signed certificate, while leaving HTTP port `80` closed and forwarding PHP requests to WordPress (`wordpress:9000`) via FastCGI.

* **WordPress User Configuration**: Provisions two WordPress accounts (`bossman` as administrator and `Pablo` as author), ensuring the administrator username does not contain `admin` or `Admin`.

* **No Passwords in Dockerfiles**: Sensitive credentials and configuration values are stored locally in `srcs/.env` (never committed to Git) and injected at runtime.

* **Clean Process Management (PID 1)**: All containers run their main daemon directly in the foreground (`exec mysqld`, `exec php-fpm8.2 -F`, `nginx -g "daemon off;"`) without infinite loops (`tail -f`, `sleep infinity`).

## Instructions

1. **Configure local domain resolution** in `/etc/hosts`:

   ```
   echo "127.0.0.1 aarab.42.fr" | sudo tee -a /etc/hosts
   ```

2. **Create your local environment file** at `srcs/.env` (ignored by Git) containing your domain, database, and WordPress credentials.

3. **Build and start the stack** from the repository root:

   ```
   make
   ```

4. **Access the website** at `https://aarab.42.fr` (accept the self-signed certificate warning in your browser) and the admin dashboard at `https://aarab.42.fr/wp-admin`.

5. **Manage the lifecycle** using the `Makefile` targets:

   * `make down`: Stop and remove containers and the network.

   * `make clean`: Stop containers and prune unused Docker resources.

   * `make fclean`: Full reset (removes containers, volumes, and `/home/aarab/data/*`).

   * `make re`: Rebuild the entire stack from scratch.

## Resources

* 42 Inception Notes & Tips (`inception.cluzet.fr`): https://inception.cluzet.fr/

* *Docker expliqué en 5 minutes* (Bande de Codeurs): https://youtu.be/mspEJzb8LC4?si=1krjXQQ5YxXd3By1

* *Déployer un environnement DOCKER avec Dockerfile et Docker compose* (Bande de Codeurs): https://youtu.be/ES4BcZcsBdU?si=baJVjC1pnbJ_HRvV

* Docker Documentation: https://docs.docker.com/

* Docker Compose Documentation: https://docs.docker.com/compose/

### AI Usage

AI tools were occasionally used as a learning aid to clarify specific Docker concepts (such as PID 1 behavior and network isolation), double-check syntax on configuration files, and help proofread the Markdown documentation.