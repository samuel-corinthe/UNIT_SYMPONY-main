# Projet Symfony - Les bases

## Objectif

Installation d'un environnement Symfony sous Docker avec accès à :

* Symfony
* MySQL
* Adminer
* phpMyAdmin

---

## Vérification des prérequis

### Docker

Vérification de l'installation de Docker :

```bash
docker --version
docker compose version
```

![Installation Docker](./UNIT_SYMPONY-main/capture-ecran/docker-install.png)

### Composer

Vérification de l'installation de Composer :

```bash
composer --version
```

![Installation Composer](./UNIT_SYMPONY-main/capture-ecran/composer-intall.png)

---

## Création du projet

Création du dossier `UNIT_SYMFONY`.

Mise en place des fichiers :

* docker-compose.yaml
* Dockerfile
* nginx/default.conf

Ces fichiers permettent de créer les conteneurs nécessaires au projet :

* PHP-FPM
* Nginx
* MySQL
* Adminer
* phpMyAdmin

---

## Installation de Symfony

Installation de Symfony dans le dossier du projet :

```bash
composer create-project symfony/skeleton .
```

Démarrage des conteneurs :

```bash
docker compose up -d
```

Accès au conteneur :

```bash
docker exec -it symfony_app bash
```

---

## Interfaces disponibles

### Symfony

Application disponible sur :

```text
http://localhost:8080
```

![Welcome Symfony](./UNIT_SYMPONY-main/capture-ecran/welcome-symfony.png)

### Adminer

Accessible sur :

```text
http://localhost:8081
```

![Adminer](./UNIT_SYMPONY-main/capture-ecran/adminer.png)

### phpMyAdmin

Accessible sur :

```text
http://localhost:8082
```

![phpMyAdmin](./UNIT_SYMPONY-main/capture-ecran/phpmyadmin.png)

---

## Configuration de la base de données

Ajout de la variable DATABASE_URL dans le fichier `.env` :

```env
DATABASE_URL="mysql://symfony:symfony@symfony_db:3306/symfony"
```

Cette configuration permet à Symfony de communiquer avec la base de données MySQL du conteneur Docker.

---

## Permissions

Dans le conteneur :

```bash
chown -R www-data:www-data /var/www/html
chmod -R 775 /var/www/html/var
```

Sortie du conteneur :

```bash
exit
```

---

## Résultat

L'environnement Symfony est opérationnel.

Services disponibles :

* Symfony : http://localhost:8080
* Adminer : http://localhost:8081
* phpMyAdmin : http://localhost:8082
