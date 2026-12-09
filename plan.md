# InsightX portfolio website plan

## Product
Build a responsive, one-page portfolio and team resume for InsightX. The page introduces the team, presents capabilities as a collective resume, showcases selected work as clearly framed practice areas rather than invented client case studies, and offers a direct contact path. Since no member names, biographies, client work, outcomes, or contact address were supplied, avoid fabricated credentials and use team-level copy and role-based capabilities.

## Design

- **Design movement:** Contemporary Swiss/editorial typography, translated from the supplied minimalist reference.
- **Core principles:** Let the wordmark own the first screen; keep copy concise; use strong type scale and generous negative space; make navigation and contact actions obvious.
- **Color philosophy:** Warm off-white and near-black carry the visual weight, with a small high-visibility acid-lime accent to make the InsightX identity ownable without diluting the reference.
- **Layout paradigm:** A long, open editorial page with a near-full-screen wordmark hero, slim utility header, anchored sections, horizontal rules, and left-aligned content rather than centered cards.
- **Signature elements:** Oversized InsightX logotype; small coordinate-like section labels; thin rules and lime index markers.
- **Interaction philosophy:** Clear anchor links, quiet hover underlines, and one prominent contact action. Motion remains optional and restrained, with reduced-motion support.
- **Animation:** Short fade/translate for section entry where supported; no parallax or looping effects; disable nonessential movement for `prefers-reduced-motion`.
- **Typography system:** Use a compact grotesk/system sans stack with bold display weight and tight tracking for the wordmark; body copy stays readable with a calm line-height. Avoid dependency on remote fonts.
- **Brand essence:** InsightX helps teams turn complex questions into clear next steps. Personality: curious, precise, direct.
- **Brand voice:** Short, concrete, thoughtful. Example lines: “Make the question clearer.” “From signal to next step.”
- **Wordmark & logo:** A text-built custom lockup, “InsightX”, with the X picked out in the signature lime and a compact IX index glyph as a secondary mark.
- **Signature brand color:** Acid lime `#D7F45B`, used only for the X, small markers, and focus/hover details.

## Implementation and structure
Use a lightweight Vite + React + TypeScript frontend, without server or database features. Keep page sections as composable React components and styles in a small set of CSS files. Include a route manifest for `/`. Sections: Header, Hero, Team/Resume, Capabilities, Selected Work, Contact, Footer. Add accessible semantic HTML, responsive styling, keyboard focus states, and metadata. Provide a contact CTA using an email placeholder link that is easy to replace, and do not display personal social handles that were not supplied.

## Project structure
- `src/main.tsx`: React entry point.
- `src/App.tsx`: page composition and site metadata.
- `src/styles.css`: responsive visual system and component styling.
- `index.html`: document shell and metadata.
- `public/manus-routes.json`: declared route list for Preview.
- `TODO.md`: deliverable outcomes and acceptance criteria.
