# Design System Strategy: The Digital Agrarian

## 1. Overview & Creative North Star: "The Digital Agrarian"
This design system moves away from the "industrial" feel of traditional e-commerce and toward a "High-End Editorial" experience. Our Creative North Star is **The Digital Agrarian**: a bridge between the raw, tactile world of soil and the sophisticated efficiency of modern technology.

To break the "template" look, we reject the rigid, boxed-in grid. Instead, we utilize **Intentional Asymmetry** and **Tonal Depth**. By layering surfaces rather than boxing them, we create a layout that feels organic and breathable. We treat the UI not as a screen of buttons, but as a curated catalog where high-contrast typography and generous whitespace signal authority and trust.

---

## 2. Colors: Tonal Earth & Atmospheric Depth
Our palette is rooted in the earth but refined through digital precision. We use high-contrast neutrals to ensure accessibility while punctuating the experience with "Deep Forest" and "Warm Soil" tones.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to section content. Boundaries must be defined solely through background color shifts. For example, a `surface-container-low` section should sit against a `surface` background to create a "soft edge."

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper. Use the surface-container tiers to create nested depth:
*   **Base:** `surface` (#f8f9fa) for the main page background.
*   **Secondary Sections:** `surface-container-low` (#f3f4f5) for subtle groupings.
*   **Elevated Elements:** `surface-container-lowest` (#ffffff) for primary content cards to create a "natural lift."

### The "Glass & Gradient" Rule
To avoid a flat, "out-of-the-box" appearance, floating navigation or top bars should utilize **Glassmorphism**. Use `surface` colors at 80% opacity with a `24px` backdrop blur. 
*   **Signature Textures:** For main CTAs or Hero sections, apply a subtle linear gradient from `primary` (#002d1c) to `primary_container` (#00452e) at a 135-degree angle. This adds "visual soul" and depth that flat hex codes cannot achieve.

---

## 3. Typography: The Editorial Voice
We use a dual-typeface system to balance character with utility.

*   **Display & Headlines (Manrope):** Chosen for its modern, geometric structure. Large scales (`display-lg` at 3.5rem) should be used with tight letter-spacing (-2%) to create an authoritative, editorial feel. This is the "voice" of the brand.
*   **Body & Labels (Public Sans):** A neutral, highly legible sans-serif designed for scanning. It ensures that technical agricultural data (NPK ratios, seed weights) is crystal clear even on small mobile screens.

**Hierarchy as Identity:** Use `headline-lg` for product categories to give them a "magazine header" feel, while keeping `label-md` in `on_surface_variant` (#414844) for metadata to maintain a clean visual path.

---

## 4. Elevation & Depth: Tonal Layering
Traditional shadows and borders create "visual noise." We achieve hierarchy through environmental light and tonal shifts.

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` background. This creates a sophisticated, "ghost-like" lift.
*   **Ambient Shadows:** If a floating action button (FAB) or modal requires a shadow, it must be ultra-diffused. Use a blur of `32px`, an offset of `y: 8`, and a 6% opacity of the `on_surface` color. This mimics natural light rather than a digital drop-shadow.
*   **The "Ghost Border" Fallback:** If a container absolutely requires a boundary (e.g., in high-glare outdoor environments), use `outline_variant` (#c1c8c2) at **15% opacity**. Never use 100% opaque lines.

---

## 5. Components: Tactile & Functional

### Cards & Product Listings
*   **Forbid Divider Lines:** Separate product info using vertical whitespace (e.g., 24px) or a shift from `surface-container-low` to `surface-container-highest`.
*   **Shape:** Use the `lg` roundedness (1rem) for product images to soften the aesthetic, but use `sm` (0.25rem) for technical badges to maintain a professional "spec-sheet" look.

### Buttons (The Interaction Anchors)
*   **Primary:** Solid `primary` (#002d1c) with `on_primary` text. Use `full` roundedness (9999px) for a modern, touch-friendly feel.
*   **Secondary:** `secondary_container` (#fdcdbc) background with `on_secondary_container` (#795548) text. This "Warm Soil" tone provides a soft alternative to the heavy green.

### Specialized Agricultural Components
*   **Growth Trackers:** Use the `tertiary_fixed_dim` (#ffba27) for "Golden Harvest" highlights in progress bars or yield predictions.
*   **Input Fields:** Use a "filled" style with `surface_container_high` backgrounds. Instead of a bottom border, use a 2px `primary` accent only on focus. This keeps the form looking clean and integrated into the "paper" layers.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical margins (e.g., more padding on the left than the right in hero sections) to create a custom, editorial feel.
*   **Do** use `headline-sm` for price points to make them feel prestigious rather than just "on sale."
*   **Do** prioritize "Large Touch Targets" (minimum 48x48px) for farmers who may be using the app in the field with gloved or weathered hands.

### Don’t:
*   **Don't** use pure black (#000000) for text. Use `on_surface` (#191c1d) to keep the contrast high but the "vibe" soft.
*   **Don't** use standard Material Design shadows. They look "default." Always use the Tonal Layering or Ambient Shadow methods described above.
*   **Don't** crowd the interface. If a screen feels full, increase the `surface` whitespace rather than adding dividers. Space is a luxury brand signal.