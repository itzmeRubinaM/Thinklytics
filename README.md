<div align="center">

# Thinklytics

**A small React starting point for an analytics dashboard.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222222)

[Demo link](https://thinklytics.vercel.app) · [App component](src/App.jsx) · [Scripts](package.json)

</div>

## What runs today

The current screen renders **Welcome to Thinklytics**. Start here to trace how React puts a component on the page. Charts, metrics and data connections are future work.

## Run locally

Install Node.js and npm, then run the following in a terminal.

```sh
git clone https://github.com/itzmeRubinaM/Thinklytics.git
cd Thinklytics
npm install
npm start
```

Open the local URL printed by the development server. Edit the heading in [App.jsx](src/App.jsx) and save to see the change.

## Follow the render path

| File | Role |
| --- | --- |
| [public/index.html](public/index.html) | HTML page that hosts the app |
| [src/index.js](src/index.js) | React entry point |
| [src/App.jsx](src/App.jsx) | Visible welcome screen |

Run `npm run build` to produce the static site in `build/`.

## A first dashboard milestone

- [ ] Define a metric, its unit and its reporting period.
- [ ] Show a summary card with a clear empty state.
- [ ] Add a trend chart and an accessible table for the same values.
