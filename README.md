# Genjutsu Studio

Live-action VFX illusion studio built on the [Higgsfield Studio](https://open.higgsfield.ai) template.

## Features

- **30 Video Models & 8 Image Models**: Full Higgsfield catalog (`Seedance`, `Kling 3.0`, `Kling Motion Control`, `Wan 3.0`, `Soul 2`, `Flux`, `MiniMax`, `LTX`, `Ideogram`, `Recraft`, and more).
- **Live-Action VFX Presets**: *Crimson Tsukuyomi*, *Shattered Mirror*, *Crow Dissolve*, and *Ocular Awakening*.
- **Secure API Key Flow**: Users click **Connect API key** in the sidebar and paste their key from [open.higgsfield.ai/api-keys](https://open.higgsfield.ai/api-keys). Keys are stored in an HTTP-only cookie and never exposed to client bundles.

## Getting Started

1. Install dependencies:
   ```bash
   pnpm install
   ```
2. Set `HF_API_BASE_URL=https://api.higgsfield.ai` in `.env.local`.
3. Run the dev server:
   ```bash
   pnpm dev
   ```
   *(On Windows behind a local/corporate root CA, run with `NODE_OPTIONS="--use-system-ca"`.)*
4. Open [http://localhost:3000](http://localhost:3000), click **Connect API key**, and paste your Higgsfield API key.
