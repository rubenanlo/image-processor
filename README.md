# Image Processor

A Node.js-based image optimization tool that processes images, uploads them to Cloudinary, and provides a React component for seamless image display with automatic fallback functionality.

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Cloudinary Configuration
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### How to get Cloudinary credentials:

1. Sign up for a free account at [Cloudinary](https://cloudinary.com/)
2. Go to your Dashboard
3. Copy the **Cloud Name**, **API Key**, and **API Secret** from your dashboard
4. Add them to your `.env` file

## Installation

Install dependencies using pnpm:

```bash
pnpm install
```

## Configuration

### Image Sizes

You can configure different image size presets in `optimization/config.js`. The available size options are:

```javascript
const choicesDimensions = {
  watermarkCard: (quality = 80) => ({ width: 100, quality: quality }),
  icon: (quality = 80) => ({ width: 50, quality: quality }),
  card: (quality = 80) => ({ width: 300, quality: quality }),
  custom: ({ width, quality = 80 }) => ({ width, quality }),
  original: (quality = 80) => ({ quality: quality }), // Keeps original dimensions
};
```

**To modify image sizes:**

1. Open `optimization/config.js`
2. Edit the width values in the `choicesDimensions` object
3. Add new size presets by adding new properties to the object
4. Save the file

### Other Configuration Options

In `optimization/config.js` you can also modify:

- `dirPath`: Directory where source images are stored (default: `public/assets`)
- `notFormattedFormats`: File formats that skip processing (default: `["svg", "ico"]`)

## How to Run

### Step 1: Add Images

Place your images in the `public/assets/` directory.

### Step 2: Run the Image Processor

```bash
pnpm run import-image
```

This command will:

1. Ask you to confirm you've checked the excluded images file
2. Scan the `public/assets/` directory for images
3. For each image, prompt you to select:
   - Size preset (watermarkCard, icon, card, custom, original)
   - Custom width (if you chose "custom")
   - Quality (1-100, default: 80)
4. Process and optimize the images
5. Upload optimized images to Cloudinary
6. Generate an `images.json` file with image metadata
7. Update `excludedImages.json` to track processed files

### What happens during processing:

- Images are optimized using Sharp
- Different formats (webp, avif, jpeg) are tested to find the smallest file size
- Optimized images are uploaded to Cloudinary
- Image metadata is saved for the React component to use
- Already processed images are skipped (based on file hash)

## Using the OImage Component

The `OImage` component provides automatic fallback from Cloudinary to local images.

### Import the Component

```tsx
import OImage from "./optimization/components/OImage";
```

### Component Props

| Prop        | Type     | Required | Description                               |
| ----------- | -------- | -------- | ----------------------------------------- |
| `className` | `string` | Yes      | CSS classes to apply to the image         |
| `original`  | `string` | Yes      | The original filename (without extension) |

### Usage Example

```tsx
// If you have an image file named "hero.jpg" in public/assets/
<OImage className="w-full h-auto rounded-lg" original="hero" />
```

### How the Component Works

1. **Primary**: Tries to load the image from Cloudinary using the optimized version
2. **Fallback**: If Cloudinary fails, automatically falls back to the local image in `public/assets/`
3. **Automatic switching**: Uses `CldImage` from next-cloudinary for Cloudinary images, and Next.js `Image` component for local fallbacks

### Component Features

- **Automatic fallback**: Seamlessly switches between Cloudinary and local images
- **Optimized loading**: Uses Cloudinary's optimization features when available
- **Type safety**: Full TypeScript support
- **Error handling**: Graceful fallback on image load errors

## File Structure

```
image-processor/
├── lib/
│   └── cloudinary.js              # Cloudinary configuration
├── optimization/
│   ├── components/
│   │   └── OImage.tsx             # React component for images
│   ├── helpers/                   # Processing utilities
│   ├── config.js                  # Size presets and configuration
│   ├── images.json                # Generated image metadata
│   ├── excludedImages.json        # Tracks processed images
│   ├── optimizeImages.js          # Main processing logic
│   └── prepare.js                 # Entry point script
├── public/
│   └── assets/                    # Source images directory
└── package.json
```

## Supported Image Formats

- **Processed formats**: jpg, jpeg, png, webp, avif, tiff, gif
- **Pass-through formats**: svg, ico (copied without processing)

## Tips

1. **Batch processing**: The tool processes multiple images efficiently
2. **Skip processed images**: Already processed images (tracked by hash) are automatically skipped
3. **Quality optimization**: The tool tests different formats and picks the smallest file size
4. **Fallback safety**: The OImage component ensures images always display, even if Cloudinary is unavailable
5. **Custom sizes**: Use the "custom" option when the preset sizes don't meet your needs

## Troubleshooting

- **Missing environment variables**: Make sure your `.env` file contains all required Cloudinary credentials
- **Image not found**: Ensure the image filename in the `original` prop matches the actual filename (without extension)
- **Processing errors**: Check that your images are in the `public/assets/` directory and are valid image files
- **Cloudinary upload fails**: Verify your API credentials and internet connection
