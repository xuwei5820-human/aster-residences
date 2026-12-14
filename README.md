# Aster Residences

A demo website for a fictional luxury residential tower. It is a static site: one `index.html` plus images and one video in `img/`, with no build step.

- Hero: a muted drone film that loops (it rises up the tower, then plays in reverse).
- Photo story: a pinned scroll section that zooms from the full tower to its crown, then fades into the penthouse.
- Explore Residences: cards with interior photos and a small floor-plan inset.
- Floor plans: an interactive Level 04 plan (and levels 02–08). Units highlight on hover or click and show their details.
- Amenities, a night view band and an enquiry form. The form does not send anything; this is a demo.

All names, figures and prices are sample content. The images and the video are AI-generated.

## Run locally

Serve the folder with any static server, for example:

```
npx serve .
```

## Deploy

Vercel deploys it as a static site with no framework preset and no build command.
