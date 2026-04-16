---
name: brand-assets
description: Generate brand banners, OG images, Partnerize profiles, and download official logos for any brand. Uses Puppeteer + Google Fonts for pixel-perfect rendering.
user_invocable: true
---

# Brand Asset Generator

Generate professional brand assets (banners, OG images, profile icons, partner logos) using Puppeteer with Google Fonts.

## Capabilities

### 1. Download Official Logos
Use Google's favicon service to get real logos from any domain:
```bash
curl -sL -o logo.png "https://www.google.com/s2/favicons?domain=DOMAIN&sz=128"
```

### 2. Generate Banners/OG Images
Use Puppeteer to render HTML with Google Fonts at any resolution:
- OG images: 1200x630 (standard Open Graph)
- Partnerize banners: 800x400
- Profile icons: 200x200 or 512x512
- Twitter cards: 1200x600
- Use `deviceScaleFactor: 2` for retina quality

### 3. Safe Image Handling
IMPORTANT: Never read images >1000px into the conversation. Always resize to safe preview dimensions first:
```python
from PIL import Image
img = Image.open('large-image.png').convert('RGB')
img.thumbnail((700, 400), Image.LANCZOS)
img.save('/tmp/safe-preview.jpg', 'JPEG', quality=75)
```

### 4. Embed Logos in Generated Images
Convert logos to base64 and embed directly in the HTML template:
```bash
LOGO_B64=$(python3 -c "import base64; print(base64.b64encode(open('logo.png','rb').read()).decode())")
```
Then use in img src: `data:image/png;base64,${LOGO_B64}`

## Workflow
1. Ask what assets are needed (banner, OG, profile icon, etc.)
2. Download any official logos needed via Google favicon service
3. Generate the asset with Puppeteer + Google Fonts
4. Resize to safe preview dimensions and show the user
5. Wire into the project (meta tags for OG, favicon link, etc.)
