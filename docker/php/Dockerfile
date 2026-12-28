# Remplacez 8.3-fpm par l'image PHP que vous utilisez actuellement (ex: 8.2-apache, 8.3-cli...)
FROM php:8.3-fpm

# Installation de git et unzip (requis par Composer pour télécharger les paquets)
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libzip-dev \
    && docker-php-ext-install zip

# Installation de Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Dossier de travail dans le conteneur
WORKDIR /var/www/html
