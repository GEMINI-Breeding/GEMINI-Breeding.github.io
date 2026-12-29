# Aerial Pipeline

The aerial pipeline turns one drone flight into a field map, then into plots, plot images and per-plot traits. Each flight date is a run. Open one from the workspace's run list (see [Workspaces & Runs](workspaces.md)). The steps, in order, grouped in three phases on the run page (*Images in*, *Map and plots*, *Traits*):

| Step | What it does | Needed? |
|---|---|---|
| 1. Data sync | Checks the images are in place and reads each one's GPS position | Yes (automatic) |
| 2. Review images | Leave out take-off, landing, blurry or off-field images | Optional |
| 3. Ground control points | Mark ground control points (GCPs) for accurate positions | Optional, recommended |
| 4. Orthomosaic | Stitch the images into one map of the field, with an elevation model | Yes |
| 5. Plot boundaries | Place the plot grid on the map and attach the field design | Yes |
| 6. Plot images | One image per plot, cut from the map or picked from the raw frames | For models and viewing |
| 7. Trait extraction | Vegetation fraction, canopy height, canopy temperature per plot | Yes |
| 8. Models | Run a model on the plot images (counts, detections, classes) | Optional |

A run that starts from an uploaded orthomosaic skips steps 1–4.

<video controls muted playsinline width="100%" poster="../video/aerial-steps.webp" src="../video/aerial-steps.webm"></video>

## 1. Data sync

Confirms the run's images are present and reads each image's GPS position. Nothing needs doing unless the images carry no position, or a poor one (a phone camera, for example). In that case, upload the drone's flight log or a GPS track (*GPS Logs*: ArduPilot `.bin`/`.log`, GPX, NMEA, CSV, `.pos`) or a GPS table (*Synced Metadata*) for the same date. **Start Sync** lists the logs it found; positions are interpolated at each image's capture time. If the camera's clock has no time zone, it is shifted by the whole hours that fit the log, or set the zone in the dialog. The result names the logs used, the clock shift, and any images left without a position.

## 2. Review images (optional)

Every image is a dot on a satellite map. Leave out the ones ODM should not use: take-off and landing frames, turns, blurry shots, frames off the field.

![Image exclusion](img/aerial/a-review-tool.webp)

1. **Shift-drag a box** over dots to leave those images out (shift-click for a single image).
2. The count of images **kept and left out**.
3. **Save & complete**, or **Skip** the step.

## 3. Ground control points (optional, recommended)

Ground control points (GCPs) are markers on the ground at surveyed positions. Marking them in the images ties the orthomosaic to its true position, so maps of different dates line up. ODM needs at least three GCPs marked to use them.

![GCP selection: catalog and map](img/aerial/g-gcp-top.webp)

1. **Load GCPs from CSV**: each GCP's name, latitude, longitude and elevation.
2. **The GCP you are marking.** Pick one from the list.
3. **Images near it**: within a radius of the GCP, or picked on the map with a lasso (*Map-picker*).
4. **The image map.** The dots near the active GCP are highlighted, and the GCPs are drawn at their positions.

![GCP selection: marking](img/aerial/g-gcp-low.webp)

5. **Step through** the images near the GCP.
6. **Click the marker's center** in the image. Right-click a mark to remove it. Mark each GCP in every photo that shows it.
7. **Save & complete** writes the GCP file ODM reads. ODM uses the GCPs when at least three are marked, each in three or more photos.

## 4. Orthomosaic

Runs OpenDroneMap on the images (and GCPs, if marked). The result is an orthomosaic and an elevation model; the elevation model gives plant height. Once built, the step shows a preview of the map, the ground it covers, its resolution, the number of images and the file size.

![The orthomosaic step](img/aerial/a-ortho.webp)

Each build is kept as a **version**:

- **View, rename or delete** a version.
- **Import existing** brings in an orthomosaic made elsewhere.
- **Re-run** builds again and keeps the earlier version.

![Re-run with a quality](img/aerial/a-ortho-rerun.webp)

Pick a quality when building. Three main choices, by what the map is for, and the rest under *More*:

