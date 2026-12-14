# Accessibilité : le guide de l'équipe

> ⚠️ **À lire avant tout ticket qui touche l'interface.** Passerelle n'a qu'une règle absolue : chaque écran doit fonctionner pour tout le monde (règle R-01).

## Tester votre écran en 5 minutes

1. **Au clavier seul** : débranchez la souris. Avec `Tab` et `Maj+Tab`, atteignez-vous chaque lien, champ et bouton, dans un ordre logique ? Le focus est-il toujours visible ? `Entrée` et `Espace` déclenchent-ils les actions ? `Échap` ferme-t-il ce qui s'ouvre ?
2. **Au lecteur d'écran** : [NVDA](https://www.nvaccess.org/) (Windows, gratuit), VoiceOver (macOS : `Cmd+F5`), Orca (Linux). Naviguez par titres (`H` avec NVDA) : la structure a-t-elle du sens ? Chaque champ annonce-t-il son libellé ? Les erreurs sont-elles annoncées ?
3. **Zoom 200 %** et **contraste renforcé** (Préférences d'affichage) : rien ne se chevauche, rien ne disparaît.
4. **Audit automatique** : `tests/a11y` (voir le README). Il trouve environ un tiers des problèmes : il ne remplace pas les étapes 1 à 3.

## Les erreurs les plus fréquentes

| Erreur | La bonne pratique |
|---|---|
| Un `<div>` cliquable | Un `<button>` pour une action, un `<a href>` pour aller ailleurs |
| Un champ sans libellé, ou avec un simple placeholder | Un `<label for>` toujours visible |
| Des titres choisis pour leur taille | Un seul `<h1>`, puis `<h2>`, `<h3>` sans sauter de niveau |
| Une information donnée seulement par la couleur | Couleur + texte ou icône |
| Une image sans alternative | `alt` qui décrit l'information, ou `alt=""` si elle est décorative |
| Un message de succès ou d'erreur silencieux | `role="status"` ou `role="alert"` (déjà fait pour les messages flash) |
| Un tableau de mise en page | Les tableaux ne servent qu'aux données, avec `<th scope>` et `<caption>` |
| `outline: none` sur le focus | Jamais. Le style `:focus-visible` est dans `app.css` |

## Écrire simplement (FALC)

Phrases courtes (15 mots au plus), mots courants, une idée par phrase, verbes à la voix active, pas d'abréviation, chiffres en chiffres. Les règles européennes « L'information pour tous » sont la référence.

## Ressources

- [RGAA 4.1 : critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/)
- [Mémento de conception accessible (DesignGouv)](https://design.numerique.gouv.fr/accessibilite-numerique/)
- [WCAG 2.2 en bref (W3C)](https://www.w3.org/WAI/WCAG22/quickref/)
