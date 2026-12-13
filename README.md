<h1 align="center">Qupath - Whole-Slide Image Analysis Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2b8a3e?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Qupath - whole-slide imaging, cell detection, spatial profiling, tissue classification</i></p>

<p align="center"><img src="./assets/cover.png" alt="Qupath on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Setup Button</h2>

<p align="center">
  <a href="https://belov48.github.io/qupath/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Qupath

Qupath is an open-source desktop application from the QuPath project for analyzing whole-slide tissue images. It combines cell detection, classification, and spatial profiling on top of Bio-Formats and OpenSlide readers, running locally on Windows without a server backend.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or better |
| RAM | 8 GB | 32 GB or more |
| GPU | Integrated graphics | Discrete GPU with OpenGL 2.0 |
| Storage | 2 GB free for app and cache | SSD with 50 GB free for slide pyramids |
| Image formats | Bio-Formats and OpenSlide readers | Vendor formats via Bio-Formats plus DICOM |

## Recipes

### Recipe 1: Open a whole-slide image and build a pyramid

Load a large SVS or MRXS slide without running out of memory.

1. Choose **File > Open** and select the `.svs` or `.mrxs` file.
2. In the **Image** tab, confirm the pixel size and magnification fields.
3. Choose **File > Export > OME-TIFF** to write a pyramidal copy if the reader is slow.
4. Reopen the exported file and check the thumbnail renders on the left panel.
​
**Gotcha:** Whole-slide files above roughly 4 GB need enough free RAM for the tile cache, so close other viewers before opening.

### Recipe 2: Run cell detection on an annotated region

Detect nuclei inside a drawn region of interest.

1. Draw a polygon with the **Polygon** tool around the tissue area.
2. Select the annotation, then choose **Classify > Cell detection > Cell detection**.
3. Set the estimated nucleus diameter range in the dialog and click **Run**.
4. Inspect the resulting cells in the **Hierarchy** tab and adjust the threshold if needed.

**Gotcha:** Detection runs only inside the selected ROI, and a missing selection defaults to the whole slide, which is very slow.
​
### Recipe 3: Train a simple classifier on sample cells

Assign cell classes from a few hand-picked examples.

1. Select representative cells and press **Set class** to label them (for example Tumor or Stroma).
2. Open **Classify > Object classification > Train object classifier**.
3. Choose the features to include, then click **Train**.
4. Click **Apply to all** and review color overlays on the slide.

**Gotcha:** Too few examples per class produce unstable boundaries, so include at least a dozen samples of each type.

### Recipe 4: Export detection results to CSV

Write cell measurements out for use in a spreadsheet or R.

1. Open **Measure > Export measurements**.
2. Choose the detection level (**Cells** or **Annotations**) in the dialog.
3. Select the measurement names to include and set the output path.
4. Click **Export** and open the `.csv` to verify the columns align.

**Gotcha:** Exporting the whole slide on a huge image can exhaust memory, so restrict export to selected annotations when possible.

### Recipe 5: Measure stain intensities per region

Compare biomarker expression across tissue compartments.

1. Draw or import annotations for each compartment and set their classes.
2. Open **Analyze > Calculate features > Add intensity features**.
3. Pick the channels (for example DAB or Hematoxylin) and click **OK**.
4. Open **Measure > Show detection measurements** to filter and review results.

**Gotcha:** Intensity measurements depend on the chosen stain vectors, so verify them under **Image > Stain vectors** first.

### Recipe 6: Create a project with multiple slides

Group related slides for batch processing and comparison.

1. Choose **File > Project > Create project** and select an empty folder.
2. Drag slide files into the **Project** tab, or use **Add images** in that panel.
3. Draw annotations or run cell detection per image.
4. Use **Run for project** to apply scripts or classifiers across all images.

**Gotcha:** Projects store absolute paths, so moving slides to another drive breaks the image links until you re-add them.
​
## FAQ

### How do I switch between pixel and micrometer measurements?
Open **Image > Properties** and set the pixel size, then toggle units in the measurement table or annotation statistics.

### Can Qupath open DICOM whole-slide images?
Yes, DICOM WSI is supported through the Bio-Formats reader, though some vendor-specific DICOM tags may require a newer reader build.

### Why is a slide rendering as a blank thumbnail?
Most blank thumbnails come from a missing or slow reader; try **File > Export > OME-TIFF** to rewrap the file into a readable pyramid.

### How do I add a custom Groovy script to the menus?
Use **Automate > Script editor**, write or paste the script, then choose **Run > Add to menu** to register it under the automation menu.

## Notes

QuPath is an open-source project maintained by the QuPath development team; QuPath and its logo are acknowledged as names of that project. Windows is a trademark of Microsoft Corporation. No affiliation with slide scanner vendors is implied.

<!-- m:71bd029a5f -->

