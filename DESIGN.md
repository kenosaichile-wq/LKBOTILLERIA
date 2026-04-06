```markdown
# Design System: The Monochrome Sommelier

## 1. Overview & Creative North Star
The "Monochrome Sommelier" is an editorial-first design system crafted for LK Comercial. It rejects the generic, cluttered aesthetics of standard e-commerce in favor of a **"Digital Curator"** approach. This system treats liquor not as a commodity, but as a fine object on display.

The Creative North Star is **Sophisticated Authority**. We achieve this through:
*   **Intentional Asymmetry:** Breaking the vertical grid to create movement and focus, mirroring the way light hits a glass.
*   **High-Contrast Scale:** Using extreme differences between massive, architectural headlines and delicate, precise labels.
*   **Tonal Depth:** Moving away from flat black to a world of deep charcoals and "muted gold" accents that feel expensive and lived-in.

---

## 2. Colors: Tonal Atmosphere
The palette is rooted in deep obsidian and slate, with `primary` (#e9c176) acting as a liquid gold accent—a nod to premium spirits.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to separate sections. Sectioning must be achieved through background shifts. Place a `surface-container-low` (#1c1b1b) block against a `surface` (#131313) background to define boundaries. Structure is found in tone, not in lines.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked, physical materials:
1.  **Base Layer:** `surface` (#131313) – The foundation.
2.  **Intermediate:** `surface-container` (#201f1f) – For secondary content blocks.
3.  **Accent Layer:** `surface-bright` (#393939) – For elevated interactive cards.
4.  **Glassmorphism:** Use `surface-variant` (#353534) at 60% opacity with a `20px` backdrop-blur for floating navigation or hovering contact bars.

### Signature Textures
Apply a subtle linear gradient to main CTA surfaces, transitioning from `primary` (#e9c176) to `primary-container` (#c5a059) at a 135-degree angle. This mimics the refraction of light through a bottle and adds a "human" polish that flat hex codes lack.

---

## 3. Typography: The Editorial Voice
We use typography as a structural element, not just for legibility.

*   **Display (Space Grotesk):** Our "Hero" voice. Use `display-lg` for brand statements. The tight kerning and geometric apertures of Space Grotesk convey a modern, sharp edge.
*   **Headline (Space Grotesk):** For section titles. These should be high-contrast (on-surface vs. on-surface-variant) to guide the eye.
*   **Body (Manrope):** A grotesque sans-serif with a warm touch. Use `body-lg` for storytelling. It balances the technicality of the headlines with human readability.
*   **Label (Space Grotesk):** Used for technical specs (e.g., "Vintage 2018", "14.5% ABV"). Small, uppercase, and slightly letter-spaced to feel like a label on a bottle.

---

## 4. Elevation & Depth
In this design system, elevation is an optical illusion created by light and transparency, not structural shadows.

*   **The Layering Principle:** Achieve depth by "nesting." A `surface-container-highest` card should sit atop a `surface-container-low` section. This provides a soft, natural lift.
*   **Ambient Shadows:** For floating elements like the WhatsApp floating action button, use an extra-diffused shadow: `box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4)`. Avoid dark grey; ensure the shadow feels like an absence of light in a dark room.
*   **The "Ghost Border" Fallback:** If a container needs more definition, use a "Ghost Border": `1px solid rgba(154, 143, 128, 0.1)` (the `outline-variant` at 10% opacity). It should be barely visible, felt rather than seen.

---

## 5. Components

### Buttons: The Tactile Interaction
*   **Primary:** A "Gold Pour" gradient (`primary` to `primary-container`). Text is `on-primary` (#412d00). Corners use `md` (0.375rem).
*   **Secondary:** No fill. A `Ghost Border` with `primary` text.
*   **States:** On hover, the primary button should "glow"—a subtle increase in shadow spread and a shift to `primary_fixed` (#ffdea5).

### Cards: The Product Showcase
*   **Constraint:** Zero dividers.
*   **Style:** Use `surface-container-low` as the card base. Product imagery should be high-contrast photography with "hard" shadows.
*   **Interaction:** On hover, the background shifts to `surface-container-high` (#2a2a2a).

### WhatsApp Contact Strip
*   **Style:** A fixed bottom component using the Glassmorphism rule (`surface-variant` + blur).
*   **Typography:** Use `label-md` for the "Available Now" status and `title-sm` for the "Contact an Expert" call to action.

### Store Location Chips
*   **Style:** Use `secondary-container` (#454747) with `on-secondary-container` (#b5b5b5) text. Rounding: `full` (9999px) for a modern, pill-shaped look.

---

## 6. Do's and Don'ts

### Do:
*   **Use White Space as a Luxury:** Large margins (64px+) between sections convey high-end positioning.
*   **Embrace Monotone:** Let the `primary` gold be the only "color" on the page; let the photography of the bottles provide the rest of the visual interest.
*   **Asymmetric Imagery:** Place product shots slightly off-center to create an editorial, magazine-like feel.

### Don't:
*   **No Grid-Heavy Layouts:** Avoid 4-column "standard e-commerce" rows. Use alternating 2-column or 3-column layouts with varied offsets.
*   **No Generic Icons:** If icons are needed, use thin-stroke (1px) custom icons that match the `outline` color.
*   **No Pure White:** Never use #FFFFFF. Use `on-surface` (#e5e2e1) for a softer, more premium "eggshell" white against the dark theme.
*   **No Borders:** Avoid `outline` at 100% opacity. It breaks the "Sommelier" immersion.

---
**Director’s Final Note:** Treat every screen as a single page in a luxury catalog. If it looks like a standard web template, you’ve used too many lines and not enough light. Focus on the "glow" of the gold against the "depth" of the charcoal.```