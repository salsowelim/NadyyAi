# NadyyAi

Identify Quran reciters by voice using deep learning.

## What is NadyyAi?

NadyyAi is a research project that recognises Quran reciters from short audio clips. A user records a few seconds of recitation on their phone and the app returns the reciter's name — even from audio the system has never heard before.

The project covers the full pipeline: from collecting and preparing audio data, to training a deep learning model, to serving predictions through a mobile app.

## How it Works

1. **Record** — the user records a short clip of Quran recitation
2. **Identify** — the audio is sent to the server, which extracts a voice signature and matches it against a gallery of known reciters
3. **Result** — the app displays the reciter's name and a confidence score

## Project Structure

| Path | Description |
|---|---|
| `dataset/` | Reciter and sura metadata |
| `pipeline/` | Data preparation and feature extraction |
| `model/` | Deep learning model |
| `server/` | Inference API |
| `client/` | Mobile app |
| `notebooks/` | Training notebooks |

## Dataset

The dataset covers **2000+ reciters** across all 114 suras of the Quran, sourced from publicly available recitation archives.

## Status

Work in progress.

---

> This project was developed with the assistance of [Claude](https://claude.ai), an AI assistant by Anthropic.
