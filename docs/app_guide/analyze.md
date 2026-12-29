# Analyze

**Analyze** shows the measured traits plot by plot through the season. Every trait lands here: from trait extraction, from models, from thermal images, from weather stations, and from field measurements you uploaded. It has three areas:

- **Explore**: tables, plot images by date, single-trait charts, several traits together, and maps.
- **Improve a trait**: check an image trait against your field measurements, calibrate it, and fit a curve through the season.
- **Compare plantings**: one trait across seasons, sites, crops or treatments, genotype by genotype.

Pick an **experiment, season, site and population** at the top; every tab works on that choice, and the choice carries across the areas.

<video controls muted playsinline width="100%" poster="../video/analyze.webp" src="../video/analyze.webm"></video>

## Explore

### Table

Every plot's traits on each date, a row per plot per date.

![Analyze → Explore → Table](img/analyze/an-table.webp)

1. **Areas and tabs**: *Explore*, *Improve a trait*, *Compare plantings*; in Explore, Table, Query, Single trait, Multivariate and Map.
2. **Experiment, season, site and population (crop).**
3. **Traits shown**, grouped by source (imagery, models, field data). *Also traits not measured here* adds traits from other experiments and sites. An image trait never compared with field data carries a dot; downloading it, or using it in a GWAS, asks first.
4. **Each date**, or one date.
5. **Filter plots** by plot number (`plot:12`), accession (`acc:CB27`), date (`date:2022-07`) or any text.
6. **Download CSV.**

Click a row to see that plot's image on that date.

### Query

Find plots and see their images across the season, with each date's traits under the image.

![Analyze → Query](img/analyze/an-query.webp)

1. **Find plots** by plot number or accession. An accession adds all of its plots.
2. **The plots you added.** Remove one with its ×, or clear them all.
3. **Image source and size.** Plot images from the orthomosaic, the raw frames or the thermal camera; small, medium or large. *Only dates with images* hides the empty dates.
4. **Each plot through the season**, a row per plot and a column per date. Click an image to open it full size.

### Single trait

Pick a trait to see it through the season, plot by plot, or across genotypes and sites.

![Analyze → Single trait](img/analyze/an-single.webp)

**Chart type**:

- **Through the season**: the mean, the middle half of the plots, and the range on each date.
- **Season table**: a plot per row, a date per column.
- **Histogram.**

Outliers are left out by default; *Include outliers* shows them. Narrow the chart by experiment, season, site, dataset or population.

**Statistics** on the trait: analysis of variance (ANOVA) across genotypes, broad-sense heritability with best linear unbiased predictions (BLUPs), and genotype plus genotype-by-environment (GGE) biplots. Heritability fits the field design's blocks when the plots carry them, is reported per treatment when there is one, and states the model it used beside each estimate. Heritability says how much of a trait's variation is genetic, not whether the trait follows the field value it stands for: for that, use [Improve a trait](#improve-a-trait).

**Genotype trends** draw each genotype's mean through the season, with its replicates as a band. Smoothing is off unless picked (a moving average, LOESS, only increasing, or a growth curve); the measured means stay as faint dots under a smoothed line.

### Multivariate

Several traits together:

- **Correlation**: which traits rise and fall together.
- **PCA**: the main axes of variation across plots.
- **MANOVA**: whether genotypes differ across several traits at once.

*Average replicates by genotype* correlates genotype means instead of single plots. Pick the experiments, seasons, sites and traits, then **Run analysis**.

![Analyze → Multivariate](img/analyze/an-multi.webp)

### Map

Each date's orthomosaic with its plots colored by a trait.

![Analyze → Map](img/analyze/an-map.webp)

1. **Date.**
2. **Color plots by a trait** (a heatmap), or show outlines only. For a count, pick the model whose count is shown.
3. **The orthomosaic under the plots**, with the opacity of each layer.
4. **Compass.** The map turns the field to fill the view when that shows it larger; the compass shows where north is, and a click switches between north up and the turned view.
5. **Legend**: the trait's name, unit and color scale.

Click a plot for its traits and image.

## Improve a trait

Model outputs are traits like any other, but they are on the images' scale. *Improve a trait* checks them against what was measured in the field.

At the top, the field data in scope, in two kinds:

- **Measured on a day** (hand counts on a sampling date): the same quantity as the trait, so it is checked date by date and can calibrate it.
- **One value per plot** (days to flowering, yield, seed weight): not the same quantity, so fit the season curve and see which of its numbers follows it.

On the left, the traits from images, each with its state (*not checked*, *checked*, *calibrated*) and what was made from it (calibrated copies, curve traits). On the right, the picked trait's steps: **1 · Measured**, **2 · Checked against field**, **3 · Season curve**, **4 · Compare plantings**, **5 · Use** (heritability, GWAS). The app suggests the next one.

### Check against field data

![Improve a trait: the field check](img/analyze/an-check.webp)

1. **Field measurement**: a column of an uploaded sheet, or another trait in the app (such as days to flowering recorded here).
2. **It measures**: *the same thing, in the same units*, or *something related* (correlation only).
3. **Compare** pairs the plots (a dated sheet with the nearest flight, within 3 days) and shows how well the trait ranks plots and genotype means on each date (Spearman ρ), a scatter against the field values, and, for the same quantity, the bias, the error, the scale and a calibration line scored on plots it was not fitted on. It says when a check rests on few plots.
4. **Save calibrated copy** saves the values put on the field's scale as a new trait; the original stays as it is. The calibration is one straight line across all plots and genotypes. It is refused when it predicts poorly on plots it was not fitted on, unless you ask again.

With no field data, a trait can be marked **used without checking**; its values then stay on the images' scale.

### Season curve

Each plot's values through the season, read as a few numbers (when it rose, how high, how fast) that can be used like yield.

![Improve a trait: a season curve](img/analyze/an-curve.webp)

1. **Time axis**: days after planting, or growing degree days (from the weather, with a base temperature per crop). It asks for a planting date or weather when one is missing.
2. **Curve shape**, suggested for the trait: logistic, Gompertz or linear-plateau for traits that accumulate (cover, height, pods), a single peak (Weibull or Gaussian) for flowering, and more shapes. A single peak cannot follow two flushes in one season: smooth the points instead.
3. **Preview fit** shows how many plots fit and how closely, the plots to look at, and each genotype's plots against their curves. **Save as curve traits** saves the curve numbers (onset, peak, peak time, area under the curve…) as traits of the season.

A curve helps with few flights or long gaps between them, but it is a choice: the points are what was measured.

## Compare plantings

The same trait across plantings (seasons, sites, crops or treatments), genotype by genotype. Each planting can use its own trait (another model's counts, or a calibrated copy), and all are put on one time axis.

![Compare plantings](img/analyze/an-compare.webp)

1. **Time axis**: days after planting, or growing degree days.
2. **The plantings**: experiment, season, site and crop, the trait, the treatment and the planting date. *Add a planting* adds another.
3. **Read the season from** the points (the default), smoothed points, or a curve. A warning names a planting that a curve fits poorly.
4. **Each genotype's points** in every planting. Click a point to see its plot images, with the model's detections.
5. **The table**: each curve number's mean per planting, whether genotypes rank the same across plantings (ρ), and the genotype, planting and genotype × planting shares of the variation.

For many environments at once, use the GGE biplot in *Explore → Single trait*.

!!! note "Weather moved"
    The weather view is now in *Files → View → Weather* (see [Weather](upload.md#weather)).
