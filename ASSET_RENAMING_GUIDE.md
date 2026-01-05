# Asset Renaming Guide for Shopify

Shopify's asset system works best with simple filenames (no spaces, consistent naming). Here's how to rename your assets:

## Current Structure → Shopify Structure

### Box 1 Assets
Rename files from `_assets/box 1/` to:
- `1a.png` → `box1-1a.png`
- `1b.png` → `box1-1b.png`
- `1c.png` → `box1-1c.png`
- `1d.png` → `box1-1d.png`
- `1e.png` → `box1-1e.png`

### Box 2 Assets
Rename files from `_assets/box 2/` to:
- `2a.png` → `box2-2a.png`
- `2b.png` → `box2-2b.png`

### Box 3 Assets
Rename files from `_assets/box 3/` to:
- `3.mp4` → `box3-3.mp4`

### Box 4 Assets
Rename files from `_assets/box 4/` to:
- `4a.png` → `box4-4a.png`
- `4b.png` → `box4-4b.png`
- `4c.png` → `box4-4c.png`
- `4d.png` → `box4-4d.png`
- `4e.png` → `box4-4e.png`

### Box 5 Assets
Rename files from `_assets/box 5/` to:
- `5.gif` → `box5-5.gif`

## Upload Instructions

1. Go to **Online Store > Themes**
2. Click **"..." (Actions)** > **Edit code**
3. Navigate to **Assets** folder
4. Upload all renamed files directly to the Assets folder (no subfolders needed)
5. The section file will reference them using `{{ "filename" | asset_url }}`

## Quick Rename Script (Mac/Linux)

If you want to rename files programmatically, you can use this approach:

```bash
# Navigate to your assets folder
cd "_assets"

# Box 1
cd "box 1"
for file in *.png; do mv "$file" "box1-$file"; done
cd ..

# Box 2
cd "box 2"
for file in *.png; do mv "$file" "box2-$file"; done
cd ..

# Box 3
cd "box 3"
mv "3.mp4" "box3-3.mp4"
cd ..

# Box 4
cd "box 4"
for file in *.png; do mv "$file" "box4-$file"; done
cd ..

# Box 5
cd "box 5"
mv "5.gif" "box5-5.gif"
cd ..
```

Then copy all renamed files to a single folder and upload them all at once to Shopify's Assets folder.


