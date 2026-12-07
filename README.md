# Jonathan Molina — Developer Portfolio

A responsive, dependency-free developer portfolio, designed to work locally and on GitHub Pages. Includes the actual demo screenshots of Delivery Earnings Tracker and FungiLib, with links to their source, release and live demo.

## Run locally

Open `index.html` in a browser, or run `python -m http.server 8000` from this folder and visit `http://localhost:8000/`. No npm install is necessary.

## Publish on GitHub Pages

1. Create a **public** repository called `ghost47x.github.io` at https://github.com/new. Do not initialize with a README if using the terminal commands below.
2. Open the extracted folder in VS Code. Run:

```powershell
git init
git add .
git commit -m "Publish developer portfolio"
git branch -M main
git remote add origin https://github.com/ghost47x/ghost47x.github.io.git
git push -u origin main
```

3. In repository Settings → Pages, select Deploy from a branch, `main`, `/ (root)`; save. The intended URL is `https://ghost47x.github.io/` after successful deployment.

## Customize

Edit `index.html` for your information, `styles.css` for the design, and `script.js` for the mobile navigation. The site uses no external scripts, fonts or analytics. Add an approved public résumé PDF, contact email and LinkedIn URL once available. Shipfast is intentionally omitted until its source can be recovered. The FungiLib demo is a collaborative project and uses fictional specimen data; the portfolio does not claim ownership of team work or a production lab deployment.
