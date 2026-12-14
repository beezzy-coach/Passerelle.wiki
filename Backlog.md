# Backlog initial — Passerelle

> Chaque ticket existe aussi en **issue GitHub** et sur le **kanban** du projet (onglet *Projects* du dépôt).
> Dans le code, `grep -rn "PAS-0XX" .` montre les endroits où intervenir.

| Niveau | Pour qui | Tickets |
|---|---|---|
| 🟢 Débutant | Premiers pas : une seule couche, peu de fichiers | PAS-001, PAS-002, PAS-003, PAS-004, PAS-005, PAS-006, PAS-007, PAS-008, PAS-009, PAS-010 |
| 🟡 Intermédiaire | Une fonctionnalité complète, souvent front + back | PAS-011, PAS-012, PAS-013, PAS-014, PAS-015, PAS-016, PAS-017, PAS-018, PAS-019, PAS-020, PAS-021, PAS-022, PAS-023, PAS-024, PAS-025, PAS-026, PAS-032, PAS-034 |
| 🔴 Avancé | Sécurité, architecture, composants complexes | PAS-027, PAS-028, PAS-029, PAS-030, PAS-031, PAS-033 |

**Ordre conseillé :** PAS-001 → PAS-008 → PAS-005 → PAS-012 → PAS-013 → PAS-015. Les tickets non techniques (PAS-003, PAS-010, PAS-026, PAS-032) peuvent démarrer tout de suite.

### Dépendances principales

```
PAS-017 (documents) ──▶ PAS-028 (vérification des PDF)
PAS-014 (e-mails) ─┐
PAS-020 (historique) ─┴▶ PAS-034 (journal des consultations) ──▶ PAS-030 (chiffrement)
PAS-026 (audit RGAA) ──▶ PAS-011 (déclaration d'accessibilité)
PAS-010 (maquettes) ──▶ PAS-021, PAS-027, PAS-033
```

---

## 🟢 Débutant

### [PAS-001] Ajouter un lien d'évitement « Aller au contenu »

**Compétences :** `frontend`
**Spécifications :** R-01

