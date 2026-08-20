# Corpus Transcript Reader

A tiny static browser app for making PRESEEA-style sociolinguistic transcripts easier to follow while listening.

## What it does

- Opens a `.txt` transcript locally in the browser.
- Separates interviewer (`E.`) and interviewee (`I.`) turns.
- Renders timestamps as clickable buttons.
- Can load a local audio file and jump to transcript timestamps.
- Makes common transcription markup readable.
- Lets the user hide/show annotations, sound events, and pause marks.
- Includes transcript search.
- Provides a raw-markup view.

## Privacy

The app is completely static. Transcript and audio files are read by JavaScript in the user's browser and are not uploaded or stored by this site.

## Corpus material

This repository intentionally contains **no PRESEEA transcripts or recordings**. Users obtain corpus materials from their original source and open their own local copies.

This is an independent tool and is not affiliated with or endorsed by PRESEEA.

## Running locally

Open `index.html` in a modern browser.

For GitHub Pages, put this repository on GitHub, then enable Pages for the repository's main branch/root directory.

## Current parser philosophy

PRESEEA-style files are not always strict XML. The parser is deliberately tolerant of small inconsistencies, including straight/curly quotes and minor tag/prefix irregularities.

The readable display does not alter the source file. The "raw markup" toggle always exposes the original turn text.

