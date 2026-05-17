# askclaude

Second avis Claude Code depuis le terminal. Pose une question, reçois une critique franche.

## Installation

**Prerequis :** Claude Code CLI installe (`npm i -g @anthropic-ai/claude-code`)

```bash
curl -sS https://raw.githubusercontent.com/pcx-wave/askclaude/main/askclaude > ~/.local/bin/askclaude
chmod +x ~/.local/bin/askclaude
```

## Usage

```bash
askclaude review "que penses-tu de ce plan ?"
askclaude quick "bug ici ?"
askclaude review --file script.py "securite ?"
askclaude review --git-diff 3 "review ces commits"
cat plan.md | askclaude review "est-ce coherent ?"
```

### Modes

| Mode | Modele | Usage |
|------|--------|-------|
| `review` (defaut) | Sonnet 4-6 | Revue detaillee, critique structuree |
| `quick` | Haiku 4-5 | Avis rapide, 3 lignes max |

### Options

| Option | Effet |
|--------|-------|
| `-m, --model` | Forcer le modele (haiku\|sonnet) |
| `-f, --file PATH` | Inclure un fichier dans le contexte |
| `-g, --git-diff N` | git diff HEAD~N comme contexte |
| `-t, --template NAME` | Template de prompt specialise |
| `--cost` | Afficher le cout estime |
| `--history` | Voir l'historique des appels |

### Templates

Passe `-t security` ou `-t architecture` pour des analyses specialisees.

| Template | Usage |
|----------|-------|
| `default` | Avis general (forces/faiblesses/suggestions) |
| `security` | Audit securite (injection, auth, donnees, etc.) |
| `architecture` | Analyse archi (couplage, flux, scalabilite) |

## Integration Vibe

Si tu utilise [Mistral Vibe](https://github.com/mistralai/vibe), ce dossier est un skill pret a l'emploi :

```bash
# Copie ou lie dans tes skills Vibe
ln -sf ~/.vibe/skills/askclaude ~/.vibe/skills/askclaude
```

La SKILL.md permet d'invoquer `askclaude` depuis Vibe avec des declencheurs comme "demande a claude" ou "second avis".

## Licence

MIT
