# Migrating services

The following guides are made to assist in migration from one version to another
version of the particular technology.  
You can easily navigate between each guides using the following:

- [Moodle](#moodle)
- {some other tech}

## Moodle

Congratulations! We have finally decided to bump up the Moodle version.

> Note: The following guide is made in the case where you have to upgrade your
> Ubuntu version AND your Moodle version, if for some reason the current ubuntu
> version fails to support the php version. In all other cases, the
> [documentation provided by moodle](https://docs.moodle.org/501/en/Upgrading)
> must be referred (URL: https://docs.moodle.org/501/en/Upgrading; make sure to
> refer to the current version).

To make sure that things don't break, it is highly suggested to backup both the
Container image and the data that is being mounted to the container images.

### How to backup?

These are directives that were commonly used when
[Atharv Garg](https://github.com/MarkVI2) was the student admin.

> <details open>
> <summary>Backing up a container </summary>
>
> Ideally, you really must not backup the entire docker container but if you are
> doing something destructive or sensitive then the following setup might be
> helpful.
>
> ```bash
> # TODO: fill in super important command sequence
> ```

</details>

> <details open>
> <summary>Mounted Volumes/Directories</summary>
>
> Doing this is rather simple:
>
> ```bash
> # figure out which directories/volumes are associated with a container
> docker inspect -f '{{ range .Mounts }}{{ .Type }}: {{ .Source }} -> {{ .Destination }}{{ println }}{{ end }}' [container_name]
>
> # then at the destination directories do
> cp -r /path/to/dir /path/to/backup
>
> # It is a good idea to take a note of these directories for the upgrade
> ```

</details>

---

### Progressing with the upgrade

An unfortunate thing with moodle is that it is imperative to do gradual(or
increamental) upgrades rather than big version upgrades. So it is always
recommended to be up to date with the latest version that does not break any
other softwares we are running along side moodle.  
For example:  
To upgrade from `401_STABLE` to `501_STABLE`, you must first upgrade to
`405_STABLE` and then upgrade the `405_STABLE` to `501_STABLE`.

To ease the upgrade process, I (Atharv Garg) have also centralised/made few
things user friendly. This includes:

- Deploying using Docker Compose
- Automated startup scripts that ensure no downtime
- Logging by default to keep a track of errors using `docker logs`.

The files/code/idea behind these can either be found within the repository or
over here as codeblocks.  
Anyhow, coming back to the subject of interest, the following are the steps to
upgrade your old container to a new one:

1. Create directories which are to be mounted in the `/opt` directory of the
   server. This is done so that when the directory is mounted there are no
   read/write/execute issues faced by MariaDB or any other php interface.
   Further, new directories must be created so that the docker container can
   identify its own unique directory which it has access to.
2. Update the permissions and ownership of the directories made such that they
   match the requirement posed by moodle. The things to note are `moodledata` is
   owned by `www-data` and the `database folder` is owned by `mysql`.

```bash
sudo chown -R www-data:www-data /path/to/moodledata/
sudo chmod 0755 /path/to/moodledata/
sudo chown -R mysql:mysql /path/to/MySQL_database_files/
sudo chmod 0755 /path/to/MySQL_database_files/
# use ls -la diligently to verify that both the folder
# and the files within the folders(if any) have the right ownership and permissions

# copy the legacy moodledata and user database into the created folders.
cp -r /path/to/old/moodledata /path/to/NEW/moodledata
cp -r /path/to/old/user_database /path/to/NEW/user_database

# NOTE: While copying the data you must stop the
# running instance of Moodle to make sure that there is
# no data corruption performed by Moodle.
# After the copy also ensure that the ownerships and permissions hold
```

3. Once you are done with this, your next steps are to install and create a new
   docker container with the latest version of Ubuntu (I prefer using the
   `Dockerfile` and the `docker-compose.yml` file mentioned below).

```bash
touch Dockerfile docker-compose.yml entrypoint.sh
chmod +x entrypoint.sh
```

<strong>Dockerfile</strong>:

```plaintext
FROM ubuntu:latest

# 1. System Setup
ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=UTC
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 2. Install Dependencies (Using PHP 8.3 is fine for Moodle 4.5)
RUN apt-get update && apt-get install -y \
    apache2 \
    mariadb-server \
    mariadb-client \
    libapache2-mod-php8.3 \
    php8.3 \
    php8.3-fpm \
    php8.3-mysql \
    php8.3-gd \
    php8.3-curl \
    php8.3-xml \
    php8.3-mbstring \
    php8.3-zip \
    php8.3-soap \
    php8.3-intl \
    php8.3-bcmath \
    git \
    unzip \
    curl \
    supervisor \
    && rm -rf /var/lib/apt/lists/*

# 3. Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# 4. FIX: Set max_input_vars to 5000
RUN sed -i 's/;max_input_vars = 1000/max_input_vars = 5000/' /etc/php/8.3/apache2/php.ini
RUN sed -i 's/;max_input_vars = 1000/max_input_vars = 5000/' /etc/php/8.3/cli/php.ini

# 5. Apache Configuration (LEGACY PATH for Moodle 4.5)
# Note: We point to /var/www/moodle, NOT /var/www/moodle/public
RUN sed -i 's|/var/www/html|/var/www/moodle|g' /etc/apache2/sites-available/000-default.conf
RUN a2enmod rewrite

# 6. Install Moodle 4.5 Code
WORKDIR /var/www
RUN rm -rf html
RUN git clone -b MOODLE_405_STABLE git://git.moodle.org/moodle.git moodle

# 7. Run Composer
WORKDIR /var/www/moodle
RUN composer install --no-dev --optimize-autoloader

# 8. Permissions Setup
RUN chown -R root:root /var/www/moodle
RUN chmod -R 755 /var/www/moodle
RUN mkdir -p /var/www/moodledata && chown -R www-data:www-data /var/www/moodledata

# 9. Setup DB Socket Directory
RUN mkdir -p /var/run/mysqld && chown -R mysql:mysql /var/run/mysqld

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 80
CMD ["/usr/local/bin/entrypoint.sh"]
```

<strong>docker-compose.yml:</strong>

> <strong>NOTE:</strong> remember to change the volume directory as necessary.
> The content before the colon is a location on the server and the content after
> is the location in the docker container. Also take a note of the port you want
> new moodle to serve on.

```yaml
services:
  moodle5:
    build: .
    container_name: moodle_new
    ports:
      - "12346:80" # DIFFERENT PORT THAN PREVIOUS DEPLOYMENT
    volumes:
      - ./moodledata:/var/www/moodledata
      - ./user_database:/var/lib/mysql
    restart: unless-stopped
```

<strong>entrypoint.sh:</strong>

> <strong>Note</strong>: change `DB_PASSWORD` to your desired DB_PASSWORD,
> `$CFG->wwwroot` mentions the website url, and any other configuration you deem
> necessary. The database username is `moodleuser` (change this if necessary).

```sh
#!/bin/bash
set -e

# --- CONFIGURATION VARIABLES ---
# Change the password here to update it everywhere
DB_PASSWORD="password"
# -------------------------------

echo "--- Starting Monolithic Moodle Container ---"

# --- PART 1: Database Initialization ---
if [ -z "$(ls -A /var/lib/mysql)" ] || [ ! -d "/var/lib/mysql/mysql" ]; then
    echo "[DB] Database directory is empty or corrupt. Initializing..."
    chown -R mysql:mysql /var/lib/mysql
    mariadb-install-db --user=mysql --datadir=/var/lib/mysql > /dev/null
fi

# Start MariaDB
echo "[DB] Starting MariaDB Server..."
service mariadb start

# Wait for DB to be alive
while ! mysqladmin ping --silent; do
    echo "Waiting for MariaDB..."
    sleep 2
done

# Create Moodle Database and User
# Uses the $DB_PASSWORD variable
echo "[DB] configuring User and Database..."
mysql -u root <<-EOSQL
    CREATE DATABASE IF NOT EXISTS moodle DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    CREATE USER IF NOT EXISTS 'moodleuser'@'localhost' IDENTIFIED BY '${DB_PASSWORD}';
    GRANT ALL PRIVILEGES ON moodle.* TO 'moodleuser'@'localhost';
    FLUSH PRIVILEGES;
EOSQL

# --- PART 2: Auto-Generate config.php ---
CONFIG_PATH="/var/www/moodle/config.php"

if [ ! -f "$CONFIG_PATH" ]; then
    echo "[Moodle] config.php not found. Generating default config..."
    cat <<EOF > $CONFIG_PATH
<?php
unset(\$CFG);
global \$CFG;
\$CFG = new stdClass();

\$CFG->dbtype    = 'mariadb';
\$CFG->dblibrary = 'native';
\$CFG->dbhost    = 'localhost';
\$CFG->dbname    = 'moodle';
\$CFG->dbuser    = 'moodleuser';
\$CFG->dbpass    = '${DB_PASSWORD}';
\$CFG->prefix    = 'mdl_';
\$CFG->dboptions = array (
  'dbpersist' => 0,
  'dbport' => '',
  'dbsocket' => '',
  'dbcollation' => 'utf8mb4_unicode_ci',
);

\$CFG->wwwroot   = 'https://euclid-mu.in';
\$CFG->dataroot  = '/var/www/moodledata';
\$CFG->admin     = 'admin';
// comment the below line if you are not serving on a TLS/SSL encrypted domain
\$CFG->sslproxy = 1;

\$CFG->directorypermissions = 0777;

require_once(__DIR__ . '/lib/setup.php');
EOF

    chown root:www-data $CONFIG_PATH
    chmod 644 $CONFIG_PATH
    echo "[Moodle] config.php created successfully."
fi

# --- PART 3: Runtime Permissions Fix ---
echo "[System] Fixing ownership of moodledata..."
chown -R www-data:www-data /var/www/moodledata

# --- PART 4: Start Web Server ---
echo "[System] Starting Apache..."
service apache2 start && tail -f /var/log/apache2/access.log
```

> <strong>NOTE:</strong> It is absolutely important that you <strong>DO
> NOT</strong> try to access the new-ly installed Moodle using the web
> interface.

After creating the above files,

```bash
docker compose up -d --build moodle5
docker logs -f moodle_new
# press ctrl+c to exit out of the logs

docker exec moodle_new php /var/www/moodle/admin/cli/upgrade.php --non-interactive --allow-unstable
```

Yay! Now we have completed the increamental upgrade that was required for us to
bump the version.

> In the case of any failures, you must clean the mounted volumes/directories
> that have been created using `rm -rf` and copy over the data once again
> (because the data gets corrupted by moodle).

> In case of database not starting up, you can try spawning a shell within the
> container and then running the following commands (given that we keep on using
> MariaDB):

```bash
mariadb-upgrade -u root -p
or
mariadb-upgrade -u moodleuser -p

<enter password when prompted>
```

Once you are done running that and the `upgrade.php` scripts shows a success
message that reads:

```plaintext
Command line upgrade from 4.1.22+ (Build: 20251212) (2022112822.01) to 4.5.8+ (Build: 20251219) (2024100708.02) completed successfully.
```

or similar, update the `Dockerfile` to the one below (you can save the previous
Dockerfile as `Dockerfile.bak`):

```plaintext
FROM ubuntu:latest

# 1. System Setup (Non-interactive, Timezone Fix)
ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=UTC
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 2. Install Dependencies (Apache, MariaDB, PHP 8.3)
RUN apt-get update && apt-get install -y \
    apache2 \
    mariadb-server \
    mariadb-client \
    libapache2-mod-php8.3 \
    php8.3 \
    php8.3-fpm \
    php8.3-mysql \
    php8.3-gd \
    php8.3-curl \
    php8.3-xml \
    php8.3-mbstring \
    php8.3-zip \
    php8.3-soap \
    php8.3-intl \
    php8.3-bcmath \
    git \
    unzip \
    curl \
    supervisor \
    && rm -rf /var/lib/apt/lists/*

# 3. Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# 4. FIX: Set max_input_vars to 5000 in PHP Config (Prevents the install error)
RUN sed -i 's/;max_input_vars = 1000/max_input_vars = 5000/' /etc/php/8.3/apache2/php.ini
RUN sed -i 's/;max_input_vars = 1000/max_input_vars = 5000/' /etc/php/8.3/cli/php.ini

# 5. Apache Configuration (Secure Public Folder for Moodle 5.1)
RUN sed -i 's|/var/www/html|/var/www/moodle/public|g' /etc/apache2/sites-available/000-default.conf
RUN a2enmod rewrite

# 6. Install Moodle Code
WORKDIR /var/www
RUN rm -rf html
RUN git clone -b MOODLE_501_STABLE git://git.moodle.org/moodle.git moodle

# 7. Run Composer (Required for Moodle 5.1)
WORKDIR /var/www/moodle
RUN composer install --no-dev --optimize-autoloader

# 8. Permissions Setup
# Code is owned by ROOT (Secure), Data is owned by WWW-DATA
RUN chown -R root:root /var/www/moodle
RUN chmod -R 755 /var/www/moodle
RUN mkdir -p /var/www/moodledata && chown -R www-data:www-data /var/www/moodledata

# 9. Setup DB Socket Directory (Prevents "Can't connect to socket" errors)
RUN mkdir -p /var/run/mysqld && chown -R mysql:mysql /var/run/mysqld

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 80
CMD ["/usr/local/bin/entrypoint.sh"]
```

The only changes that are actually made to the dockerfile are the
`moodle version` you are installing and the `directories` you are installing it
in.

Next, you must run the following commands as is:

```bash
docker compose up -d --build moodle5
docker logs -f moodle_new
# press ctrl+c to exit out of the logs

docker exec moodle_new php /var/www/moodle/admin/cli/upgrade.php --non-interactive --allow-unstable
```

This way you will finally upgrade to a newer version and will be greeted with
the following message:

```plaintext
Command line upgrade from 4.5.8+ (Build: 20251219) (2024100708.02) to 5.1.1+ (Build: 20251219) (2025100601.03) completed successfully.
```

> In the case where `upgrade.php` is inaccessible due to some reason, you can
> try spawning a shell within the docker container and then running the script
> with the following options like so:
>
> ```bash
> docker exec -it moodle_new /bin/bash
> php admin/cli/upgrade.php --non-interactive --allow-unstable
> ```

Hopefully you copied the moodledata and the user_database before updating the
Dockerfile. In the case you did not, you must perform all of the above steps
once again in the correct order and make sure you read every content provided in
the guide.

4. Now since we are done with the upgrade and we have the latest Moodle running
   on the latest Ubuntu (it may be a good idea to run `apt update` within the
   container), we will now reroute Caddy to serve this application to the world!

   To do so you simply must navigate to your `Caddyfile` on the server and make
   the following changes:

   ```bash
   vim /etc/caddy/Caddyfile

   #change to be made
   reverse-proxy 12346 # or the port that you are serving the Moodle instance on
   ```

5. As part of the cleanup process, it is a good idea to purge the cache like so:

```bash
docker exec moodle_new php /var/www/moodle/public/admin/cli/purge_caches.php
```

### Cleanup

Once you are confident that everything works, you can cleanup the old docker
container like so:

```bash
docker container stop old_container_id
docker container rm old_container_id

docker images
docker images rm old_images

# removes all networks that are not attached to any containers
docker network prune -f
```

---

## Some other fancy tech
