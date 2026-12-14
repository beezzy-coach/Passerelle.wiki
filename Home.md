# ♿ Passerelle

> **L'intranet que tout le monde peut utiliser** : salariés aveugles ou malvoyants, sourds ou malentendants, avec un handicap moteur, des troubles « dys » ou cognitifs. Annuaire, actualités, réservation de salles, demandes d'aménagement de poste et préférences d'affichage : chaque écran respecte le référentiel d'accessibilité RGAA, et l'accessibilité est vérifiée automatiquement à chaque Pull Request.

**Passerelle est un projet open source** développé ticket après ticket, avec une revue de code systématique.

Le squelette fonctionne déjà de bout en bout (connexion → annuaire, actualités, salles, demandes d'aménagement → base PostgreSQL). Les fonctionnalités manquantes sont marquées dans le code par :

```php
// TODO: À implémenter par le développeur (PAS-0XX)
```

… et chaque `PAS-0XX` correspond à une User Story détaillée dans le [Backlog](Backlog) et à une **issue GitHub** suivie sur le **kanban du projet**.

---

## 🧱 Stack

| Couche | Techno |
|---|---|
| Backend | PHP 8.4, Symfony 8.2 (Security, Workflow, Form, Validator) |
| Données | Doctrine ORM 3, PostgreSQL 16 (SQLite pour les tests) |
| Interface | Twig, HTML sémantique, une seule feuille CSS, sans framework JavaScript |
| Qualité | PHPUnit, PHPStan, audit d'accessibilité axe-core + Playwright dans la CI |
| Infra locale | Docker Compose (FrankenPHP, PostgreSQL, Mailpit, Adminer) |

## 🚀 Démarrage rapide

**Prérequis :** [Docker Desktop](https://www.docker.com/products/docker-desktop/) et Git. C'est tout.

```bash
git clone https://github.com/beezzy-coach/Passerelle.git
cd Passerelle
docker compose up --build
```

> ⏳ Le premier démarrage installe les dépendances Composer et crée l'entreprise de démo (1 à 2 minutes).

| Service | URL |
|---|---|
| 🖥️ Intranet | http://localhost:8000 |
| 📬 Mailpit (e-mails envoyés) | http://localhost:8025 |
| 🗄️ Adminer (UI SQL) | http://localhost:8080 — système *PostgreSQL*, serveur `db`, utilisateur / mot de passe / base `passerelle` |

### Comptes de démonstration

Mot de passe pour tous : **`demo`**

| Compte | Persona | Rôle |
|---|---|---|
| `nadia.benali@passerelle.test` | Comptable, utilise un lecteur d'écran | Salariée |
| `tom.martin@passerelle.test` | Technicien, dyslexique | Salarié |
| `karim.haddad@passerelle.test` | Commercial, se déplace en fauteuil | Salarié |
| `sophie.leroy@passerelle.test` | Référente handicap | Traite les demandes d'aménagement |
| `marc.dubois@passerelle.test` | Responsable RH | Administrateur |

L'entreprise fictive compte 120 salariés répartis dans 6 services, 15 salles, 40 actualités et 5 demandes d'aménagement.

### Commandes utiles

```bash
docker compose exec php vendor/bin/phpunit             # tests
docker compose exec php vendor/bin/phpstan analyse     # analyse statique
docker compose exec php bin/console debug:router       # toutes les routes
docker compose down -v                                 # tout arrêter ET effacer la base
```

Tester l'accessibilité en local (Node 20) :

```bash
cd tests/a11y
npm install && npx playwright install chromium
BASE_URL=http://localhost:8000 npm test
```

### Tester comme vos utilisateurs

Avant chaque Pull Request qui touche l'interface : **débranchez la souris** et parcourez votre écran au clavier, puis écoutez-le avec un lecteur d'écran gratuit ([NVDA](https://www.nvaccess.org/) sous Windows, VoiceOver intégré à macOS, Orca sous Linux). Le guide est dans la page [Accessibilité](Accessibilité).

## 📚 Documentation

| Document | Contenu |
|---|---|
| [Cahier des charges](Cahier-des-charges) | Personas, fonctionnalités, règles métier, périmètre, glossaire |
| [Accessibilité](Accessibilité) | Tester au clavier et au lecteur d'écran, erreurs fréquentes, FALC — **à lire avant tout ticket d'interface** |
| [Architecture](Architecture) | Arborescence, modèle de données, routes, circuit des demandes, configuration |
| [Maquettes](Maquettes) | Description des écrans à maquetter |
| [Backlog](Backlog) | User Stories classées par difficulté |
| [Contribuer](Contribuer) | Prendre un ticket, conventions Git, revue de code, kanban |

## ✅ Ce qui est déjà fait / 🚧 ce qui reste à faire

| Fonctionnalité | État |
|---|---|
| Docker Compose (FrankenPHP, PostgreSQL, Mailpit, Adminer) et entreprise de démo | ✅ |
| Connexion et rôles (salarié, référent handicap, RH, admin) | ✅ (SSO : PAS-031) |
| Annuaire, fiche, équipe | ✅ (recherche avancée : PAS-016 · organigramme : PAS-027) |
| Actualités | ✅ (résumé FALC : PAS-009 · écoute : PAS-029 · vidéos : PAS-025) |
| Salles et réservation | ✅ (filtres : PAS-012 · conflits : PAS-013 · parking : PAS-018) |
| Demandes d'aménagement et circuit Workflow | ✅ (e-mails : PAS-014 · historique : PAS-020 · chiffrement : PAS-030) |
| Préférences d'affichage : contraste, taille, animations | ✅ (police dys : PAS-004 · interligne : PAS-022) |
| Lien d'évitement, titres de page, rubrique courante | 🚧 PAS-001, PAS-005, PAS-008 |
| Audit axe-core dans la CI | ✅ non bloquant (bloquant : PAS-015) |
| Documents, back-office, migrations | 🚧 PAS-017, PAS-019, PAS-007 |

## 💬 Communication

L'équipe échange dans **[Discussions](https://github.com/beezzy-coach/Passerelle/discussions)** (annonces, questions techniques, entraide, idées). Les règles d'usage sont dans [Contribuer](Contribuer).

## 🤝 Contribuer

Lisez [Contribuer](Contribuer), choisissez un ticket 🟢 dans la colonne **À faire** du kanban et lancez-vous !

## 📄 Licence

Code sous licence MIT.
