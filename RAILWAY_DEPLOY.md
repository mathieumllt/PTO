# Déploiement Railway (Play That One)

## 1) Connecter le repo
1. Ouvre Railway > **New Project** > **Deploy from GitHub repo**.
2. Sélectionne ce repo.

## 2) Variables d'environnement
Ajoute les variables suivantes dans Railway:

- `PTO_ADMIN_PASS` = mot de passe admin
- `FLASK_SECRET_KEY` = clé secrète Flask
- `CORE_DIR` = `/data/core` (recommandé pour persistance)

## 3) Volume persistant
Dans le service Railway:
1. Onglet **Volumes** > **New Volume**
2. Mount path: `/data`

Avec `CORE_DIR=/data/core`, les votes, états et uploads persistent après redéploiement.

## 4) Déployer
Railway utilisera automatiquement:
- `railway.json`
- `Procfile`

Puis expose l'URL publique de l'app.

## 5) Vérification rapide
- `/` doit charger l'interface de vote.
- `/inter.html` doit charger l'interface interprète.
- `/addsong.html` doit charger le panneau de contrôle.
