# QR Code Generator

A lightweight, browser-based QR code generator. Enter a link or text, choose a
size, generate a QR code, and download it as a PNG.

## Live Demo

[Open the QR Code Generator](https://qrcode-generator-custm.vercel.app/)

## Features

- Generate a QR code from any link or text.
- Choose small, medium, or large output size.
- Download the generated QR code as a PNG.
- Use the app directly in a modern web browser; no build step is required.

## Run Locally

Open `index.html` in a web browser. The QR code library is loaded from
cdnjs.cloudflare.com, so an internet connection is needed.

## Push to GitHub

Create an empty repository on GitHub, then run these commands from the project
folder. Replace the GitHub username and repository name with your own:

```bash
git remote add origin https://github.com/<YOUR-USERNAME>/<YOUR-REPOSITORY>.git
git add README.md index.html .gitignore
git commit -m "Add QR code generator"
git branch -M main
git push -u origin main
```

The `.vercel` folder is excluded from Git and should not be committed.
