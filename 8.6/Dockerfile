FROM php:8.6.0-apache
RUN a2enmod rewrite && a2enmod headers

# Silences "Could not reliably determine the server's fully qualified domain name"
RUN echo 'ServerName localhost' > /etc/apache2/conf-available/servername.conf && \
    a2enconf servername

# PHP extensions
# The -dev libraries are needed only to compile, so they are installed and removed in one layer; the libraries
# the extensions use at run time are kept. An image built on this one that compiles another extension
# has to install the -dev libraries for it.
# gd - with WebP; exif - photo orientation from phones; bcmath - arbitrary precision math (e.g. google/photos-library)
# mbstring - not included in the official php:8.6 image (it was in 8.5)
# OPcache is compiled into PHP 8.6, so it is not installed as an extension.
RUN set -eux; \
    savedAptMark="$(apt-mark showmanual)"; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        zlib1g-dev \
        libzip-dev \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libpng-dev \
        libwebp-dev \
        libicu-dev \
        libonig-dev; \
    docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp; \
    docker-php-ext-install -j"$(nproc)" gd pdo_mysql mysqli intl zip exif bcmath mbstring; \
    apt-mark auto '.*' > /dev/null; \
    apt-mark manual $savedAptMark > /dev/null; \
    ldd "$(php-config --extension-dir)"/*.so \
        | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) next; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' \
        | sort -u | xargs -r dpkg-query --search | awk 'sub(":$", "", $1) { print $1 }' | sort -u \
        | xargs -r apt-mark manual; \
    apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; \
    rm -rf /var/lib/apt/lists/*; \
    # fails when PHP prints a warning, e.g. that an extension misses its library
    err="$(php --version 3>&1 1>&2 2>&3)"; \
    [ -z "$err" ]

# tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    vim \
    xxd \
    less \
    git \
    openssh-client \
    zip \
    unzip \
    sendmail \
    && rm -rf /var/lib/apt/lists/*

# composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# sendmail
RUN echo "sendmail_path=/usr/sbin/sendmail -t -i" >> /usr/local/etc/php/conf.d/sendmail.ini
RUN sed -i '/#!\/bin\/sh/aservice sendmail restart' /usr/local/bin/docker-php-entrypoint
RUN sed -i '/#!\/bin\/sh/aecho "$(hostname -i)\t$(hostname) $(hostname).localhost" >> /etc/hosts' /usr/local/bin/docker-php-entrypoint

# pear/pecl - not included in the official php:8.6 image (it was in 8.5); the installer ships with the PHP source
RUN docker-php-source extract && \
    php -n -d error_reporting=1803 -d memory_limit=-1 /usr/src/php/pear/install-pear-nozlib.phar -d /usr/local/lib/php -b /usr/local/bin && \
    docker-php-source delete && \
    echo 'include_path=".:/usr/local/lib/php"' > /usr/local/etc/php/conf.d/pear.ini && \
    pecl version

# Friendlier command line for "docker exec -it <container> bash": colors, history, aliases.
# Only interactive bash reads this file, so Apache, PHP and scripts are not affected.
RUN cat >> /etc/bash.bashrc <<'EOF'

# UTF-8, so that accented characters can be typed and edited
export LANG="${LANG:-C.UTF-8}"

eval "$(dircolors -b)"
alias ls='ls --color=auto'
alias ll='ls -alFh'
alias grep='grep --color=auto'

shopt -s checkwinsize histappend
# a command starting with a space is left out of the history (passwords)
HISTCONTROL=ignoreboth
HISTSIZE=10000
HISTFILESIZE=20000
if [ "$(id -u)" = 0 ]; then
    user_color=31
    PROMPT_COMMAND='history -a'
else
    user_color=32
    # kept in memory only: the home of www-data is /var/www, next to the web files
    unset HISTFILE
fi
PS1="\[\e[1;${user_color}m\]\u@\h\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]\\$ "
unset user_color

# arrow up/down search the history by what is already typed
bind '"\e[A": history-search-backward'
bind '"\e[B": history-search-forward'
EOF
