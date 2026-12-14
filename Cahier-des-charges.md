# Cahier des charges fonctionnel — Passerelle

## 1. Contexte

Un intranet est souvent le premier outil numérique d'un salarié : retrouver un collègue, lire une information, réserver une salle, faire une demande. Quand il n'est pas accessible, une partie des salariés dépend de collègues pour des gestes simples. Passerelle est un intranet open source où l'accessibilité est la règle de chaque écran, et non un correctif ajouté à la fin.

### Objectifs

- Couvrir les besoins courants d'un intranet de PME : annuaire, actualités, documents, réservation de salles et de places de parking.
- Permettre de demander un **aménagement de poste** en toute confidentialité, avec un circuit clair.
- Laisser chaque salarié adapter l'affichage à ses besoins (contraste, taille, police, animations).
- Viser la conformité **RGAA niveau AA** et le prouver par des tests automatiques et des audits manuels.

## 2. Personas

| Persona | Profil | Besoin principal |
|---|---|---|
| **Nadia, 41 ans, comptable** | Aveugle, utilise le lecteur d'écran NVDA | Tout faire au clavier ; des tableaux et formulaires bien structurés |
| **Tom, 27 ans, technicien** | Dyslexique | Textes courts, police adaptée, version « facile à lire », lecture à voix haute |
| **Karim, 35 ans, commercial** | Se déplace en fauteuil | Trouver une salle et une place de parking accessibles |
| **Sophie, 50 ans, référente handicap** | Traite les demandes d'aménagement | Une file de demandes claire, confidentielle, avec historique |
| **Marc, 46 ans, responsable RH** | Administrateur | Publier les actualités, gérer les salles et les droits |
| **Contributeur** | Développeur, testeur, designer, rédacteur | Un ticket clair, un environnement qui démarre en une commande |

## 3. Périmètre

### Inclus dans le MVP

- Connexion, annuaire avec fiche et équipe, actualités (F-01 à F-03).
- Réservation de salles avec critères d'accessibilité (F-04).
- Demandes d'aménagement de poste et circuit de traitement (F-05).
- Préférences d'affichage (F-06) et déclaration d'accessibilité (F-07).
- Tests d'accessibilité automatisés dans la CI.

### Hors MVP (évolutions)

- Documents et vérification des PDF (PAS-017, PAS-028).
- Places de parking (PAS-018), organigramme (PAS-027).
- Connexion SSO ou LDAP (PAS-031), application mobile (PAS-033).

## 4. Fonctionnalités

| Réf. | Fonctionnalité | État |
|---|---|---|
| F-01 | Connexion | ✅ (SSO : PAS-031) |
| F-02 | Annuaire : recherche, fiche, équipe | ✅ (filtres et annonce des résultats : PAS-016 · organigramme : PAS-027) |
| F-03 | Actualités | ✅ (résumé FALC : PAS-009 · écoute : PAS-029) |
| F-04 | Salles : liste, réservation | ✅ (filtres : PAS-012 · conflits : PAS-013) |
| F-05 | Demandes d'aménagement : saisie, file, circuit | ✅ (e-mails : PAS-014 · historique : PAS-020 · chiffrement : PAS-030) |
| F-06 | Préférences d'affichage | ✅ contraste, taille, animations (police dys : PAS-004 · interligne : PAS-022) |
| F-07 | Déclaration d'accessibilité | Texte provisoire (génération : PAS-011) |
| F-08 | Documents | PAS-017 |
| F-09 | Parking | PAS-018 |
| F-10 | Back-office | PAS-019 |

## 5. Règles métier

| Réf. | Règle |
|---|---|
| **R-01** | Chaque écran respecte le **RGAA niveau AA** : utilisable au clavier seul, compréhensible au lecteur d'écran, lisible à 200 % de zoom et en contraste renforcé. Une PR qui dégrade l'accessibilité n'est pas fusionnée. |
| **R-02** | **Confidentialité des demandes d'aménagement** : ce sont des données de santé. Seuls le demandeur, les référents handicap et les RH y ont accès, jamais le manager. Le salarié n'a pas à indiquer son diagnostic. |
| **R-03** | Le circuit d'une demande suit les étapes : envoyée → étudiée par le référent → transmise aux RH → en place (ou refusée, avec un motif). Seul le référent fait avancer une demande avant les RH. |
| **R-04** | Les préférences d'affichage suivent la personne sur tous ses appareils (enregistrées dans son compte). |
| **R-05** | Les textes de l'interface sont écrits simplement : phrases courtes, mots courants, une idée par phrase. Les pages principales ont une version « facile à lire et à comprendre » (FALC). |
| **R-06** | Toute vidéo publiée a des sous-titres et une transcription (PAS-025). |

## 6. Glossaire

| Terme | Définition |
|---|---|
| **RGAA** | Référentiel général d'amélioration de l'accessibilité : 106 critères, déclinaison française des règles internationales WCAG. |
| **WCAG** | Règles internationales d'accessibilité des contenus web (niveaux A, AA, AAA). |
| **Lecteur d'écran** | Logiciel qui lit l'écran à voix haute ou en braille (NVDA, JAWS, VoiceOver, Orca). |
| **FALC** | « Facile à lire et à comprendre » : règles d'écriture pour les personnes ayant des difficultés de lecture ou de compréhension. |
| **Aménagement de poste** | Adaptation du travail (matériel, horaires, bureau, accès) pour une personne en situation de handicap. |
| **Référent handicap** | Personne chargée d'accompagner les salariés en situation de handicap. |
| **Boucle magnétique** | Équipement qui transmet le son directement aux appareils auditifs. |
