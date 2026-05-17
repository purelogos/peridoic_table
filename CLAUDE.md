# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Korean-language, static HTML periodic table educational website. No build system, no package manager, no server required — open any HTML file directly in a browser. All 118 elements are covered.

## Running the Site

Open `index.html` directly in a browser. No build or install step needed.

For audio effects (in `quiz.html` and `quiz-result.html`) to work, serve over HTTP rather than `file://`:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Architecture

### Page Structure

| File | Purpose |
|------|---------|
| `index.html` | Main periodic table grid (all 118 elements, color-coded by category) |
| `quiz.html` | 10-question interactive quiz (mix of multiple-choice and free-text) |
| `quiz-result.html` | Quiz results page — reads score and answers from URL query params |
| `alkali.html` | Category detail page: alkali metals (Li, Na, K) |
| `alkaline.html` | Category detail page: alkaline earth metals (Be, Mg, Ca) |
| `metalloid.html` | Category detail page: metalloids (B, Si, Ge) |
| `elements/[symbol].html` | Individual element detail pages (117 files, lowercase symbol) |

### Key Design Decisions

**No shared stylesheet or JS module.** Every page embeds its own `<style>` block and any needed `<script>`. When editing styles, changes must be replicated manually across pages if consistency is needed.

**Element data lives only in `quiz.html`.** The full dataset (all 118 elements with Korean name, symbol, atomic number, and classification) is a hardcoded JavaScript array starting at line 169. Individual `elements/*.html` pages do not share this data — they repeat the content in prose form.

**Quiz → results flow via URL params.** `quiz.html` redirects to `quiz-result.html?correct=N&wrong=N&results=[...]`. The results page reads these with `URLSearchParams` and renders them; it holds no state itself.

**Audio from external CDN.** Sound effects load from `assets.mixkit.co`. They will fail silently (errors caught and logged) when offline or when served from `file://` in some browsers.

### Element Classification: CSS Classes vs. Korean Labels

The CSS classes in `index.html` and the Korean classification strings in `quiz.html` are separate systems:

| CSS class | Korean (quiz.html) |
|-----------|---------------------|
| `alkali-metal` | 알칼리 금속 |
| `alkaline-earth` | 알칼리 토금속 |
| `transition-metal` | 전이 금속 |
| `post-transition` | 전이 후 금속 |
| `metalloid` | 준금속 |
| `nonmetal` | 비금속 |
| `noble-gas` | 비활성 기체 |
| `lanthanide` | 란타넘족 |
| `actinide` | 악티늄족 |
| `unknown` | — |

### Element Detail Page Template

All `elements/*.html` pages follow the same structure:
- Header: symbol (large), Korean name + English name, atomic number, classification
- Sections (`<div class="section">`): 기본 정보, 흥미로운 사실, 주요 용도, 자연에서의 존재
- Back link: `<a href="../index.html" class="back-link">`

### Naming Conventions

- Element page filenames: lowercase chemical symbol (`h.html`, `he.html`, `fe.html`)
- CSS classes: hyphen-separated lowercase (`alkali-metal`, `noble-gas`)
- All user-visible text is in Korean; English names appear in parentheses where shown
