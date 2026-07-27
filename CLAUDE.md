# Imkerij Bij-Mere — Project Context

## Organisatie (KVK)

**Officiële naam:** DE AFDELING BIJ-MERE VAN DE VERENIGING IMKERS NEDERLAND  
**KVK-nummer:** 98500155  
**Type:** Vereniging (Rechtspersoon)  
**Adres:** Bodestraat 425, 1315 HK Almere  
**Activiteiten:** Het bezig houden met imkeren, lesgeven daarin en de verkoop van honing ter financiering van de activiteiten van de vereniging.

---

## Gekozen Stack

| Laag | Keuze |
|------|-------|
| Static site generator | Hugo (extended, v0.158+) |
| Theme | Hinode v3 (Bootstrap 5, horizontale navigatie) |
| Hosting | Netlify (gratis tier) |
| Versiebeheer | GitHub — github.com/mroeling/imkerij-bij-mere |
| Domein | Nog te registreren (.nl of .be, via TransIP / Antagonist / Versio) |
| CMS | Geen — content bewerken via GitHub web-editor (Markdown) |
| Build | npm run build → hugo mod vendor + hugo --gc --minify |

---

## Sitepagina's

| Pagina | Bestand | Inhoud |
|--------|---------|--------|
| Home | content/_index.md | Hero + drie kaarten (imkeren, cursussen, honing) |
| Over ons | content/over-ons.md | Verenigingsinfo, KVK, lidmaatschap |
| Bijen & Imkeren | content/bijen.md | Info over bijen, imkeren, advies |
| Cursussen | content/cursussen.md | Beginnerscursus + verdieping |
| Honing te koop | content/honing.md | Honingsoorten, bestelling |
| Contact & Vinden | content/contact.md | Adres, routebeschrijving, contactformulier |

---

## Thema: Hinode v3

- Bootstrap 5 — horizontale navigatie standaard
- Primaire kleur: `#f59e0b` (amber/honing)
- Donkere modus: aan
- Zoekfunctie: aan
- Sidebar: uit (globaal)
- Breadcrumb: uit
- Configuratie in `config/_default/`

---

## Beslissingen & Overwegingen

- **Geen CMS** — content bewerkt via GitHub web-editor in Markdown
- **Gratis GitHub-account** voldoet — publieke repo, eigen domein verbergt de github.io subdomain
- **Netlify boven GitHub Pages** — eenvoudigere domeinconfiguratie, automatisch HTTPS via Let's Encrypt
- **Hugo boven Jekyll** — mooier thema-ecosysteem, betere afbeeldingsverwerking (auto-resize, WebP)
- **Hinode als Hugo module** — geen submodule nodig; Netlify downloadt alles via go.mod/go.sum
- **Eigen domein** — via DNS bij registrar naar Netlify; ±€10/jaar via TransIP, Antagonist of Versio
- **Taal: Nederlands** — languageCode = "nl", alle content in het Nederlands

---

## Afbeeldingen

Gratis te gebruiken (CC0/Unsplash-licentie) afbeeldingen beschikbaar via:
- https://unsplash.com/s/photos/beekeeping
- https://unsplash.com/s/photos/apiary
- https://www.pexels.com/search/beekeeping/

Nog toe te voegen aan de site als afbeeldingen zijn gedownload.

---

## Setup-stappen

- [x] GitHub repo aangemaakt: github.com/mroeling/imkerij-bij-mere
- [x] Hugo site scaffolded met Hinode-thema
- [x] Content pagina's geschreven (NL)
- [x] Bestanden gepusht naar GitHub
- [x] Repo gekoppeld aan Netlify — live op https://imkerij-bij-mere.netlify.app
- [ ] Eigen domein registreren
- [ ] Domein instellen in Netlify + DNS-records bij registrar
- [x] Afbeeldingen toegevoegd (Unsplash thumbnails op bijen/cursussen/honing pagina's)
- [x] Brand: logo, favicon, kleuren (#FFC93C / #7FC2D2), DM Sans font toegevoegd
- [ ] Eigen domein registreren
- [ ] Domein instellen in Netlify + DNS-records bij registrar
- [ ] Contactformulier testen na volgende push (data-netlify="true", actie → /contact/bedankt/)

---

## Git Push (eenmalig, door gebruiker)

Vanuit de map `D:\projects\imkerij bij-mere\` uitvoeren:

```bash
git init
git add .
git commit -m "Add Hugo site with Hinode theme"
git remote add origin https://github.com/mroeling/imkerij-bij-mere.git
git branch -M main
git push -u origin main --force
```

> De bestaande README.md in de repo wordt overschreven. Dit is gewenst.

---

## Netlify koppelen (na git push)

1. Ga naar https://app.netlify.com
2. Klik "Add new site" → "Import an existing project"
3. Kies GitHub en selecteer `mroeling/imkerij-bij-mere`
4. Build command: `npm run build`
5. Publish directory: `public`
6. Klik "Deploy site"

---

## Registrar aanbevelingen (Nederland)

- [TransIP](https://www.transip.nl) — grote Nederlandse registrar, goed DNS-beheer
- [Antagonist](https://www.antagonist.nl) — betrouwbaar, goede support
- [Versio](https://www.versio.nl) — scherpe prijzen
