# restaurant_management

## Rôle
Restauro : gestion de restaurant et caisse tactile (POS).

## Stack
Node.js (serveur dans `server/`), client React + Vite + Tailwind + TypeScript dans `client/`, SQLite (`restaurant.db`).

## Lancer
```bash
./start.sh            # lance tout sur le port 3001
# développement : cd server && npm run dev ; cd client && npm run dev
```

## Tester
Tests de bout en bout : lancer d'abord l'application (`./start.sh`), puis :
```bash
node tests/e2e/run_all_e2e.js          # tous les niveaux (tier1 à tier4)
node tests/e2e/run_all_e2e.js tier1    # un seul niveau
```
Autre adresse que http://localhost:3001 : variable `TEST_BASE_URL`.
