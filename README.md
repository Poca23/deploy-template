# deploy-template

Trois barrières qui bloquent le déploiement d'un projet si une règle n'est pas respectée : longueur des fichiers, un test par fichier source, tests verts. Chaque échec explique la correction.

Python 3 seul, aucune dépendance. Fonctionne pour n'importe quel langage (la commande de test est configurable).

## Utiliser ce template

1. Bouton **Use this template** en haut de la page GitHub.
2. Clonez votre nouveau dépôt, puis :

```bash
sh deploy/install-hook.sh
python3 deploy/check.py
```

3. Éditez `deploy/config.json` pour votre langage.

Guide complet : [docs/template.md](docs/template.md).

## Contenu

| Fichier                              | Rôle                                        |
| ------------------------------------ | ------------------------------------------- |
| `deploy/check.py`                    | Script des trois vérifications (barrière 1) |
| `deploy/config.json`                 | Réglages par projet                         |
| `deploy/pre-push`, `install-hook.sh` | Hook Git (barrière 2)                       |
| `.github/workflows/ci.yml`           | CI GitHub (barrière 3)                      |
| `tests/run.py`                       | Lanceur de tests d'exemple, à remplacer     |

## Licence

MIT.
