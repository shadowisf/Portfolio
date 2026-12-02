# PORTFOLIO

personal portfolio and project showcase — built with react, typescript, and gsap.

**live:** [les-ranalan.web.app](https://les-ranalan.web.app)

<img width="1680" alt="home page screenshot" src="docs/screenshot-home.png">

## stack

- vite
- react + typescript
- scss
- gsap (`@gsap/react`) — scroll-triggered reveals, page transitions, timeline/skillset animations
- firebase hosting

## features

- animated page transitions and scroll-driven reveals
- light/dark theme toggle, persisted across visits
- project showcase with image and video previews
- about page with a career timeline and filterable skillset
- fully responsive, mobile-first layout

## getting started

```
npm install
npm run dev
```

## scripts

| command                | description                                         |
| ---------------------- | ---------------------------------------------------- |
| `npm run dev`           | start the dev server                                |
| `npm run build`         | type-check and build for production                 |
| `npm run lint`          | run eslint                                          |
| `npm run preview`       | preview the production build locally                |
| `npm run publish-live`  | build and deploy to firebase hosting                |
| `npm run publish-test`  | build and deploy to a firebase preview channel       |

## deployment

hosted on firebase hosting (`les-ranalan`). deploys are manual via the scripts above — there's no CI pipeline wired up.
