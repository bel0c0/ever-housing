---
name: generate-assets
description: Generate brand graphics using Nano Banana 2 (Google Gemini Imagen 3). Saves output to public/assets/.
argument-hint: [logo | hero | og-image | favicon | all]
---

When this command is run:

1. Read docs/design-tokens.md for brand colors, typography, and style direction. If design-tokens.md does not exist, ask brand-guardian to create it first.

2. If argument is "all", generate: logo, hero, og-image, favicon in that order. If a specific type is given, generate only that type.

3. For each asset type, call the Google Gemini image generation API (Imagen 3) using the gemini-image-gen skill with these prompts:

LOGO: "Minimal professional tech company logo for Klyonlabs. Clean vector style, single color or duotone, works on white and dark backgrounds. Include the text 'Klyonlabs' in a modern sans-serif font. Style: minimalist, innovative, trustworthy. Colors: [from design-tokens.md]"

HERO: "Wide format hero image for a professional tech company website. Abstract technology and innovation visual, no text, no people. Style: clean, modern, minimal. Mood: innovative, trustworthy. Colors: [from design-tokens.md]. Format: 1600x900"

OG-IMAGE: "Social sharing image for klyonlabs.com. Professional tech company. Include company name 'Klyonlabs' prominently. Clean layout, modern typography. Style: professional, minimal. Colors: [from design-tokens.md]. Format: 1200x630"

FAVICON: "Simple icon mark for Klyonlabs tech company. No text, just a symbol or mark. Must be recognizable at 32x32 pixels. Geometric or abstract. Style: minimal, bold, distinctive. Colors: [primary color from design-tokens.md]. Format: 512x512 square"

4. Save generated images to:
   public/assets/logo/logo.png
   public/assets/hero/hero.png
   public/assets/og/og-image.png
   public/assets/favicon/favicon.png

5. Run brand-guardian review on each generated asset.

6. Output summary of all assets generated with file paths.

7. Remind user: "Add these to your Next.js app: Favicon → public/favicon.ico (resized to 32x32), OG image → reference in src/app/layout.tsx metadata, Logo → use in src/components/navbar/index.tsx, Hero → use in src/app/page.tsx hero section"

Required env var: GOOGLE_GEMINI_API_KEY — get free key at: https://aistudio.google.com/apikey
