# Architecture technique — Passerelle

## Vue d'ensemble

Une application Symfony classique, rendue côté serveur : chaque page est du HTML produit par Twig, sans framework JavaScript. C'est un choix d'accessibilité : un HTML maîtrisé et sémantique est la base de tout le reste.

```
navigateur ──HTTP──▶ FrankenPHP ──▶ Symfony
                                     ├── Security (connexion, rôles, voters)
                                     ├── Contrôleurs ──▶ Twig (templates/)
                                     ├── Form + Validator
                                     ├── Workflow (circuit des demandes d'aménagement)
                                     └── Doctrine ORM ──▶ PostgreSQL
```

## Arborescence

```
Passerelle/
├── config/packages/         # framework, security, doctrine, twig, workflow
├── docker/php/              # image FrankenPHP + script de démarrage
├── public/css/app.css       # LA feuille de style (préférences d'affichage incluses)
├── src/
│   ├── Command/SeedDemoCommand.php    # entreprise de démo
│   ├── Controller/          # une classe par rubrique
│   ├── Entity/              # User, Department, News, Room, Booking, AccommodationRequest
│   ├── Form/                # formulaires (préférences, réservation, demande, filtres)
│   ├── Repository/          # requêtes
│   └── Security/AccommodationRequestVoter.php   # qui voit quoi (règle R-02)
├── templates/               # une page = un fichier, base.html.twig pour la structure commune
└── tests/
    ├── Unit/  Functional/   # PHPUnit
    └── a11y/                # audit axe-core + Playwright
```

## Modèle de données

| Entité | Champs principaux | Remarques |
|---|---|---|
| `User` (table `app_user`) | email, rôles, prénom, nom, poste, service, responsable, téléphone, bureau, `preferences` (JSON) | Rôles : `ROLE_USER`, `ROLE_REFERENT`, `ROLE_RH`, `ROLE_ADMIN` |
| `Department` | nom | 6 services dans la démo |
| `News` | titre, texte, auteur, date, résumé FALC | |
| `Room` | nom, capacité, étage, fauteuil, boucle magnétique, table réglable, visio sous-titrée | |
| `Booking` | salle, auteur, début, fin, objet | Conflits : PAS-013 |
| `AccommodationRequest` | demandeur, type, besoin, statut, dates | Données de santé (R-02) ; chiffrement : PAS-030 |

Le schéma est créé par `doctrine:schema:update` au démarrage du conteneur. Passage aux migrations : PAS-007.

## Routes

| Route | Page | Accès |
|---|---|---|
| `/connexion`, `/deconnexion` | Connexion | Public |
| `/` | Accueil | Connecté |
| `/annuaire`, `/annuaire/{id}` | Annuaire, fiche | Connecté |
| `/actualites`, `/actualites/{id}` | Actualités | Connecté |
| `/salles`, `/salles/{id}` | Salles, réservation | Connecté |
| `/amenagements`, `/amenagements/nouvelle` | Mes demandes, nouvelle demande | Connecté |
| `/amenagements/{id}` | Détail d'une demande | Demandeur, référent, RH |
| `/amenagements/a-traiter` | File de traitement | Référent, RH |
| `POST /amenagements/{id}/etape/{transition}` | Faire avancer une demande | Référent, RH (jeton CSRF) |
| `/preferences` | Préférences d'affichage | Connecté |
| `/accessibilite` | Déclaration d'accessibilité | Public |

## Circuit d'une demande d'aménagement

Défini dans `config/packages/workflow.yaml` (composant Workflow, machine à états) :

```
submitted ──take_charge──▶ under_review ──forward_to_hr──▶ with_hr ──implement──▶ implemented
                                  └──────refuse──────▶ refused
```

Pour voir le schéma : `php bin/console workflow:dump accommodation_request | dot -Tpng -o circuit.png`.

## Préférences d'affichage

Enregistrées dans `User::preferences` et appliquées par des classes CSS sur `<html>` dans `base.html.twig` : `contraste-renforce`, `texte-125`, `texte-150`, `sans-animation`. Toute nouvelle préférence suit le même principe.

## Configuration

| Variable | Rôle |
|---|---|
| `DATABASE_URL` | Connexion à la base (PostgreSQL en local, SQLite pour les tests) |
| `APP_SECRET` | Secret Symfony (à changer hors développement) |
| `MAILER_DSN` | Envoi d'e-mails vers Mailpit (utilisé à partir de PAS-014) |