| Quality | Use it for |
|---|---|
| **Quick map** | Placing plot boundaries; counts and plot images then come from the raw frames, which are sharper. A 5 cm/px map from the sparse reconstruction, so wind-blown plants do not smear it (about 15–25 min). No canopy height. |
| **Standard** | Canopy cover, temperature and plot images from the map (3 cm/px; about 1–2 h on CPU, about 50 min with a GPU). |
| **Plant height** | Canopy height (canopy top minus bare soil): a 2 cm surface model. Needs some soil in view of each plot. Slow. |
| *More:* **High quality** | A finer map (2 cm/px) for larger objects and height. Slow. |
| *More:* **Detailed map** | A 1 cm/px map with light 3D, for small objects where Ultra runs out of memory. |
| *More:* **Ultra** | The finest map and model (1 cm/px), if memory allows. Very slow. |
| *More:* **Draft** | An older quick preview (5 cm/px); Quick map is usually the better choice. |
| *More:* **Custom ODM flags** | Your own OpenDroneMap options. |

When a build fails, the step says why where it can, for example a map stretched over kilometers by stray images.

How long a build takes, measured on one cowpea flight of 1,031 images:

| Quality | 4 CPU, 16 GB | 8 CPU, 32-40 GB | 8 CPU + GPU | 16 CPU, 64 GB |
|---|---|---|---|---|
| Quick | 25 min | 17 min | 17 min | 15 min |
| Standard | | 101 min | 51 min | |

A graphics card halves the time of the qualities that build a dense point cloud (Standard and above) and does not help Quick. Standard on a flight this size needs about 40 GB of memory.

The viewer (the eye icon) shows the map. It downloads as a GeoTIFF, or as a Cloud-Optimized GeoTIFF (COG) for GIS software.

![An orthomosaic](img/aerial/a-ortho-view.webp)

## 5. Plot boundaries

Place one polygon per plot over the orthomosaic and attach the field design: plot number, row, column, accession, and block and treatment when the design has them. Boundaries saved for one date can be imported to another and shifted to fit. The shift moves the plots as a whole, which suits maps referenced with RTK or GCPs; maps placed by phone GPS can also differ in scale, so check them plot by plot. Once saved, the step shows the active plots over the orthomosaic, with the plot count, blocks, plot size and version.

![The plot boundary tool](img/aerial/a-bounds.webp)

1. **Map tools.** *Select an area*, *Add a plot*, show or hide the plots, the plots' opacity, and turning the view so rows run straight (*Align with plots*, *North up*).
2. **The map.** Drag a plot to move it. Shift-drag to select many, then move them together. The tools on the map's left edge draw, edit, move and delete shapes.
3. **Versions.** Save the layout as a version and make it the active one (*Save & complete step*), or save without activating it. Load an earlier version from the list.
4. **Import from…** another date's boundaries.

Below the map, **Grid** builds the plots for you:

![Grid settings](img/aerial/a-bounds-grid.webp)

- **Field design CSV**: one plot per row of the design, laid out by its rows and columns. Use *Flip rows*, *Flip cols* and *Swap axes* if the grid comes out mirrored or turned.
- **Manual**: a number of rows and columns.
- **Plot width, plot length, gaps and border rows** set the plot size and spacing; 0 fits the plots to the outer boundary.
- **Boundary from ortho extent** draws an outer boundary to start from. **Generate plot grid** fills it.
- **Import GeoJSON** or **Download GeoJSON** to move boundaries in or out of GIS software.

!!! tip "Several treatments in one field"
    When a field was flown in parts (for example a well-watered and a drought block), the tool shows each part's orthomosaic where it is nearest. One set of boundaries can cover both, each plot's image is cut from the map that covers it, and each plot's results are kept with its treatment.

## 6. Plot images

One image per plot, for the plot viewer and for inference. Trait extraction does not need them. There are two sources:

- **Orthomosaic**: each plot is cut out of the map.
- **Raw frames**: for each plot, the flight frames that show it best (the whole plot in frame, then the most top-down). They are placed with the camera positions of the orthomosaic the boundaries were drawn on. Raw frames are sharper than the map and do not smear in wind, so a Quick orthomosaic is enough. The flight's other cameras are matched by capture time and cut the same way, so a thermal camera gives each plot a thermal image and a canopy temperature.

