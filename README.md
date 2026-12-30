# Les petits pains chauds

Site de commande en ligne pour la boulangerie de Floriane Teissière. Les clients pourront commander et choisir un créneau de retrait, et l'équipe verra les commandes du jour.

**État réel :** c'est une maquette de 6 pages. Les boutons ne font rien et les pages ne lisent pas encore la base de données.

## Arborescence

```text
DI_P4_Boulangerie/
├── assets/              # photos et icônes
├── css/
│   ├── common.css       # styles partagés
│   └── pages/           # un fichier par page
├── db/init/
│   ├── 01_schema.sql    # crée les tables
│   └── 02_seed.sql      # données de test
├── docs/captures/       # captures du README
├── index.html
├── panier.html
├── validation-commande.html
├── confirmation.html
├── vue-cuisine.html
├── stocks-du-jour.html
├── docker-compose.yml   # base et Adminer
├── package.json         # outils et commandes
├── package-lock.json    # versions exactes
├── .stylelintrc.json    # règles CSS
├── .env.example         # modèle des réglages
├── .gitignore
├── README.md
└── CONTRIBUTING.md
```

## Pile technique

HTML, CSS, PostgreSQL 16, Adminer, http-server 14.1.1, Stylelint 18.3.0, HTMLHint 1.9.2.

## Prérequis

- Git 2.98.0 : `git --version`
- Node.js 26.15.1 : `node -v`
- npm 12.2.3 : `npm -v`
- Docker 29.10.2 : `docker --version`
- Docker Compose 5.8.1 : `docker compose version`

## Installation

1. Forker le dépôt sur GitHub, puis cloner sa copie. Un dossier est créé.

   ```bash
   git clone https://github.com/VOTRE-PSEUDO/DI_P4_Boulangerie.git
   cd DI_P4_Boulangerie
   ```

2. Créer sa branche. Git affiche `Switched to a new branch`.

   ```bash
   git switch -c type/nom-court
   ```

3. Installer les outils. Le manifeste `package.json` existe déjà (créé avec `npm init -y`).

   ```bash
   npm install
   ```

4. Lire l'audit de sécurité : 3 vulnérabilités modérées, liées à HTMLHint. Ne pas lancer `npm audit fix --force`, qui installe une version plus ancienne.

   ```bash
   npm audit
   ```

5. Créer le fichier de réglages, **avant** de lancer la base.

   ```bash
   cp .env.example .env
   ```

## Variables d'environnement

- `POSTGRES_USER` : utilisateur, ex. `lppc_user`
- `POSTGRES_PASSWORD` : mot de passe, ex. `mot_de_passe_local`
- `POSTGRES_DB` : nom de la base, ex. `lppc_dev`
- `POSTGRES_PORT` : port, `5433` pour éviter un conflit avec un PostgreSQL déjà installé
- `DATABASE_URL`, ex. `postgresql://utilisateur:mot_de_passe@localhost:5433/lppc_dev`, et `PORT`, ex. `3001` : prévues pour la future application

Le fichier `.env` n'est jamais envoyé sur GitHub.

## Base de données

Au premier démarrage, les scripts de `db/init/` créent les tables et ajoutent les données. La deuxième commande doit afficher 4 produits.

```bash
docker compose up -d
docker compose exec db psql -U lppc_user -d lppc_dev -c "SELECT nom, prix FROM produits;"
```

Pour voir la base dans le navigateur : <http://localhost:8080>, avec PostgreSQL, le serveur `db` et les valeurs du `.env`.

## Lancer le site

```bash
npm start
```

Ouvrir <http://localhost:3000> : la page « Les produits du jour » affiche 4 produits.

## Commandes utiles

- `docker compose up -d` : démarre la base
- `docker compose down` : arrête la base
- `npm start` : lance le site
- `npm run lint` : vérifie le HTML et le CSS (24 erreurs CSS déjà connues)
- `npm audit` : cherche les vulnérabilités

## Problèmes fréquents

```text
fish: Unknown command: npm
```

Node.js n'est pas installé. Sur Arch Linux : `sudo pacman -Syu nodejs npm`.

```text
failed to connect to the docker API at unix:///var/run/docker.sock; check if the path is correct and if the daemon is running: dial unix /var/run/docker.sock: connect: no such file or directory
```

Docker n'est pas démarré : `sudo systemctl enable docker.service`, puis redémarrer.

## Choix techniques

- **Docker** : tout le monde a la même base.
- **Stylelint et HTMLHint** : ils vérifient le CSS et le HTML. Sans JavaScript, ESLint n'aurait rien à vérifier.
- **http-server** : il sert le site comme un vrai serveur.
- **Adminer** : il montre le contenu de la base.

## Captures

![Terminal : dépôt cloné, branche docs/preparation-technique active](docs/captures/preuve-1-fork-et-branche.png)

La branche de travail est créée.

![Terminal : conteneur lppc-db démarré et 4 produits dans la table](docs/captures/preuve-3-base-chargee.png)

La base est chargée avec les données de test.

![Navigateur : page Les produits du jour sur localhost:3000](docs/captures/preuve-4-maquette-localhost.png)

Le site est servi en local.