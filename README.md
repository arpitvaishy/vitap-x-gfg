# VIT-AP × GFG

Website for the GeeksforGeeks student chapter at VIT-AP, Amaravati. I built it as my winter project (2026–27) for the club's technical team.

Live: https://vitap-x-gfg.vercel.app

## What's on it

- Chapter domains, starting tracks (DSA / dev / placement mode), and past events — Geekathon 1.0, Code Crunch, GeekAnimation
- A DSA slot machine. Spin it, get a topic, a difficulty, and a twist. No `sort()` allowed, that kind of thing
- Join section that writes your intro message for you. Copy, paste, send
- Team section and the chapter logo, plus a few alternate logos we tried
- Dark mode, because of course

## How it's built

One `index.html`. That's the whole site.

- **Preact 10.24.3 + htm 3.1.1** for the tracks section. No Babel, no build step
- **Three.js r149** for the WebGL hero — green wireframe shapes, particles, floating `</>` sprites that follow your mouse a bit
- **GSAP 3.12.5 + ScrollTrigger** for scroll animations, counters, the marquee
- **Lenis 1.1.14** for smooth scrolling
- Hand-written CSS. Neo-brutalism, thick borders, hard shadows, colours kept to GFG green (`#2F8D46`) and neutrals
- Fonts: Archivo, Archivo Black, Caveat, JetBrains Mono

Everything loads from CDN and the page still works if one of them fails. It also respects `prefers-reduced-motion`, and the 3D pauses when you scroll past it so phones don't cook.

## Run it locally

Open `index.html` in a browser. Or:

```bash
npx serve .
```

## Deploy

Hosted on Vercel. Push to `main` and it deploys on its own.

## Credits

Made by Arpit Vaishy, Technical Team Member, GFG × VIT-AP. Winter Project 2026–27.
