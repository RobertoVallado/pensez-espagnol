# Pensez Espagnol

Landing page for **Pensez Espagnol**, personalized Spanish lessons for French speakers, focused on real conversation, culture and confidence.

**Live:** https://pensez-espagnol.robertovallado.dev

A fully static React single-page app: no backend, no database. It also serves as a reusable bilingual landing-page stencil (it was the starting point for [shalva-skin](https://github.com/RobertoVallado/shalva-skin)).

## Stack

| Layer | Tech |
|---|---|
| Framework | React 18 + TypeScript + Vite |
| i18n | i18next + react-i18next (French, English) with a language switcher |
| Contact form | Formspree, with client-side validation and spam protection |
| Support | Ko-fi button |
| Hosting | GitHub Pages via `gh-pages` |

## Sections

Home, About, Instructor introduction, Educational program, Travel experience, Contact.

## Run locally

```bash
cd react-landing-simple
npm install
npm run dev        # http://localhost:5173
```

## Build and deploy

```bash
npm run build      # static files in dist/
npm run deploy     # builds, then pushes dist/ to the gh-pages branch
```

The custom domain is set in `public/CNAME`.

## Project structure

```
react-landing-simple/
  public/CNAME                 custom domain
  src/
    App.tsx                    page layout
    components/                one component per section, plus Header, Footer, LanguageSwitcher, ContactForm
    config/i18n.tsx            i18next setup
    config/locales/{fr,en}/    translation strings
    styles/                    one stylesheet per section
```

## Translations

All visible text lives in `src/config/locales/<lang>/translation.json`. To add a language, add a folder with a `translation.json` and register it in `src/config/i18n.tsx`.

## License

MIT
