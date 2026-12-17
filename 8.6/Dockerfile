FROM php:8.6.0-apache
RUN a2enmod rewrite && a2enmod headers

# Silences "Could not reliably determine the server's fully qualified domain name"
RUN echo 'ServerName localhost' > /etc/apache2/conf-available/servername.conf && \
    a2enconf servername

RUN apt-get update && apt-get install -y \
    vim \
    git \
    curl \
    zip \
    unzip \
    zlib1g-dev \
    libzip-dev \
    libfreetype6-dev \
    libjpeg62-turbo-dev \
    libpng-dev \
    libwebp-dev \
    libicu-dev \
    libonig-dev \
    sendmail \
    && rm -rf /var/lib/apt/lists/*

# composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# sendmail
RUN echo "sendmail_path=/usr/sbin/sendmail -t -i" >> /usr/local/etc/php/conf.d/sendmail.ini
RUN sed -i '/#!\/bin\/sh/aservice sendmail restart' /usr/local/bin/docker-php-entrypoint
RUN sed -i '/#!\/bin\/sh/aecho "$(hostname -i)\t$(hostname) $(hostname).localhost" >> /etc/hosts' /usr/local/bin/docker-php-entrypoint

# GD (with WebP)
RUN docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp && \
    docker-php-ext-install gd

# php database
RUN docker-php-ext-install pdo_mysql && \
    docker-php-ext-install mysqli && \
    docker-php-ext-enable mysqli && \
    docker-php-ext-configure intl && \
    docker-php-ext-install intl

# php libs
# exif - photo orientation from phones; bcmath - arbitrary precision math (e.g. google/photos-library)
# mbstring - not included in the official php:8.6 image (it was in 8.5); needs libonig-dev
# OPcache is compiled into PHP 8.6, so it is not installed as an extension.
RUN docker-php-ext-install zip exif bcmath mbstring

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
