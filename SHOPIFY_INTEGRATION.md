# Shopify Integration Guide

This guide will help you integrate the draggable hero section into your Shopify theme.

## Files Overview

- `preview.html` - Standalone preview file (not used in Shopify)
- `sections/draggable-hero-section.liquid` - Shopify section file (needs to be updated with our code)
- `_assets/` - Multimedia assets that need to be uploaded to Shopify

## Step-by-Step Integration

### 1. Upload Assets to Shopify

1. Go to your Shopify admin: **Online Store > Themes**
2. Click **"..." (Actions)** > **Edit code**
3. Navigate to **Assets** folder
4. Create folders matching your structure:
   - `box-1/` (Shopify doesn't allow spaces in asset URLs easily, so use hyphens)
   - `box-2/`
   - `box-3/`
   - `box-4/`
   - `box-5/`
5. Upload your files:
   - **Box 1:** Upload `1a.png` through `1e.png` to `box-1/`
   - **Box 2:** Upload `2a.png` and `2b.png` to `box-2/`
   - **Box 3:** Upload `3.mp4` to `box-3/`
   - **Box 4:** Upload `4a.png` through `4e.png` to `box-4/`
   - **Box 5:** Upload `5.gif` to `box-5/`

**Note:** Shopify's file uploader will handle the folder structure. You may need to use a naming convention like `box-1-1a.png`, `box-1-1b.png`, etc., or use the Shopify Files section and reference them directly.

### 2. Update the Section File

The section file needs to be converted from `preview.html` to a proper Shopify section. The current `sections/draggable-hero-section.liquid` is a template - you'll need to update it with the actual working code.

**Key changes needed:**
- Replace `_assets/` paths with Shopify asset URLs using `{{ 'filename' | asset_url }}`
- Convert inline JavaScript to a Shopify-compatible format
- Update asset references to match Shopify's naming conventions

### 3. Asset Path Updates

In the JavaScript code, update asset paths from:
```javascript
'_assets/box 1/' + images[randomIndex]
```

To Shopify asset URLs (example):
```javascript
'{{ "box-1-1a.png" | asset_url }}'
```

**Better approach:** Use Liquid variables to define asset arrays in the section schema, then reference them in JavaScript.

### 4. Create the Shopify Section File

You have two options:

#### Option A: Use Shopify Theme Editor (Recommended for initial setup)

1. Go to **Online Store > Themes > Actions > Edit code**
2. Navigate to **Sections**
3. Create a new file: `draggable-hero-section.liquid`
4. Copy the structure from `preview.html` but adapt it:
   - Convert HTML structure to Liquid
   - Add section schema for theme editor settings
   - Update asset paths to use Shopify asset URLs

#### Option B: Use Shopify CLI (If you have it set up)

```bash
shopify theme push
```

### 5. Asset Path Structure for Shopify

Since Shopify handles assets differently, you may want to:

**Option 1:** Use Shopify Files (Accessible via Files API)
- Upload to Settings > Files
- Reference with file URLs

**Option 2:** Use theme assets (Recommended)
- Upload to Assets folder
- Use naming like: `box1-1a.png`, `box1-1b.png`, etc.
- Reference with: `{{ 'box1-1a.png' | asset_url }}`

**Option 3:** Use a CDN or external storage
- Host assets externally
- Reference with full URLs

### 6. JavaScript Considerations

Shopify themes load JavaScript differently. You may need to:

1. **Inline JavaScript:** Keep it in the section file (current approach)
2. **External JS file:** Move to `assets/` folder and use `{{ 'script.js' | asset_url | script_tag }}`
3. **Theme JavaScript:** Add to theme's main JavaScript bundle

### 7. Testing

1. Add the section to a page via Theme Customizer
2. Test drag and drop functionality
3. Verify all assets load correctly
4. Test on mobile devices
5. Check browser console for any errors

## Recommended Next Steps

1. **Create a proper Shopify section file** that combines:
   - The HTML structure from `preview.html`
   - Shopify Liquid syntax for asset URLs
   - Section schema for theme editor customization
   - JavaScript that works in Shopify's environment

2. **Simplify asset management** by:
   - Using consistent naming (no spaces)
   - Creating asset arrays in Liquid
   - Making paths configurable in section settings

3. **Add section settings** for:
   - Container background color
   - Container height
   - Enable/disable specific box behaviors
   - Asset selection via theme editor

Would you like me to create a fully-converted Shopify section file that's ready to use?


