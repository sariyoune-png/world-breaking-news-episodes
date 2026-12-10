# World Breaking News – Episodes

## 📲 Télécharger l'app

**[Télécharger World Breaking News pour Android (v1.2)](https://github.com/sariyoune-png/world-breaking-news-episodes/releases/latest/download/WorldBreakingNews.apk)**

Ouvrez ce lien dans le navigateur de votre téléphone, puis ouvrez le fichier téléchargé pour l'installer (autorisez l'installation d'applis de sources inconnues si Android le demande).
Ce lien pointe toujours vers la dernière version publiée.

Daily World Breaking News episodes (A2–B1 English).

The Android app reads the episode list from:

```
https://raw.githubusercontent.com/sariyoune-png/world-breaking-news-episodes/main/index.json
```

Each entry in `index.json` (newest first) points to a folder `episodes/YYYY-MM-DD/` containing:

- `script_A.md` – version A, montage script (visual cues in French, spoken text in English)
- `script_B.txt` – version B, teleprompter text (spoken English only)
- `World_Breaking_News_Audio.mp3` – episode audio (~15 min, mono MP3)
- `World_Breaking_News_Worksheet.pdf` – learner worksheet (headlines, vocabulary, exercises)

File URLs are `https://raw.githubusercontent.com/sariyoune-png/world-breaking-news-episodes/main/` + the path given in `index.json`.
The index keeps at most the 60 most recent episodes.
