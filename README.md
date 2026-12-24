# Atelier DevOps - Calcul de moyenne

Application web minimale utilisée pour l'atelier CI/CD.

## Tests locaux

```bash
npm test
npm run build
```

Le dossier `dist/` contient le site prêt à être publié.

## GitHub Pages

Le workflow [`deploy.yml`](.github/workflows/deploy.yml) publie automatiquement le contenu de `dist/` après chaque fusion dans `main`.

- Dépôt : https://github.com/elboutaybimohamedamine/atelier-devops
- Pages : https://elboutaybimohamedamine.github.io/atelier-devops/
