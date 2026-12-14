# Contribuer

Le guide complet est dans le dépôt : **[CONTRIBUTING.md](https://github.com/beezzy-coach/Passerelle/blob/main/CONTRIBUTING.md)**.

En résumé :

1. Choisissez un ticket de votre niveau dans la colonne **À faire** du kanban (🟢 → 🟡 → 🔴).
2. Commentez « Je prends ! », créez une branche `feat/PAS-0XX-description`.
3. `grep -rn "PAS-0XX" .` montre où intervenir ; le test correspondant est marqué `markTestSkipped('PAS-0XX …')`.
4. Testez au clavier et au lecteur d'écran (page [Accessibilité](Accessibilité)), puis ouvrez une Pull Request avec `Closes #<n°>`.
5. Mettez à jour la page du wiki concernée si vous changez une règle, une route ou un écran.

Questions : onglet **Discussions** du dépôt.
