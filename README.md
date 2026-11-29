# EcoTrack Analytics

## Binôme et groupe

- Étudiant 1 : CHAPON Lucas
- Étudiant 2 : ROUVEURE Clément
- Groupe : A1

Une organisation souhaite analyser des séries de mesures et conserver les résultats. Depuis une page React, l’utilisateur lance un calcul. L’API Node.js demande au service Python de calculer la moyenne et le maximum, puis enregistre le résultat dans PostgreSQL. La page affiche le résultat et l’historique.

```mermaid
flowchart TD
    F["Frontend React"] -->|"Requête depuis le navigateur"| A["API Node.js"]
    A -->|"Nombres"| W["Worker Python"]
    W -->|"Moyenne et maximum"| A
    A -->|"Sauvegarde et historique"| D["PostgreSQL"]
    A -->|"Résultat et historique"| F
```

Le JavaScript React s’exécute dans le navigateur. Le conteneur frontend sert les fichiers de la page. Le navigateur appelle localhost:5000 ; dans Docker, l’API contacte worker et db par leur nom de service.

## Votre mission

## Installation et lancement

### Environnement Python local

```powershell
cd worker
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -c "import sys; print(sys.executable)"
python app.py
```

Le chemin affiché par `sys.executable` doit contenir `.venv`. La santé du worker peut être vérifiée sur `http://localhost:8000/health` : `{"status":"ok"}`.

### Docker Compose

Après un clonage, recréer le secret sans le versionner :

```powershell
Set-Content -Path .\db_password.txt -Value "ChoisirUnMotDePasseLong" -NoNewline
docker compose config -q
docker compose up -d --build
```

Arrêter l'application :

```powershell
docker compose down
```

Pour supprimer aussi les données PostgreSQL persistantes :

```powershell
docker compose down -v
```

## Preuves de vérification

- **Validation Compose** : `docker compose config -q` s'est terminé sans erreur.
- **Construction et démarrage** : `docker compose up -d --build` a construit les trois images et démarré les quatre services.
- **États des conteneurs** : `docker compose ps -a` affiche `frontend`, `api`, `worker` et `db` actifs; `worker` et `db` sont `healthy`.
- **Frontend** : `http://localhost:3000` affiche la page EcoTrack avec le formulaire et l'historique.
- **Statut backend** : `GET http://localhost:5000/status` retourne `{"api":"ok","db":"ok","worker":"ok"}`.
- **Worker** : le health check interne retourne `{"status":"ok"}` depuis le conteneur `worker`.
- **Calcul** : `POST http://localhost:5000/analyze` avec `{"numbers":[10,20,30]}` retourne la moyenne `20` et le maximum `30`, puis crée l'entrée id `1`.
- **Persistance** : `GET http://localhost:5000/history` retourne l'analyse enregistrée. Après `docker compose restart db`, le statut reste `ok`, ce qui confirme que les données sont conservées dans le volume `ecotrack_db_data`.
- **PostgreSQL** : `docker compose exec db pg_isready -U etudiant -d appdb` retourne `accepting connections`.
- **Réseaux** : `ecotrack_backend` relie `api`, `worker` et `db`; `ecotrack_frontend` relie `frontend` et `api`. Le réseau backend est interne et PostgreSQL n'est pas publié sur l'hôte.
- **Secret** : `db_password.txt` est fourni localement et exclu par `.gitignore` et par Compose monté dans `/run/secrets/db_password` pour PostgreSQL et l'API. Il ne doit jamais être ajouté au dépôt.

### 1. Identifier les services

| Dossier ou service | Technologie | Commande de lancement | Port |
|---|---|---|---|
| frontend | React et serveur Node.js | npm run build puis npm start | 3000 |
| api | Node.js Express | npm start | 5000 |
| worker | Python Flask | python app.py | 8000 |
| db | Image postgres:15-alpine | À configurer dans Compose | 5432 interne |


### 2. Tester Python avec un venv

Windows PowerShell :

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Linux ou macOS :

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Puis :

```bash
python -m pip install -r requirements.txt
python -c "import sys; print(sys.executable)"
python app.py
```

Le chemin Python doit contenir .venv. Ouvrir http://localhost:8000/health : résultat attendu {"status":"ok"}.


### 3. Créer les images

### 4. Configurer Compose

### 5. Ajouter le secret

### 6. Lancer et vérifier

À la racine, après création des fichiers Docker :

```bash
docker compose config -q
docker compose up -d --build
docker compose ps -a
```

Ouvrir http://localhost:3000 pour l’interface et http://localhost:5000/status pour vérifier les trois services backend.


Si nécessaire :

```bash
docker compose logs api
docker compose logs worker
docker compose logs db
docker compose logs frontend
```

### 7. Compléter le dépôt et remettre

Inclure le code fourni, les trois Dockerfiles, les .dockerignore, compose.yaml, requirements.txt, .gitignore et ce README complété.

Ajouter ici :

- Les noms du binôme et le groupe.
- Vos commandes de lancement et d’arrêt.
- Vos preuves : commande ou action, résultat observé et explication.
- Les vérifications du calcul, de la persistance, des réseaux et du secret.

Exclure db_password.txt, .env, .venv et node_modules. Après un nouveau clonage, un lecteur doit pouvoir recréer le secret et démarrer l’application.

Déposer le lien du dépôt GitLab dans le devoir Moodle avant l’échéance annoncée. Donner accès à l’enseignante.

### Endpoints fournis

| Service | Méthode et chemin | Rôle |
|---|---|---|
| worker | GET /health | Vérifier Python |
| worker | POST /analyze | Recevoir {"numbers":[10,20,30]} et calculer |
| api | GET /health | Vérifier le processus Node.js |
| api | GET /status | Vérifier PostgreSQL et worker |
| api | POST /analyze | Calculer via Python et enregistrer |
| api | GET /history | Lire les 50 derniers résultats |
