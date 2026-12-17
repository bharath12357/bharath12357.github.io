# Bharath S.R. — GitHub Pages Portfolio

A responsive single-page portfolio built with HTML, CSS and vanilla JavaScript.

## 1. Open in VS Code

1. Extract `bharath-portfolio.zip`.
2. Open the extracted `bharath-portfolio` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

## 2. Personalize before publishing

- Add your latest resume as `assets/resume.pdf`.
- In `index.html`, replace each project link currently pointing to `https://github.com/bharath12357` with that project's exact public repository URL.
- Add project screenshots if you have them; the current project artwork is made with CSS.
- Verify all project descriptions and metrics are accurate and up to date.
- Add your LinkedIn URL if you want it displayed.
- Google Fonts are loaded online; the site still works with fallback fonts if unavailable.

## 3. Publish using GitHub Pages

Create a **public** GitHub repository named exactly:

`bharath12357.github.io`

Then open a terminal in this folder and run:

```bash
git init
git add .
git commit -m "Create portfolio website"
git branch -M main
git remote add origin https://github.com/bharath12357/bharath12357.github.io.git
git push -u origin main
```

On GitHub:
1. Open the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`.
5. Click **Save**.

Your site will be published at:

https://bharath12357.github.io/

Publishing may take a few minutes. If you already have a repository with this name, back it up before replacing its contents.

## 4. Updating your portfolio

Edit the files in VS Code, then run:

```bash
git add .
git commit -m "Update portfolio"
git push
```

GitHub Pages will deploy the new version automatically.

## Notes

- GitHub Pages hosts static files. It does not run Python, Flask, FastAPI, Node servers, or databases.
- The resume button expects `assets/resume.pdf`. Add your PDF before publishing.
- Project links are intentionally set to your GitHub profile as placeholders; replace them with exact repository links.
