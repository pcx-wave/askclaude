---
name: askclaude
description: Soumet un plan, du code, ou une question à Claude Code pour obtenir un second avis. Utilisez ce skill quand vous voulez confronter l'approche proposée par Vibe avec l'opinion de Claude, ou pour tout avis externe.
user-invocable: true
allowed-tools:
  - bash
  - read_file
  - grep
---

# AskClaude Skill

Délègue à `askclaude` — CLI bash installée séparément (voir README).

## Usage dans Vibe

```bash
askclaude review "que penses-tu de ce plan ?"
askclaude quick --file script.py "bugs ?"
askclaude review --git-diff 3 --template security "review ce commit"
echo "$CONTEXT" | askclaude review "est-ce cohérent ?"
askclaude review --model haiku "avis rapide mais complet"
```

Pas besoin de construire le contexte manuellement — le script s'en charge.
Afficher la réponse brute de Claude. L'utilisateur veut son avis, pas un résumé.

## Installation

```bash
# Depuis les sources du skill
ln -sf ~/.vibe/skills/askclaude/askclaude ~/.local/bin/askclaude

# Ou depuis GitHub (quand publié)
# curl -sS https://raw.githubusercontent.com/.../askclaude > ~/.local/bin/askclaude
# chmod +x ~/.local/bin/askclaude
```

Prérequis : `claude` CLI installé (`npm i -g @anthropic-ai/claude-code`).

## Référence rapide

| Commande | Effet |
|----------|-------|
| `askclaude review "..."` | Revue détaillée, Sonnet 4-6 |
| `askclaude quick "..."` | Avis rapide, Haiku 4-5, --brief |
| `askclaude --model haiku` | Forcer Haiku |
| `askclaude --file path` | Inclure un fichier dans le contexte |
| `askclaude --git-diff 3` | Contexte = git diff HEAD~3 |
| `askclaude --template security` | Template spécialisé |
| `askclaude --cost` | Afficher le coût estimé |
| `askclaude --history` | Voir l'historique |
| `askclaude --help` | Aide complète |

## Déclencheurs

- "demande à claude"
- "avis de claude"
- "askclaude"
- "second avis"
- "quest-ce que claude en pense"
- "soumet à claude"
- "review by claude"
