# Khmer wedding e-invitation (Vite)

## Run
```
npm install
cp .env.example .env     # set VITE_SITE_URL to your live address
npm run dev              # preview
npm run build            # output in dist/
```

## Edit
- `src/data/wedding.js`: names are in markup/i18n; date, venue, map link, programme, gallery id list live here.
- `src/i18n.js`: envelope + cover text (Khmer / English). Section text is in `index.html` as `data-km` / `data-en`.
- Photos: `npm run images` converts `photos-source/` to WebP (640/1280/2000) and strips GPS/EXIF.
- Music: `public/audio/music.mp3`. QR images: `public/img/qr-aba.jpg`, `qr-cm.jpg`.

## Publish
1. Create a **private** GitHub repo, then `git init && git add . && git commit -m init && git remote add origin <url> && git push -u origin main`.
2. vercel.com > Add New Project > import the repo (Vite is detected). Add env var `VITE_SITE_URL` = the project's URL, deploy.
3. Test the link in Telegram and Messenger (previews can be cached, send a fresh link after changes).
