# Gemini Image Generation Skill (Nano Banana 2)

## Purpose
Generate brand graphics using Google Gemini image generation (Imagen 4, marketed as "Nano Banana 2").

## Required Environment Variable
```
GOOGLE_GEMINI_API_KEY=your_key_here
```
Get a free API key at: https://aistudio.google.com/apikey (no credit card required)

## Model
`imagen-4.0-generate-001`

Other available models:
- `imagen-4.0-ultra-generate-001` — highest quality, slower
- `imagen-4.0-fast-generate-001` — fastest, lower quality

## Code Pattern
The `@google/generative-ai` SDK does **not** support `generateImages()`. Use the REST API directly via `fetch`:

```typescript
import fs from "fs";

const API_KEY = process.env.GOOGLE_GEMINI_API_KEY;
const MODEL = "imagen-4.0-generate-001";
const URL = `https://generativelanguage.googleapis.com/v1beta/models/${MODEL}:predict?key=${API_KEY}`;

const resp = await fetch(URL, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    instances: [{ prompt: "your prompt" }],
    parameters: {
      sampleCount: 1,
      aspectRatio: "1:1",
    },
  }),
});

if (!resp.ok) {
  throw new Error(`HTTP ${resp.status}: ${await resp.text()}`);
}

const data = await resp.json();
const b64 = data.predictions[0].bytesBase64Encoded;
const buffer = Buffer.from(b64, "base64");
fs.writeFileSync("public/assets/output.png", buffer);
```

## Aspect Ratios
- `1:1` — logo and favicon
- `16:9` — hero image
- `1.91:1` — OG image (social sharing)

## Prompt Tips
- Include hex colors from `docs/design-tokens.md`
- Specify style explicitly: minimalist, professional, tech, clean
- Specify mood: innovative, trustworthy, modern
- For logos: mention "vector style", "works on white and dark backgrounds"
- For hero images: mention "no text, no people, abstract"

## Free Tier
Google AI Studio provides a generous free quota for Imagen 4. No credit card required. Suitable for brand asset generation.

## Fallback
If API quota is exceeded or unavailable, Claude can generate SVG assets directly as code. SVGs work well for logos, icons, and simple graphics.
