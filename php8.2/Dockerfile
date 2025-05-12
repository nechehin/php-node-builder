FROM node:18-alpine3.18

LABEL maintainer "e.nechehin <e.nechehin@gmail.com>"

WORKDIR /home/node

RUN apk --no-cache add -U \
    php82 \
    php82-dev \
    php82-common \
    php82-apcu \
    php82-bcmath \
    php82-xmlwriter \
    php82-ctype \
    php82-curl \
    php82-exif \
    php82-fileinfo \
    php82-iconv \
    php82-intl \
    php82-json \
    php82-gmp \
    php82-mbstring \
    php82-opcache \
    php82-openssl \
    php82-pcntl \
    php82-mysqlnd \
    php82-pdo \
    php82-pdo_mysql \
    php82-phar \
    php82-posix \
    php82-session \
    php82-xml \
    php82-xmlreader \
    php82-simplexml \
    php82-xsl \
    php82-zip \
    php82-zlib \
    php82-dom \
    php82-redis \
    php82-fpm \
    php82-tidy \
    php82-tokenizer \
    php82-gd \
    php82-pecl-imagick \
    bash \
    openssh \
    curl \
    wget \
    git \
    rsync \
    sshpass \
    g++ \
    make \
    gifsicle \
    libpng-dev \
    optipng \
    && npm install -g npm@latest \
    && npm install nodemon -g \
    && ln -s /usr/bin/php82 /usr/bin/php \
    && php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
    && php composer-setup.php \
    && php -r "unlink('composer-setup.php');" \
    && mv composer.phar /usr/local/bin/composer \
    && rm -rf /var/cache/* /tmp/*
