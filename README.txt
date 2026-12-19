Everything for the website is in this one folder: index.html and the img folder.
Fonts are built into index.html. _headers is only used by Netlify and Cloudflare Pages.

GitHub Pages: put the CONTENTS of this folder at the root of the repository (index.html and img/ side by side), then Settings > Pages > deploy from branch.
The GitHub website uploader stops at 100 files per upload and there are 313 images, so use git or GitHub Desktop:
  git add -A && git commit -m "Add site" && git push
