# Contribuer au projet

## Avant de commencer

- Installer le projet avec le [README](README.md).
- Vérifier dans les [issues](../../issues) que le sujet n'est pas déjà pris.
- Ouvrir une issue avant un gros changement.

## Signaler un bug

Ouvrir une issue avec :

- le résultat attendu et le résultat observé
- les étapes numérotées pour refaire le bug
- le système, les versions et le navigateur
- l'erreur copiée telle quelle

## Proposer un changement

1. Forker, puis créer une branche : `git switch -c type/nom-court` (`feat/`, `fix/`, `docs/`, `refactor/`, `test/`).
2. Installer et lancer le site : `npm install`, puis `npm start`.
3. Vérifier le code : `npm run lint`.
4. Ouvrir une pull request : quoi, pourquoi, comment tester, et l'issue liée (`Closes #12`).

## Commits

Format : `type(portee): description courte au présent`

Types : `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

Exemples du projet :

```text
chore(outillage): ajoute le manifeste et les linters
chore(docker): ajoute le service Adminer
```

## Code

- Respecter Stylelint et HTMLHint, sans ajouter d'erreur aux 24 déjà connues. Justifier tout avertissement laissé.
- Noms clairs, fonctions courtes avec un seul rôle.
- Les commentaires expliquent pourquoi, pas comment.
- Ne jamais envoyer `.env`, `node_modules/` ou un fichier généré, sauf `package-lock.json`.

## Relecture

- Au moins une relecture avant la fusion.
- Répondre aux retours avec de nouveaux commits.
- Parler du code, jamais de la personne.

## Accessibilité

- Utiliser des titres et des listes.
- Mettre les commandes et les erreurs dans des blocs de code.
- Décrire chaque capture d'écran.

## Code de conduite

Les échanges restent respectueux et bienveillants. Les insultes, moqueries et discriminations ne sont pas acceptées.