# Mastering-vibe

Démo de SaaS de mastering audio en ligne. 100 % navigateur (Web Audio API) : aucun fichier n'est envoyé sur un serveur.

## Fonctionnalités

- Déposez un fichier audio (WAV, MP3…)
- Chaîne de mastering : EQ (shelfs 80 Hz / 10 kHz) → compresseur → gain → limiteur -1 dBTP
- Presets : Chaleureux, Punchy, Ouvert, Neutre
- Écoute A/B original vs masterisé, VU-mètre, mesures LUFS/peak
- Export du master en WAV (rendu hors ligne)

## Utilisation

Ouvrez simplement `index.html` dans un navigateur, ou servez le dossier :

```bash
npx serve .
```

## Structure

- `index.html` — application complète (HTML + CSS + JS, aucune dépendance)

## Licence

MIT — SMZ Studio
