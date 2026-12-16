# BharatJobs · Product Showcase

A one-page showcase of **BharatJobs**, a React Native job app for India's frontline workforce, for my resume: what it does, a recording and real screens from the iPhone simulator, how it was built and the tech behind it.

**Source code:** https://github.com/Abhishek25062001/BharatJob

> BharatJobs is a personal project. It runs on built-in demo data: the companies, recruiters, people and jobs in the app and on this page are fictional. Fonts are Sora, Inter and Noto Sans Devanagari (SIL Open Font License), loaded from Google Fonts.

---

## What's on the page

| Section | What it shows |
|---|---|
| Hero | Name, Hindi tagline, one-line pitch, my name and role, contact links, and the home screen in a phone frame |
| Demo | A 50-second iPhone recording: open a matched job, apply, watch the status change, chat with the recruiter |
| Screens | 12 simulator screenshots in phone frames, from language choice to profile |
| Scope | Four figures you can check in the code: 27 screens, 8 languages, 13 categories, 7 filters |
| Features | Six feature cards and the application stages |
| What I built | Six engineering highlights and an architecture diagram |
| Tech | The stack, grouped into Mobile, App internals, UI and Tooling |
| Code | Link to the source on GitHub |

The page is plain HTML, CSS and JavaScript in one file, with no build step. The only outside resource is Google Fonts.

---

## Folder structure

```
bharatjob-showcase/
├── index.html              # the whole page: HTML, CSS and JS
├── README.md
└── assets/
    ├── logo.svg            # BharatJobs logo (header, footer, favicon)
    ├── icon.png            # 1024px app icon (apple-touch-icon)
    ├── og-banner.jpg       # 1200×630 preview image when the link is shared
    ├── videos/ios.mp4      # demo recording, 590px wide, ~1.3 MB
    └── images/screens/     # 720px-wide JPEGs of the simulator screenshots
```

`images/screens/` also has a few spare captures that the page doesn't use yet (`onboarding`, `otp`, `setup`, `applied-success`); add them to `CONFIG.screens` if you want them in the gallery.

---

## Preview locally

From the BharatJob project folder, start the `showcase` preview (`.claude/launch.json`), or run a static server inside this folder:

```bash
npx serve .
```

On macOS, `python3 -m http.server` may be blocked from reading the Desktop folder.

---

## Editing: everything is in `CONFIG`

Open `index.html` and find `const CONFIG = {` near the bottom.

| Field | What it does |
|---|---|
| `name`, `role` | Shown in the hero, footer and browser tab |
| `contact.email` / `linkedin` / `github` | Icon links in the hero and text links in the footer. Leave one empty to hide it |
| `website`, `playStore`, `appStore` | Empty for now. Fill them in and the download buttons go live |
| `hero` | The phone image in the hero |
| `videos.ios` | The demo recording, its poster and a fallback image |
| `demoSteps` | The numbered steps beside the recording |
| `screens` | The gallery: image, title and caption for each screen, in order |
| `scope`, `highlights`, `tech`, `github` | The figures, highlights, stack and repo cards |

To add a new screen, capture it from the simulator and export it at 720 px wide:

```bash
xcrun simctl io booted screenshot shot.png
ffmpeg -i shot.png -vf scale=720:-2 -q:v 3 assets/images/screens/new.jpg
```

---

## Deploy

Any static host works.

**GitHub Pages:** push this folder to its own repository, then **Settings → Pages → Deploy from a branch → `main` / root**.

**Netlify Drop:** drag the `bharatjob-showcase` folder onto <https://app.netlify.com/drop>.

**Vercel:** run `npx vercel --prod` inside this folder.

---

## Before sharing: checklist

- [ ] Name, role and contact links are correct
- [ ] App changes pushed to the BharatJob repository, so the code link shows the finished app
- [ ] Deployed and checked on a phone
- [ ] Link added to the resume and the other showcases
