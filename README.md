# JalaKU Landing Page

Marketing landing page for **JalaKU**, a marketplace app that connects fishers
directly with buyers of fresh fish. The app itself lives in
[galangsigma/jalaku](https://github.com/galangsigma/jalaku).

![JalaKU landing page](docs/hero.png)

## Sections

- **Hero** with the value proposition and download call to action
- **Why JalaKU**: the problem of long distribution chains and low prices for
  fishers
- **Main features**: JalaKU Jual-Beli (marketplace), JalaKU Lacak (GPS
  tracking of the catch) and JalaKU Selamat (safety and SOS)
- **Advantages** and **who it is for** (buyers and fisher partners)
- **Team** and contact footer

The page is responsive and has a light/dark mode toggle.
[Full-page screenshot](docs/full-page.png).

The statistics in the hero (registered fishers, kilograms sold) are
illustrative figures for the concept, not live data.

## Author

Designed and built by **Galang Saktiari**
([@galangsigma](https://github.com/galangsigma)).

## Tech

A single static `index.html` styled with Tailwind CSS (CDN), Google Fonts and
Material Symbols. No build step.

## Running

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```
