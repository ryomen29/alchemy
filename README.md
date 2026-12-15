# Alchemy Dev — Vue.js landing page

A Vue 3 + Vite implementation based on the selected Figma frame `Alchemy Dev — Desktop landing page`.

## Run locally
1. Install Node.js 18 or newer.
2. Extract this ZIP.
3. Open the extracted folder in VS Code.
4. In the terminal run:
   ```bash
   npm install
   npm run dev
   ```
5. Open the local URL printed by Vite.

## Deploy to Vercel
1. Push this project to a Git repository.
2. Import the repository in Vercel.
3. Vercel will detect Vite automatically and use `vercel.json` for the production build.
4. The build command is `npm run build`, and the static output directory is `dist`.

## Included
- Vue 3 single-page implementation and responsive CSS
- Sticky navigation with smooth section scrolling and mobile menu
- Hero motion sequence, 3D-style emblem animation, glow/orbit effects
- Scroll reveal transitions, hover/press feedback, service detail modal
- FAQ accordion and contact form interaction
- Reduced-motion accessibility support

## Important asset note
The Figma design context exposed temporary asset URLs, but this environment did not permit downloading those temporary binary URLs. To avoid shipping broken or expiring links, this project uses locally authored CSS artwork in places where the original logo, photographic images, and vector illustrations appear in the Figma source. Replace the corresponding CSS artwork with exported local Figma assets to reach exact image-for-image parity. No temporary Figma URLs are embedded in the project.

## Motion note
The source Figma file contains 105 prototype interactions and a 6.3-second looping motion timeline. This project recreates the main hero timing, emblem entrance/spin, hover feedback, scroll reveals, section navigation, FAQ expansion, and service detail interactions in CSS/Vue. Figma prototype behaviors requiring external URLs or overlay-specific source content should be wired to their final destinations/content before production.
