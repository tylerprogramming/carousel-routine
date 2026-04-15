# Carousel Routine

Self-contained Instagram carousel generator for Claude Code Routines.

## What It Does

Takes a JSON slide definition and generates a 6-slide Instagram carousel (PNGs + PDF) using PIL. No external APIs needed.

## Design System

- Background: warm cream `#F5F0E8`
- Primary text: near-black `#1C1C1C`, bold
- Accent: terra cotta `#C4713A`
- Dimensions: 1080x1350 (4:5 ratio)
- 6-slide structure: Cover, Pain, Solution, How, Results, CTA

## Usage

```bash
pip install -r requirements.txt
python3 generate_carousel.py slides.json output/
```

## Routine Prompt

This repo is designed to be attached to a Claude Code Routine. The routine:
1. Receives a topic (via schedule or API trigger)
2. Generates the slide JSON based on the topic
3. Runs `generate_carousel.py` to render PNGs + PDF
4. Outputs the carousel to the repo's `output/` directory

## Files

- `generate_carousel.py` - PIL-based carousel renderer
- `example_slides.json` - Sample slide definition
- `assets/` - Logo assets for cover slides
- `requirements.txt` - Python dependencies (Pillow, numpy)
