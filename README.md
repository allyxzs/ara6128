# ⚽ ARA 6128 · Guide · Outdoor Games

[![CI](https://github.com/allyxzs/ara6128/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6128/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6128/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6128/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6128/)

## About
A local-first, trilingual leisure agent for **Outdoor Games** in the **Guide** role. **Function:** Rules of classic street and park games. Friendly guidance, good practices and FAQs.

- ⚽ Rules of classic street and park games
- ⚽ Outdoor Games: start simple, then add gear and distance
- ⚽ Log what worked and review the day afterwards
- ⚽ Pack water, sunscreen, shade and a small first-aid kit

## Screenshot
![ARA 6128 screenshot](docs/screenshot.png)

## Demo
![ARA 6128 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser — travel, location, photo and family data never leave this device.

## Privacy & limits
Private by design: travel, location, photo and family data never leave this device. No accounts, no tracking — everything is saved only in your browser (localStorage). Educational leisure tool: always check official weather, tide, park and safety guidance before you go, and respect local rules and nature.

## Development
Crystal is the primary language: the tested core lives in `src/ara6128.cr` with specs in `spec/ara6128_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
