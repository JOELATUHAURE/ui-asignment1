# Design System Specification: The Academic Curator

## 1. Overview & Creative North Star
This design system is built upon the "Creative North Star" of **The Digital Curator**. Unlike standard educational portals that feel like cluttered repositories of data, this system treats information as a high-end editorial experience. It moves away from the "grid-of-boxes" mentality, instead utilizing intentional asymmetry, layered translucency, and sophisticated tonal depth to guide the student journey.

By balancing the institutional authority of "Trustworthy Blue" with the progressive energy of "Vibrant Tertiary," we create an environment that feels both academically rigorous and technologically vanguard. We avoid "template" aesthetics by prioritizing breathing room (Proximity) and using subtle motion cues to lead the eye through a narrative-driven layout.

---

## 2. Colors & Tonal Architecture
The palette is rooted in Material Design 3 logic but executed with an editorial eye. We move beyond flat hex codes to embrace a "Living Surface" strategy.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to define sections. Content boundaries must be established exclusively through background color shifts.
*   *Example:* A `surface-container-low` section sitting against a `surface` background creates a clear, sophisticated transition without the visual "noise" of a stroke.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked, fine-paper sheets. Depth is achieved by nesting container tokens:
*   **Base:** `surface` (#f8f9fa)
*   **Secondary Content Areas:** `surface-container-low` (#f3f4f5)
*   **Interactive Cards:** `surface-container-lowest` (#ffffff) for maximum "pop" against darker backgrounds.
*   **Overlays/Navigation:** `surface-container-high` (#e7e8e9)

### The "Glass & Gradient" Rule
To ensure the institute feels "future-proof," use **Glassmorphism** for floating elements (e.g., sticky headers or hovering navigation). Use a semi-transparent `surface` color with a `backdrop-filter: blur(20px)`. 

### Signature Textures
Avoid flat primary blocks. For Hero CTAs and major banners, use a subtle linear gradient:
*   **From:** `primary` (#003f87) 
*   **To:** `primary-container` (#0056b3) at a 135-degree angle. This adds a "soul" to the color that feels premium and custom.

---

## 3. Typography: The Editorial Voice
We utilize a pairing of **Manrope** (Display/Headlines) and **Inter** (Body/Labels) to bridge the gap between "Academic Authority" and "Modern Tech."

*   **Display (Manrope):** High-impact, generous tracking (-2%). Use `display-lg` (3.5rem) for hero statements to create an immediate sense of prestige.
*   **Headlines (Manrope):** Bold weights with `on-surface` (#191c1d) color. These act as the anchors for the eye in asymmetrical layouts.
*   **Body (Inter):** Optimized for readability. Use `body-lg` (1rem) for general descriptions. 
*   **Labels & Captions:** Use `label-md` (0.75rem) in `on-surface-variant` (#424752) for metadata, ensuring a clear distinction between content and UI utility.

---

## 4. Elevation & Depth: The Layering Principle
Forget traditional "Drop Shadows." We communicate importance through light and material properties.

*   **Tonal Layering:** Instead of a shadow, place a `surface-container-lowest` card on a `surface-container-low` background. The subtle shift in hex code creates a "soft lift" that feels more modern than a grey shadow.
*   **Ambient Shadows:** When a true float is required (e.g., a modal), use a shadow with a 24px-32px blur at 4% opacity, tinted with `primary` (#003f87). This mimics natural light reflecting off the blue brand elements.
*   **The "Ghost Border" Fallback:** If a border is required for accessibility, use the `outline-variant` token at **15% opacity**. Never use a 100% opaque border.
*   **Figure-Ground Depth:** Use `inverse-surface` (#2e3132) for high-contrast "Callout" sections to snap the user's attention back to critical actions, like "Apply Now."

---

## 5. Components

### Buttons (The "Tactile CTA")
*   **Primary:** Gradient of `primary` to `primary-container`. `lg` (1rem) rounded corners. Text in `on-primary`.
*   **Secondary:** `surface-container-highest` background with `on-surface` text. No border.
*   **Tertiary (Accent):** `tertiary` (#653500) background for "Urgent" actions. This warm orange provides high contrast against the blue, satisfying the Figure-Ground principle.

### Cards & Lists
*   **Rule:** Forbid divider lines. 
*   **Execution:** Separate list items using the **Spacing Scale `3` (1rem)** or by alternating background tints.
*   **Card Style:** `md` (0.75rem) or `lg` (1rem) corner radius. Use `surface-container-lowest` for the card body to make it feel elevated.

### Inputs & Fields
*   **Style:** Soft-filled. Use `surface-container-high` as the field background.
*   **Active State:** Instead of a heavy border, use a 2px `primary` bottom-bar or a subtle "glow" using a `primary` tinted shadow.

### Additional Specialty Components
*   **Course Progress Orbit:** A custom circular loader using `tertiary` to show student progress through vocational modules.
*   **Departmental Glass Tags:** Small, semi-transparent labels for categorizing courses (e.g., "Computer Science," "Vocational"), using `primary-fixed-dim` at 20% opacity.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use the Spacing Scale `16` (5.5rem) or `20` (7rem) between major sections to allow the design to "breathe."
*   **Do** align text-heavy sections with a 12-column grid but break the grid with images or "pull-quotes" to create editorial interest.
*   **Do** use `tertiary` (#653500) sparingly as a "vibrant spark" for the most critical user conversion points.

### Don’t:
*   **Don’t** use pure black (#000000) for text. Use `on-surface` (#191c1d) to keep the tone friendly and accessible.
*   **Don’t** use "Default" 8px shadows. They feel dated and "out-of-the-box."
*   **Don’t** use more than one "Display" sized font on a single screen. It dilutes the hierarchy.
*   **Don’t** use square corners. Every interactive element must utilize the **Roundedness Scale** (minimum `md`: 0.75rem) to maintain the "Friendly & Empowering" tone.