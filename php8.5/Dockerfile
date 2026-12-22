FROM node:24-alpine

LABEL maintainer="e.nechehin <e.nechehin@gmail.com>"

WORKDIR /home/node

RUN apk --no-cache add -U \
    php85 \
    php85-dev \
    php85-common \
    php85-apcu \
    php85-bcmath \
    php85-xmlwriter \
    php85-ctype \
    php85-curl \
    php85-exif \
    php85-fileinfo \
    php85-iconv \
    php85-intl \
    php85-json \
    php85-gmp \
    php85-mbstring \
    php85-openssl \
    php85-pcntl \
    php85-mysqlnd \
    php85-pdo \
    php85-pdo_mysql \
    php85-phar \
    php85-posix \
    php85-session \
    php85-xml \
    php85-xmlreader \
    php85-simplexml \
    php85-sodium \
    php85-xsl \
    php85-zip \
    php85-zlib \
    php85-dom \
    php85-redis \
    php85-fpm \
    php85-tidy \
    php85-tokenizer \
    php85-gd \
    php85-pecl-imagick \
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
    && ln -sf /usr/bin/php85 /usr/bin/php \
    && npm install -g npm@latest \
    && npm install nodemon -g \
    && php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
    && php composer-setup.php \
    && php -r "unlink('composer-setup.php');" \
    && mv composer.phar /usr/local/bin/composer \
    && rm -rf /var/cache/* /tmp/*
