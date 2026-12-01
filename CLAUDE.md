# UI Designer : contexte pour Claude

Logiciel de bureau (Electron et TypeScript, hors ligne) pour dessiner des interfaces web et des HUD, exportées en un
seul fichier HTML lisible par les IA.

## Fiche du projet
| Réglage | Valeur |
|---|---|
| Diffusion | GitHub public |
| Branche principale | main (branches au besoin) |
| Commit | après étape testée |
| Push | avec le commit |
| Déploiement | sans objet |
| Release | installateur Windows à chaque version ; tag et publication sur ordre |
| Version | `package.json` |
| Langue du code et des commits | anglais |
| Langue de l'interface et de la documentation | français (`docs/`) |
| Licence | Unlicense |

## Commandes
- `npm run check` puis `npm run build` ; lancer avec `npm start`.
- Test visuel automatisé : démarrer avec `--remote-debugging-port=9333` et piloter par CDP. Ne laisser aucune fenêtre
  Electron ouverte.
- Nouvelle version : `npm run dist` (fichiers dans `release/`, non versionnés), vérifier que l'exe démarre et le
  signaler. Linux est un bonus construit par GitHub Actions au tag `vX.Y.Z` ; ne jamais modifier le code juste pour
  Linux.

## Règles
1. Tu tiens la documentation (`README.md`, `docs/`, `CHANGELOG.md`), les tests (`tests/`, Vitest) et les journaux.
2. Couches strictes : `domain` ne dépend de rien ; `application` de domain ; `infrastructure` de domain et application ;
   `presentation` de tout ; `main` et `preload` sont les racines Electron (`docs/architecture.md`).
3. Le document est immuable ; toute modification passe par `EditorStore`.