!!! tip "Orthomosaic or raw frames?"
    | | Orthomosaic | Raw frames |
    |---|---|---|
    | Detail | the map's resolution (3-5 cm per pixel for Standard or Quick) | the camera's own (about 2 mm per pixel on our flights) |
    | Wind | moving plants smear or double | each frame is one moment, no smear |
    | Needs | the orthomosaic's quality | any orthomosaic of the flight (Quick is enough) |
    | Thermal camera | its own thermal orthomosaic | matched to the RGB frames automatically, with canopy temperature |
    | Use for | maps, canopy cover and height (trait extraction always uses the orthomosaic) | counting flowers, pods, panicles; looking at plots; thermal |

    A Quick orthomosaic plus plot images from the raw frames took about 25 minutes in all on a 1,031-image flight, against about 100 minutes for a Standard orthomosaic, and gives plot images about 25 times sharper.

    ![One plot: Quick orthomosaic, Standard orthomosaic and the raw frame](img/aerial/a-quality.webp)

![Plot images from the raw frames](img/aerial/a-frames.webp)

1. **Orthomosaic or raw frames.**
2. **Which plots**: all, only those without images yet, or a list (for example `12, 15-18, 106`, such as a plot just added to the boundaries).
3. **Run** (*Pick the frames again* re-picks them).
4. **What was picked**: how many plots and frames, any plot only partly in frame, and how the thermal frames were matched.
5. **Camera**: RGB, or the flight's other cameras.
6. **Straightened**: the best frame turned top-down to the plot. **Best frame**: the whole frame it came from.
7. **Download** the images (zip), or the manifest (CSV) of which frame each plot came from.

![Thermal plot images](img/aerial/a-frames-thermal.webp)

The thermal images are colored on one scale for every plot. The `.tif` files in the download hold the temperatures.

### Thermal camera data

Upload the thermal frames as their own dataset, with the camera set to *Thermal* and the same experiment, site, crop, date and platform as the RGB flight. Then make the plot images from the **raw frames**: the thermal frames are handled with them, nothing else needs doing.

What the app accepts:

| Thermal files | What you get |
|---|---|
| Frames converted to °C (single-band `.tif`, such as the output of DJI's thermal tools, often in a `thermal_conv` folder) | thermal plot images and each plot's canopy temperature (recommended) |
| FLIR Boson frames (16-bit `.tif`) or FLIR One Pro radiometric JPEGs | read on upload into raw signal and calibration, for the thermal viewer and a thermal orthomosaic; plot images in color, no temperatures |
| Other thermal images in color (for example a drone's unconverted `_T.JPG`) | thermal plot images to look at, no temperatures |

How the frames are matched:

1. **By capture time.** Each RGB frame gets the thermal frame taken at the same moment (from DJI-style file names, else the photo's EXIF time, within 2 seconds; the frame numbers break ties).
2. **Lined up with the RGB frame.** The two cameras share a gimbal, so a scale and a shift place the thermal frame in the RGB frame. They are found by matching the RGB frame's greenness with the thermal frame (plants are cooler than soil), as the median over the flight, then refined frame by frame where the frame lines up clearly.
3. **Cut per plot like the RGB frames.** A thermal camera sees less ground than the wide camera, so a plot's thermal view is pieced together from several frames, each levelled to the best one where they overlap (frames more than 3 °C off are left out).
4. **Canopy temperature.** The mean of the plot's thermal pixels that are at least 80% plant, the plant share measured in the RGB view of the same ground. Pixels that are partly soil read warmer and are left out. It is stored as the trait *Temp_veg_avg_C* and appears in Analyze.

## 7. Trait extraction

Measures each plot from the orthomosaic and plot boundaries:

- **Vegetation fraction**: the share of the plot covered by plants.
- **Canopy height**: from the elevation model.
- **Canopy temperature**: from the thermal camera, when it was flown.

The results are stored per plot and appear in Analyze.

![Trait extraction results](img/aerial/a-traits.webp)

1. **Each trait's summary**: its mean and range across the plots. Open it **through the season** (a chart) or as a **table**.
2. **Canopy − air temperature** compares each plot's canopy temperature with the air temperature from a weather station at the flight's time. Below zero, the canopy is cooler than the air (transpiring). Upload a station's records with **Add a station**, pick the station and time window, then **Save as a trait**. The same comparison for every flight of the season is in *Files → View → Weather* (see [Weather](upload.md#weather)).

## 8. Models

Runs a detection, segmentation or classification model over the plot images, for example to count panicles, flowers or pods. Its counts are stored per plot as traits. See [Inference & Training](inference.md).
