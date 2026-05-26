# Stock & Dépréciation

Application web de gestion de stock pour revendeurs — calcul automatique des prix de vente avec commission, conversion EUR→DT, et dépréciation temporelle.

## Fonctionnalités

- 💱 Conversion EUR → DT (taux configurable)
- 📊 Calcul du prix de vente avec commission revendeur (20–30%)
- 🎯 Marge nette cible configurable (défaut 40%)
- ✏️ Marge éditable article par article
- ⏱️ Dépréciation automatique sur 3 paliers configurables
- 💾 Sauvegarde automatique (localStorage)
- 📱 Responsive : fonctionne sur desktop et mobile

## Déploiement Vercel

### Option 1 — Via GitHub (recommandé)
1. Crée un repo GitHub et pousse ce dossier
2. Va sur [vercel.com](https://vercel.com) → New Project
3. Importe le repo GitHub
4. Clique Deploy — c'est tout !

### Option 2 — Via Vercel CLI
```bash
npm install -g vercel
vercel login
vercel --prod
```

## Structure
```
stock-app/
├── index.html     # Application complète (responsive)
├── vercel.json    # Configuration Vercel
└── README.md
```
