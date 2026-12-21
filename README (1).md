# NetInventaire — Application web dynamique (HTTP, PHP, MariaDB)

TP « Applications Client-Serveur et Web » — L2 Réseaux et Télécommunications, ESP/UCAD (Dr Keba GUEYE, 2026-2027).

Petite application web de gestion d'inventaire d'équipements réseau. Un navigateur s'adresse à Apache, qui exécute des scripts PHP, qui interrogent une base MariaDB. Les trois rôles tournent sur une seule machine (VM Ubuntu).

L'application a été construite en deux versions :

- **Version 1** : naïve et volontairement vulnérable, utilisée comme cible des attaques (injection SQL, XSS, entrées non contrôlées, secrets exposés).
- **Version 2** : corrigée (requêtes préparées, validation côté serveur, protection de l'affichage, configuration hors de la racine web, moindre privilège), puis complétée jusqu'au CRUD complet.

> **Ne jamais réutiliser la version 1 telle quelle.** Le code à retenir est celui de la version 2.

## Fonctionnalités (version 2)

| Page | Rôle |
|---|---|
| `formulaire.html` | Formulaire d'ajout d'un équipement (POST vers `ajouter.php`) |
| `ajouter.php` | Contrôle les champs, valide l'IPv4, insère par requête préparée, redirige vers la liste |
| `liste.php` | Affiche tous les équipements, avec les liens Modifier et Supprimer |
| `chercher.php?site=...` | Recherche par site (requête préparée) |
| `modifier.php?id=...` | Formulaire prérempli (GET), mise à jour (POST), gestion du doublon d'IP |
| `supprimer.php` | Suppression d'un équipement, uniquement en POST |

## Arborescence

```
/var/www/html/netinventaire/     racine web (servie par Apache)
├── formulaire.html
├── ajouter.php
├── liste.php
├── chercher.php
├── modifier.php
└── supprimer.php

/var/www/config/                 hors de la racine web (jamais servi)
└── config.php                   connexion MariaDB et identifiants
```

## Prérequis

- Ubuntu avec Apache 2, PHP et l'extension MySQLi, MariaDB.
- Un accès `sudo` (ne pas travailler en session root).

```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php php-mysql mariadb-server
```

## Installation

### 1. Répertoire du TP

```bash
sudo mkdir /var/www/html/netinventaire
sudo chown -R $USER:$USER /var/www/html/netinventaire
```

### 2. Base de données

```bash
sudo mariadb
```

```sql
CREATE DATABASE netinventaire CHARACTER SET utf8mb4;
USE netinventaire;

CREATE TABLE equipements (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  nom         VARCHAR(50)  NOT NULL,
  type        VARCHAR(30)  NOT NULL,
  adresse_ip  VARCHAR(15)  NOT NULL UNIQUE,
  site        VARCHAR(50)  NOT NULL,
  date_ajout  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO equipements (nom, type, adresse_ip, site) VALUES
  ('SW-CORE-01',  'Commutateur', '10.0.0.2',   'Dakar'),
  ('RTR-EDGE-01', 'Routeur',     '10.0.0.1',   'Dakar'),
  ('AP-BIB-03',   'Borne Wi-Fi', '10.0.20.13', 'Thiès'),
  ('FW-DMZ-01',   'Pare-feu',    '10.0.0.254', 'Saint-Louis');
```

### 3. Compte de l'application (moindre privilège)

Le compte ne reçoit que les quatre droits nécessaires, sur cette seule base. Choisis ton propre mot de passe.

```sql
CREATE USER 'netinv_app'@'%' IDENTIFIED BY '<mot_de_passe>';
GRANT SELECT, INSERT, UPDATE, DELETE ON netinventaire.* TO 'netinv_app'@'%';
FLUSH PRIVILEGES;
```

Vérification (les quatre équipements doivent s'afficher) :

```bash
mariadb -u netinv_app -p netinventaire -e "SELECT nom, site FROM equipements;"
```

### 4. Configuration hors de la racine web

```bash
sudo mkdir /var/www/config
sudo cp config.php /var/www/config/config.php
sudo chown root:www-data /var/www/config/config.php
sudo chmod 640 /var/www/config/config.php
```

Le fichier `config.php` contient `$host`, `$user`, `$pass` et `$db`, active les exceptions MySQLi, écrit le détail des erreurs dans le journal Apache et n'affiche qu'un message neutre à l'utilisateur. Chaque script le charge avec :

```php
require "/var/www/config/config.php";
```

### 5. Déploiement des scripts

Copier `formulaire.html`, `ajouter.php`, `liste.php`, `chercher.php`, `modifier.php` et `supprimer.php` dans `/var/www/html/netinventaire/`, puis vérifier la syntaxe :

```bash
php -l ajouter.php && php -l liste.php && php -l chercher.php
php -l modifier.php && php -l supprimer.php
```

## Utilisation

Depuis la VM : <http://localhost/netinventaire/liste.php>

Depuis un autre poste (adapter l'adresse IP de la VM) : `http://192.168.56.20/netinventaire/liste.php`

Observer les échanges HTTP :

```bash
curl -v http://localhost/netinventaire/formulaire.html
curl -v "http://localhost/netinventaire/chercher.php?site=Dakar"
curl -s -o /dev/null --trace-ascii - \
  -d "nom=SW-TEST-02&type=Routeur&adresse_ip=10.0.9.10&site=Dakar" \
  http://localhost/netinventaire/ajouter.php
```

## Sécurité : failles étudiées et corrections

| Faille (attaque) | Correction en version 2 | Principe |
|---|---|---|
| Injection SQL (apostrophe, ligne clandestine, `' OR '1'='1`) | Requêtes préparées (`mysqli_prepare` + `bind_param`) | Séparer le code des données |
| Script stocké, XSS | `htmlspecialchars()` à l'affichage | Protéger chaque donnée affichée |
| Entrées non contrôlées, formulaire contourné | Validation côté serveur (champs obligatoires, `filter_var` IPv4), refus des accès hors POST | Ne jamais faire confiance au client |
| Secrets exposés (`config.php.bak`) | Configuration hors de la racine web, aucune copie dans un dossier public | Réduire ce qui est accessible |
| Erreurs SQL bavardes | Message neutre, détail dans `/var/log/apache2/error.log` | Ne pas renseigner l'attaquant |
| Rechargement (F5) qui renvoie le POST | Redirection `302` après un ajout réussi | Un rechargement rejoue un GET |
| Suppression par un simple lien | `supprimer.php` n'accepte que POST | GET sert à lire, POST à modifier |

### Rejouer les attaques (sur sa propre VM uniquement)

À réserver à ta propre machine : les mêmes gestes sur un site dont tu n'es pas responsable, sans autorisation écrite, constituent une infraction.

```bash
# Nettoyer la base après les essais
sudo mariadb -e "DELETE FROM netinventaire.equipements WHERE id > 4;"

# Configuration non servie : 404 attendu
curl -I http://localhost/netinventaire/config.php
curl -I http://localhost/netinventaire/config.php.bak

# Adresse IP impossible : refusée
curl -d "nom=X&type=Y&adresse_ip=300.1.1.1&site=Z" http://localhost/netinventaire/ajouter.php

# Suppression en GET : redirigée, rien n'est supprimé
curl -i "http://localhost/netinventaire/supprimer.php?id=3"
```

## Remarques

- Pour l'adresse IP, la colonne `adresse_ip` est `UNIQUE` : un doublon retourne le code MariaDB 1062, géré par un message dédié dans `ajouter.php` et `modifier.php`.
- Si la base est déplacée sur une autre machine : changer `$host` dans `/var/www/config/config.php`, autoriser les connexions réseau côté MariaDB (`bind-address`, port 3306) et vérifier que le compte `netinv_app` est autorisé depuis l'adresse du serveur web.
- Ne jamais versionner ni publier `config.php` avec le vrai mot de passe.

## Auteur

Aita Niang — L2SRTB, ESP/UCAD. Binôme : _à compléter_.
