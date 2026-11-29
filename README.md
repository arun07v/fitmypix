# FitMyPix - Resize Perfectly. Every Time

**Resize Perfectly. Every Time.** FitMyPix is a self-contained, browser-based bulk image resizing, format conversion, and `.zip` packaging web app built in a single `index.html` file. All image decoding, proportional canvas fitting, compression, and archive generation run locally in the user's browser with zero server uploads.

## Key Features

* **Proportional Canvas Fitting (No Cropping or Stretching):** Scales each image by `min(targetW / origW, targetH / origH)` and centers it on the target canvas (`1` to `20,000 px`).

* **Auto-Fill Canvas Dimensions:** Automatically detects the maximum width and height across loaded images in the queue with one click, alongside quick presets (`1500×1500`, `1080×1080`, `1080×1920`, `1920×1080`, `1000×1000`) and width/height swap.

* **Background & Transparency Control:** Supports custom hex colors, quick swatches (`#FFFFFF`, `#000000`, `#F8FAFC`), and `transparent` (`Alpha`) backgrounds for PNG and WebP exports (with automatic `#FFFFFF` compositing when exporting JPEG).

* **Format & Quality Control:** Export to **JPEG (`.jpg`)**, **PNG (`.png`)**, **WebP (`.webp`)**, or **Keep Original Format**, with a `1%–100%` quality slider and optional filename prefix/suffix.

* **Before / After Comparison Modal:** Inspect original vs. fitted output dimensions, file sizes, and visual framing per image, plus individual file downloads.

* **Reliable Bulk ZIP Export:** Packages processed files into a downloadable `.zip` archive with automatic duplicate filename numbering, using **JSZip** with a built-in **`PureZipBuilder`** fallback and an individual-file download fallback if needed.

* **Large-Batch Responsiveness & Theme Support:** Warns at `40+` images, switches cards beyond `48` items to a compact mode to keep rendering smooth, includes 4 built-in sample images, supports light/dark themes, and includes a one-click **Share** link button.

## Project Structure

```
.
├── index.html   # Complete standalone FitMyPix web app (UI, styles, canvas engine & ZIP logic)
└── README.md    # Repository documentation

```

## How to Run Locally

1. Download or clone this repository containing `index.html`.

2. Double-click `index.html` to open it directly in any modern browser (Chrome, Edge, Firefox, or Safari)—no build step, Node.js, or backend server is required.

## How to Publish on GitHub Pages

1. Create a new **Public** repository on GitHub and upload `index.html` (and `README.md`) to the root branch (`main`).

2. Open your repository's **Settings** -> **Pages**.

3. Under **Build and deployment** -> **Branch**, select **`main`** and **`/(root)`**, then click **Save**.

4. After deployment finishes (usually 1–2 minutes), your live web app will be available at:
   `https://<your-username>.github.io/<repo-name>/`

## Privacy & Browser Notes

* **100% Client-Side Processing:** Images remain in your local browser memory and are never uploaded to external servers.

* **External Dependencies:** Tailwind CSS, Google Fonts (`Inter`), and JSZip are loaded via CDN when online, with local style fallbacks and `PureZipBuilder` included in `index.html`.

## Credits

* **Build & Designed by Arun**
