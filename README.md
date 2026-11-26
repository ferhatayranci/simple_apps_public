# Simple Apps

Three small web apps written in **Python**. They run in the browser with [PyScript](https://pyscript.net) and are hosted for free with **GitHub Pages**.

**Live site:** https://ferhatayranci.github.io/simple_apps_public/

| App | What it does | Link |
|-----|--------------|------|
| Tip & Bill Splitter | Works out the tip, the total and what each person pays | [Open](https://ferhatayranci.github.io/simple_apps_public/tip-splitter/) |
| Focus Timer | Pomodoro-style timer with focus sessions and breaks | [Open](https://ferhatayranci.github.io/simple_apps_public/focus-timer/) |
| Unit Converter | Converts length, weight, speed and temperature | [Open](https://ferhatayranci.github.io/simple_apps_public/unit-converter/) |

## Structure
```
index.html                  Home page linking to the apps
tip-splitter/               main.py (logic), index.html, style.css
focus-timer/                main.py (logic), index.html, style.css
unit-converter/             main.py (logic), index.html, style.css
.github/workflows/pages.yml Publishes the site on every push to main
```

## Run it locally
PyScript loads each app's `main.py`, so use a small local web server:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages
In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**. Every push to `main` redeploys the site.
