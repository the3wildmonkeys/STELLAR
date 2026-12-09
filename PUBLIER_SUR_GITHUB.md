# 📦 Publier Stellar Studio sur GitHub (sans rien installer)

Ce dossier est **prêt à publier tel quel** :

| Fichier | Rôle |
|---|---|
| `index.html` | Le studio complet (V80). C’est la page que GitHub Pages affiche. |
| `README.md` | La présentation affichée sur la page du dépôt. |
| `LICENSE` | Licence MIT (libre réutilisation, avec mention des auteurs). Change-la si tu préfères une autre licence. |
| `.nojekyll` | Fichier vide : dit à GitHub Pages de servir le site tel quel. **Ne le supprime pas.** |
| `PUBLIER_SUR_GITHUB.md` | Ce guide (tu peux le laisser ou le retirer). |

---

## Étape 0 — Mets tes liens dans le studio (2 min, optionnel)

Ouvre `index.html` avec le Bloc-notes, fais `Ctrl+F` → `COMMUNITY_CONFIG` et remplace :

```js
publicUrl: 'https://TON-PSEUDO.github.io/stellar-studio/',
githubUrl: 'https://github.com/TON-PSEUDO/stellar-studio',
coffeeUrl: 'https://buymeacoffee.com/TON-PSEUDO',
```

Fais pareil dans `README.md` (ligne « Essayer en ligne »).

## Étape 1 — Créer le dépôt

1. Connecte-toi sur **github.com** → bouton **+** en haut à droite → **New repository**.
2. Nom : `stellar-studio` · **Public** · ne coche rien d’autre → **Create repository**.

## Étape 2 — Envoyer les fichiers (glisser-déposer)

1. Sur la page du dépôt vide, clique le lien **« uploading an existing file »**.
2. Glisse **tout le contenu** de ce dossier (`index.html`, `README.md`, `LICENSE`, `.nojekyll`).
   > `.nojekyll` est un fichier caché : dans l’Explorateur Windows, active **Affichage → Afficher → Éléments masqués** pour le voir et le glisser.
3. En bas : **Commit changes**.

## Étape 3 — Activer le site (GitHub Pages)

1. Dans le dépôt : **Settings** → **Pages** (menu de gauche).
2. **Source : Deploy from a branch** · **Branch : `main`** · dossier **`/ (root)`** → **Save**.
3. Attends 1-2 minutes, recharge : le lien apparaît en haut →
   `https://TON-PSEUDO.github.io/stellar-studio/`

C’est en `https://` : la caméra, le micro et la capture de son fonctionnent directement. ✅

## Mettre à jour plus tard

Dépôt → **Add file → Upload files** → glisse le nouvel `index.html` → **Commit changes**. Le site se met à jour en ~1 minute.

## Bonus

- **Release téléchargeable :** dépôt → **Releases → Create a new release** → tag `v80` → joins `index.html` renommé `StellarStudio_V80.html`. Les gens peuvent l’utiliser hors-ligne.
- **Description du dépôt** (roue dentée à droite de « About ») :
  `Studio clip musical 100% navigateur · effets 3D WebGL2 · textes animés · Cut & Mix · export MP4 · 0 installation`
  + coche *Use your GitHub Pages website*.
- **Topics :** `music-video` `webgl2` `audio-visualizer` `video-editor` `vj` `webcodecs` `creator-tools`