**User Story**
> En tant que **Nadia (lecteur d'écran)**, je veux sauter directement au contenu de la page, afin de ne pas réentendre le menu à chaque page.

**Critères d'acceptation**
- [ ] Le lien est le premier élément atteint avec `Tab` sur toutes les pages.
- [ ] Il est invisible au repos et devient visible quand il reçoit le focus.
- [ ] Il amène le focus sur `<main id="contenu">`.
- [ ] Le test `testEveryPageStartsWithASkipLink` n'est plus ignoré et passe.

**Fichiers concernés :** `templates/base.html.twig`, `public/css/app.css`, `tests/Functional/TodoTicketsTest.php`
**💡 Indices :** Critère RGAA 12.7.


### [PAS-002] Rendre l'annuaire confortable au clavier

**Compétences :** `frontend` `ux/ui`

**User Story**
> En tant que **Karim**, qui navigue au clavier, je veux parcourir les résultats de l'annuaire sans me perdre, afin de trouver vite un collègue.

**Critères d'acceptation**
- [ ] Le focus est visible sur chaque lien et chaque champ, y compris en contraste renforcé.
- [ ] L'ordre de tabulation suit l'ordre visuel.
- [ ] Après une recherche, le focus est placé sur le titre des résultats.
- [ ] Testé au clavier seul ; résultat décrit dans la PR.

**Fichiers concernés :** `templates/directory/`, `public/css/app.css`


### [PAS-003] Version « facile à lire » de la page d'accueil

**Compétences :** `documentation` `ux/ui` `frontend`
**Spécifications :** R-05

**User Story**
> En tant que **Tom**, je veux une version de l'accueil écrite simplement, afin de comprendre l'essentiel sans effort.

**Critères d'acceptation**
- [ ] Un lien « Version facile à lire » en haut de l'accueil.
- [ ] Le texte respecte les règles FALC (phrases courtes, mots courants, une idée par phrase).
- [ ] Le texte est relu par une personne qui n'est pas développeur.

**Fichiers concernés :** `templates/home/`, `src/Controller/HomeController.php`
**💡 Indices :** Règles européennes « L'information pour tous ».


### [PAS-004] Police adaptée à la dyslexie

**Compétences :** `frontend`
**Spécifications :** F-06

**User Story**
> En tant que **Tom**, je veux activer une police adaptée à la dyslexie, afin de lire plus facilement.

**Critères d'acceptation**
- [ ] La case « Police adaptée à la dyslexie » des préférences fonctionne (la mention « Bientôt disponible » disparaît).
- [ ] La police est servie par l'application (pas de service externe), sous licence libre (par exemple OpenDyslexic ou Luciole).
- [ ] Le réglage s'applique sur toutes les pages via une classe CSS sur `<html>`.

**Fichiers concernés :** `src/Form/PreferencesType.php`, `templates/base.html.twig`, `public/css/app.css`, `public/fonts/`


### [PAS-005] Un titre de page unique et explicite partout

**Compétences :** `frontend`

**User Story**
> En tant que **Nadia**, je veux que le titre de l'onglet décrive la page, afin de savoir où je suis quand j'ouvre plusieurs onglets.

**Critères d'acceptation**
- [ ] Format « Page – Rubrique – Passerelle » sur toutes les pages.
- [ ] Les pages d'erreur de formulaire commencent par « Erreur : ».
- [ ] Un test vérifie que deux pages différentes n'ont jamais le même titre.

**Fichiers concernés :** `templates/**`
**💡 Indices :** Critère RGAA 8.6.


### [PAS-006] Pages d'erreur 403, 404 et 500 accessibles

**Compétences :** `frontend`

**User Story**
> En tant que **salarié**, je veux une page d'erreur claire, afin de savoir quoi faire quand quelque chose ne va pas.

**Critères d'acceptation**
- [ ] Pages personnalisées pour 403, 404 et 500, avec la structure commune (en-tête, pied de page).
- [ ] Un message simple et un lien vers l'accueil.
- [ ] Le titre de l'onglet indique l'erreur.

**Fichiers concernés :** `templates/bundles/TwigBundle/Exception/` (à créer)


### [PAS-007] Passer aux migrations Doctrine

**Compétences :** `backend` `base de données`

**User Story**
> En tant que **contributeur**, je veux que le schéma de la base évolue par migrations, afin de ne jamais perdre de données en production.

**Critères d'acceptation**
- [ ] Ajout de `doctrine/doctrine-migrations-bundle` et d'une migration initiale.
- [ ] Le script de démarrage Docker lance `doctrine:migrations:migrate` au lieu de `schema:update`.
- [ ] La page Architecture du wiki est mise à jour.

**Fichiers concernés :** `composer.json`, `docker/php/docker-entrypoint.sh`, `migrations/` (à créer)


### [PAS-008] Indiquer la rubrique courante dans le menu

**Compétences :** `frontend`

**User Story**
> En tant que **Nadia**, je veux savoir dans quelle rubrique je me trouve, afin de me repérer.

**Critères d'acceptation**
- [ ] Le lien de la rubrique courante porte `aria-current="page"`.
- [ ] Il est aussi mis en évidence visuellement, autrement que par la couleur seule.

**Fichiers concernés :** `templates/base.html.twig`, `public/css/app.css`


### [PAS-009] Afficher le résumé « facile à lire » des actualités

**Compétences :** `frontend`
**Spécifications :** R-05

**User Story**
> En tant que **Tom**, je veux lire un résumé simple avant l'article, afin de savoir si l'article me concerne.

**Critères d'acceptation**
- [ ] Sur la page d'un article, le résumé FALC s'affiche dans un encadré « En bref, facile à lire » avant le texte.
- [ ] L'encadré est une région nommée pour les lecteurs d'écran.
- [ ] Rien ne s'affiche si l'article n'a pas de résumé.

**Fichiers concernés :** `templates/news/show.html.twig`


### [PAS-010] Réaliser les maquettes accessibles

**Compétences :** `ux/ui`

**User Story**
> En tant qu'**équipe**, nous voulons des maquettes qui intègrent l'accessibilité dès la conception, afin de ne pas la corriger après coup.

**Critères d'acceptation**
- [ ] Maquettes desktop et mobile des écrans décrits dans [Maquettes](Maquettes).
- [ ] Chaque maquette indique l'ordre de tabulation, les libellés lus et l'état de focus.
- [ ] Contrastes vérifiés (4,5:1 pour le texte).
- [ ] Retours de l'équipe recueillis dans Discussions.

**Fichiers concernés :** wiki uniquement
**💡 Indices :** Penpot (open source) ou Figma, avec un module de vérification des contrastes.


---

## 🟡 Intermédiaire

### [PAS-011] Générer la déclaration d'accessibilité

**Compétences :** `backend` `documentation`
**Dépend de :** PAS-026 (pour des chiffres réels)

**User Story**
> En tant que **responsable RH**, je veux une déclaration d'accessibilité à jour, afin d'informer les salariés de l'état réel de l'intranet.

**Critères d'acceptation**
- [ ] La page `/accessibilite` est générée à partir d'un fichier d'audit (YAML) : état de conformité, taux, non-conformités, dérogations, contact, voies de recours.
- [ ] Le modèle suit celui proposé par la DINUM.
- [ ] Le lien du pied de page reprend l'état de conformité réel.

**Fichiers concernés :** `src/Controller/AccessibilityController.php`, `templates/accessibility/`, `config/accessibility-audit.yaml` (à créer)


### [PAS-012] Filtrer les salles selon leur accessibilité

**Compétences :** `backend` `frontend`
**Spécifications :** F-04

**User Story**
> En tant que **Karim**, je veux ne voir que les salles accessibles en fauteuil, afin de réserver sans vérifier chaque salle.

**Critères d'acceptation**
- [ ] Les cases du formulaire filtrent vraiment les salles (fauteuil, boucle magnétique, table réglable, visio sous-titrée).
- [ ] Le nombre de places minimum est respecté.
- [ ] Le nombre de salles trouvées est annoncé aux lecteurs d'écran.
- [ ] Le test `testRoomFilterKeepsOnlyWheelchairAccessibleRooms` n'est plus ignoré et passe.

**Fichiers concernés :** `src/Repository/RoomRepository.php`, `templates/room/index.html.twig`


### [PAS-013] Refuser une réservation sur un créneau déjà pris

**Compétences :** `backend`

**User Story**
> En tant que **salarié**, je veux être prévenu si la salle est déjà prise, afin d'éviter les doubles réservations.

**Critères d'acceptation**
- [ ] `BookingRepository::overlaps` détecte tout chevauchement de créneau.
- [ ] Le message d'erreur est annoncé et le formulaire garde les valeurs saisies.
- [ ] Le test `testBookingOnATakenSlotIsRefused` n'est plus ignoré et passe.

**Fichiers concernés :** `src/Repository/BookingRepository.php`, `tests/Functional/TodoTicketsTest.php`


### [PAS-014] Prévenir par e-mail à chaque étape d'une demande

**Compétences :** `backend`
**Spécifications :** R-02

**User Story**
> En tant que **Sophie**, je veux être prévenue d'une nouvelle demande, et le salarié veut savoir quand sa demande avance.

**Critères d'acceptation**
- [ ] Ajout de `symfony/mailer` ; e-mails visibles dans Mailpit en local.
- [ ] Nouvelle demande → e-mail au(x) référent(s) ; chaque étape → e-mail au demandeur.
- [ ] Les e-mails ne contiennent **pas** le texte de la demande (données de santé) : seulement un lien.
- [ ] E-mails en texte simple et en HTML accessible.

**Fichiers concernés :** `src/Controller/AccommodationController.php`, `src/EventSubscriber/` (à créer)


### [PAS-015] Rendre l'audit d'accessibilité bloquant dans la CI

**Compétences :** `tests & qualité` `devops`

**User Story**
> En tant que **mainteneur**, je veux qu'aucune Pull Request ne dégrade l'accessibilité, afin de tenir la règle R-01 dans le temps.

**Critères d'acceptation**
- [ ] Corriger les violations axe-core restantes sur toutes les pages.
- [ ] Retirer `continue-on-error` du job « Accessibilité ».
- [ ] Ajouter les pages de détail (fiche, article, salle, demande) et la vue en contraste renforcé à l'audit.
- [ ] Le rapport est publié comme artefact de la CI.

**Fichiers concernés :** `.github/workflows/ci.yml`, `tests/a11y/audit.mjs`


### [PAS-016] Améliorer la recherche dans l'annuaire

**Compétences :** `backend` `frontend`

**User Story**
> En tant que **salarié**, je veux trouver un collègue même si je fais une faute ou oublie un accent, et filtrer par service.

**Critères d'acceptation**
- [ ] Recherche insensible aux accents (« Helene » trouve « Hélène »).
- [ ] Filtre par service.
- [ ] Le nombre de résultats est annoncé aux lecteurs d'écran (région `aria-live`).
- [ ] Tests fonctionnels.

**Fichiers concernés :** `src/Repository/UserRepository.php`, `templates/directory/index.html.twig`


### [PAS-017] Rubrique Documents

**Compétences :** `backend` `frontend`
**Spécifications :** F-08

**User Story**
> En tant que **salarié**, je veux retrouver les procédures et formulaires internes, afin de ne plus les chercher dans mes e-mails.

**Critères d'acceptation**
- [ ] Dépôt de fichiers par les RH (titre, catégorie, fichier), liste et téléchargement pour tous.
- [ ] Taille, format et date affichés pour chaque document.
- [ ] Les fichiers sont stockés hors du dossier `public/`.

**Fichiers concernés :** `src/Entity/Document.php` (à créer), `src/Controller/`, `templates/`


### [PAS-018] Réserver une place de parking adaptée

**Compétences :** `backend` `frontend`
**Spécifications :** F-09

**User Story**
> En tant que **Karim**, je veux réserver une place de parking adaptée, afin d'être sûr d'en avoir une en arrivant.

**Critères d'acceptation**
- [ ] Places de parking (dont places adaptées) gérées comme les salles.
- [ ] Les places adaptées sont réservables en priorité par les personnes autorisées.
- [ ] Données de démo.

**Fichiers concernés :** `src/Entity/`, `src/Controller/`, `src/Command/SeedDemoCommand.php`


### [PAS-019] Back-office accessible

**Compétences :** `backend` `frontend`
**Spécifications :** F-10

**User Story**
> En tant que **Marc**, je veux gérer les actualités, les salles et les services sans passer par la base de données.

**Critères d'acceptation**
- [ ] Ajout d'EasyAdmin pour les rôles RH et ADMIN.
- [ ] Formulaires du back-office vérifiés au clavier et au lecteur d'écran ; corrections documentées.
- [ ] Saisie du résumé FALC dans le formulaire d'actualité.

**Fichiers concernés :** `composer.json`, `src/Controller/Admin/` (à créer)


### [PAS-020] Historique et commentaires d'une demande d'aménagement

**Compétences :** `backend` `frontend`
**Spécifications :** R-03

**User Story**
> En tant que **Sophie**, je veux noter mes échanges et garder l'historique d'une demande, afin d'assurer le suivi.

**Critères d'acceptation**
- [ ] Chaque changement d'étape est enregistré (qui, quand, de quelle étape à quelle étape).
- [ ] Commentaires internes (référent et RH) et commentaires visibles par le demandeur.
- [ ] Un refus exige un motif, visible par le demandeur.

**Fichiers concernés :** `src/Entity/`, `src/Controller/AccommodationController.php`, `templates/accommodation/show.html.twig`


### [PAS-021] Navigation fluide sans casser l'accessibilité

**Compétences :** `frontend`

**User Story**
> En tant que **salarié**, je veux une navigation plus rapide, sans rechargement complet de page.

**Critères d'acceptation**
- [ ] Ajout de Symfony UX Turbo.
- [ ] Après chaque navigation, le titre de la nouvelle page est annoncé et le focus placé au début du contenu.
- [ ] Le comportement est testé avec NVDA ou VoiceOver et décrit dans la PR.
- [ ] Si l'accessibilité ne peut pas être garantie, la PR documente pourquoi et le ticket est fermé sans fusion.

**Fichiers concernés :** `composer.json`, `templates/base.html.twig`, `assets/` (à créer)


### [PAS-022] Préférences d'interligne et de largeur de texte

**Compétences :** `frontend`
**Spécifications :** F-06

**User Story**
> En tant que **Tom**, je veux espacer les lignes et réduire la largeur des textes, afin de lire sans sauter de ligne.

**Critères d'acceptation**
- [ ] Deux nouvelles préférences : interligne (normal, large) et largeur de lecture (normale, réduite).
- [ ] Aucune perte de contenu avec les espacements du critère WCAG 1.4.12.
- [ ] Les préférences s'appliquent sur toutes les pages.

**Fichiers concernés :** `src/Form/PreferencesType.php`, `templates/base.html.twig`, `public/css/app.css`


### [PAS-023] Tests fonctionnels des droits d'accès

**Compétences :** `tests & qualité` `cybersécurité`
**Spécifications :** R-02

**User Story**
> En tant que **mainteneur**, je veux être sûr que personne ne voit ce qu'il ne doit pas voir, afin de protéger les données de santé.

**Critères d'acceptation**
- [ ] Tests pour chaque rôle (salarié, manager, référent, RH, admin) sur chaque route sensible.
- [ ] Cas du manager du demandeur : il ne voit jamais la demande.
- [ ] Tests des transitions interdites (salarié qui tente de faire avancer une demande, jeton CSRF absent).

**Fichiers concernés :** `tests/Functional/`


### [PAS-024] Renforcer l'analyse statique

**Compétences :** `tests & qualité` `backend`

**User Story**
> En tant que **mainteneur**, je veux détecter plus d'erreurs avant l'exécution, afin de garder un code sûr.

**Critères d'acceptation**
- [ ] PHPStan au niveau 6 avec `phpstan/phpstan-symfony` et `phpstan/phpstan-doctrine`.
- [ ] Toutes les erreurs corrigées (pas de liste d'exceptions).
- [ ] Ajout de PHP-CS-Fixer dans la CI.

**Fichiers concernés :** `phpstan.dist.neon`, `composer.json`, `.github/workflows/ci.yml`


### [PAS-025] Vidéos internes sous-titrées et transcrites

**Compétences :** `frontend` `backend`
**Spécifications :** R-06

**User Story**
> En tant que **salarié sourd**, je veux des sous-titres et une transcription pour chaque vidéo, afin d'accéder à la même information.

**Critères d'acceptation**
- [ ] Une actualité peut contenir une vidéo, publiable seulement avec un fichier de sous-titres (WebVTT).
- [ ] Lecteur vidéo accessible au clavier, sous-titres activables.
- [ ] Transcription affichée sous la vidéo.

**Fichiers concernés :** `src/Entity/News.php`, `templates/news/show.html.twig`


### [PAS-026] Audit RGAA manuel

**Compétences :** `tests & qualité` `analyse fonctionnelle`

**User Story**
> En tant qu'**équipe**, nous voulons connaître le taux de conformité réel, afin de publier une déclaration d'accessibilité honnête.

**Critères d'acceptation**
- [ ] Audit des pages principales selon la méthode RGAA 4.1 (grille officielle).
- [ ] Rapport publié dans une page du wiki : taux, non-conformités, priorités.
- [ ] Une issue créée pour chaque non-conformité.

**Fichiers concernés :** wiki


### [PAS-032] Tests utilisateurs avec des personnes en situation de handicap

**Compétences :** `ux/ui` `analyse fonctionnelle`

**User Story**
> En tant qu'**équipe**, nous voulons voir de vraies personnes utiliser Passerelle, afin de corriger ce que les outils ne voient pas.

**Critères d'acceptation**
- [ ] Protocole de test écrit (scénarios, consentement, anonymisation).
- [ ] Au moins 3 sessions avec des utilisateurs de technologies d'assistance.
- [ ] Synthèse dans le wiki et issues créées pour chaque problème.

**Fichiers concernés :** wiki


### [PAS-034] Journal des consultations des demandes d'aménagement

**Compétences :** `backend` `cybersécurité`
**Spécifications :** R-02

**User Story**
> En tant que **salarié**, je veux savoir qui a consulté ma demande, afin d'avoir confiance dans la confidentialité.

**Critères d'acceptation**
- [ ] Chaque consultation par un référent ou les RH est enregistrée (qui, quand).
- [ ] Le demandeur voit la liste des consultations de sa demande.
- [ ] Le journal ne peut pas être modifié depuis l'application.

**Fichiers concernés :** `src/Security/AccommodationRequestVoter.php`, `src/Entity/` (à créer)


---

## 🔴 Avancé

### [PAS-027] Organigramme accessible

**Compétences :** `frontend` `architecture`

**User Story**
> En tant que **Nadia**, je veux parcourir l'organigramme au clavier et au lecteur d'écran, afin de comprendre qui travaille avec qui.

**Critères d'acceptation**
- [ ] Organigramme construit à partir des responsables (`User::manager`).
- [ ] Navigation au clavier selon le motif ARIA « treeview » (flèches, Entrée, Début, Fin).
- [ ] Version texte équivalente (liste imbriquée) toujours disponible.
- [ ] Testé avec deux lecteurs d'écran ; résultat dans la PR.

**Fichiers concernés :** `src/Controller/DirectoryController.php`, `templates/directory/`, `assets/` (à créer)


### [PAS-028] Vérifier l'accessibilité des PDF déposés

**Compétences :** `backend` `tests & qualité`
**Dépend de :** PAS-017

**User Story**
> En tant que **Nadia**, je veux que les documents déposés soient lisibles au lecteur d'écran, afin de ne pas recevoir des PDF inutilisables.

**Critères d'acceptation**
- [ ] À chaque dépôt, analyse du PDF : balisage, langue, titre, ordre de lecture, texte alternatif des images, texte réel (pas une image scannée).
- [ ] Résultat affiché au déposant avec des conseils concrets ; un PDF non conforme est signalé dans la liste.
- [ ] Outil d'analyse open source (veraPDF ou équivalent) exécuté en tâche de fond.

**Fichiers concernés :** `src/`, `docker/`


### [PAS-029] Écouter les actualités

**Compétences :** `frontend` `architecture`

**User Story**
> En tant que **Tom**, je veux écouter un article, afin de ne pas devoir le lire.

**Critères d'acceptation**
- [ ] Bouton « Écouter l'article » accessible, avec lecture, pause et vitesse.
- [ ] Synthèse vocale réalisée dans le navigateur ou sur le serveur, **sans service externe** (données internes).
- [ ] Choix technique argumenté dans Discussions.

**Fichiers concernés :** `templates/news/show.html.twig`, `assets/` (à créer)


### [PAS-030] Protéger les données des demandes d'aménagement

**Compétences :** `cybersécurité` `backend` `base de données`
**Spécifications :** R-02

**User Story**
> En tant que **salarié**, je veux que ma demande soit protégée même en cas de fuite de la base, afin que ma santé reste privée.

**Critères d'acceptation**
- [ ] La description et les pièces jointes sont chiffrées en base (clé hors de la base, rotation documentée).
- [ ] Durée de conservation configurable ; suppression automatique des demandes clôturées au-delà.
- [ ] Analyse d'impact (AIPD) résumée dans le wiki.

**Fichiers concernés :** `src/Entity/AccommodationRequest.php`, `src/`, wiki


### [PAS-031] Connexion SSO (OpenID Connect) ou LDAP

**Compétences :** `backend` `cybersécurité` `architecture`

**User Story**
> En tant qu'**entreprise**, je veux que les salariés se connectent avec leur compte habituel, afin de ne pas gérer un mot de passe de plus.

**Critères d'acceptation**
- [ ] Connexion OpenID Connect configurable (Keycloak dans Docker pour le développement).
- [ ] Création ou mise à jour automatique du profil à la connexion.
- [ ] Le formulaire de connexion classique reste disponible si le SSO n'est pas configuré.

**Fichiers concernés :** `config/packages/security.yaml`, `src/Security/`, `docker-compose.yml`


### [PAS-033] Application mobile accessible

**Compétences :** `mobile` `frontend`

**User Story**
> En tant que **Karim**, je veux réserver une salle ou une place depuis mon téléphone, afin de m'organiser en déplacement.

**Critères d'acceptation**
- [ ] Application web installable (PWA) ou application native, choix argumenté dans Discussions.
- [ ] Compatible VoiceOver (iOS) et TalkBack (Android), tailles de texte du système respectées.
- [ ] Fonctions : annuaire, réservations, demandes.

**Fichiers concernés :** à définir

