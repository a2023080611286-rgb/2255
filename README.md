# 文創系｜創作榮譽誌

Responsive student awards archive built with plain HTML, CSS, and JavaScript. Student names, awards, counts, contact address, and portfolio entries are demonstration content. Replace them with verified department records before publishing.

## Run locally
Open `index.html` in a browser or run `python -m http.server 8000` from this folder.

## Deploy
Create a GitHub repository and push the project files. In Render choose **New → Blueprint**, connect the repository, and apply the included `render.yaml`. The static site publishes from the repository root and updates when you push changes.

## Update the archive
Edit the `works` array in `app.js`; search and filters update from these entries. Replace the contact email in `index.html`. Portfolio photos use Unsplash URLs and fonts use Google Fonts; swap them for department-approved local assets if you want a self-hosted deployment.
