# PenduPy-Jeu-du-Pendu-en-Python-API-indices-

Jeu du pendu en ligne de commande, écrit en Python, avec :
- récupération d’un mot aléatoire via API
- indices (définition du mot) via API dictionnaire
- couleurs dans le terminal (Colorama)
- gestion des erreurs réseau (timeouts + retries)

> @sherv — 2026

---

## Fonctionnalités

- 🎲 **Mot aléatoire** via `random-word-api.herokuapp.com`
- 💡 **Indice automatique** (définition) via `dictionaryapi.dev`
- 🌍 **Choix de langue** : `fr`, `en`, `es`, `ch`
- 🎨 **Affichage coloré** (Colorama)
- 🛡️ **Résilience réseau** : timeout + retries (HTTPAdapter / urllib3 Retry)
- 🔁 **Rejouer** en fin de partie

---

## Dépendances

- Python 3.8+ (recommandé)
- `requests`
- `colorama`
- `urllib3` (souvent déjà installé via requests, mais autant l’avoir)

---

## Installation

```bash
git clone https://github.com/Shervinhtmlcssjs/PenduPy-Jeu-du-Pendu-en-Python-API-indices-.git

