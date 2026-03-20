# Claude Template

Fichiers `.claude/` (skills + rules) injectés automatiquement dans tous les repos du dossier `Git/` via `git-sync.sh`.

Ajouter des skills ou rules ici → ils seront propagés à tous les projets au prochain cycle de sync.

## Structure

```
.claude/
├── skills/
│   └── agent-browser/   # Automatisation navigateur
└── rules/
    └── agent-browser.md  # Règles d'installation et usage
```
