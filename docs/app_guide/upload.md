# Upload

Everything starts in **Files → Upload**. You choose what kind of data it is and describe where it belongs (experiment, season, site, crop, date, platform, camera). Then you point the app at the files. The description decides where the data is stored. It also becomes the filter you use later in Process and Analyze, so keep names consistent across uploads.

<video controls muted playsinline width="100%" poster="../video/upload.webp" src="../video/upload.webm"></video>

## 1. Pick the kind of data

![Files → Upload](img/upload/f-start.webp)

1. **Pick the kind of data.** Choose one of:
    - **Image Data**: drone or handheld photos (JPEG, PNG or TIFF; iPhone HEIC photos are refused, with how to get JPEGs).
    - **Farm-ng Binary File**: Amiga rover logs.
    - **Orthomosaic**: a map made elsewhere.
    - **Field Design**: plot, row (bed), column (tier) and genotype of every plot, and blocks or treatments if the trial has them. Blocks and treatments are kept on each plot for heritability and treatment comparisons.
    - **Field Measurements**: hand counts, yield, days to flowering, lab values, per plot or per line, as one sheet or several (for example one per sampling date). When you map the columns you choose, per column, whether it is **analyzed** as a trait, used **only to check** image traits, or **both**. (This replaces the earlier *Trait Data* and *Reference Data* uploads.)
    - **Weather Data**: weather station files (Campbell `.dat`, CSV, or a spreadsheet such as a CIMIS daily export), for canopy − air temperature and growing degree days. See [Weather](#weather) below.
    - **Genomic Data**: marker genotypes (HapMap, VCF, or a marker × line matrix).
    - **GPS Logs** and **Synced Metadata**: a drone's flight log, or the GPS track of a walk or drive (GPX, NMEA, CSV from a phone logger or RTK receiver, RTKLIB/Emlid `.pos`, or a folder of one `.json` per photo from a phone rig), or a GPS table, for images whose own positions are missing or poor.

    Each type is a card with a short hint of what it is for.
2. **Or continue a recent upload.** Another date of a field you have uploaded before fills in everything except the date.

## 2. Describe the data

![The upload form](img/upload/f-form.webp)

1. **Data type**: what you picked above.
2. **Experiment, season, site and population (crop).** Pick existing ones or type new names. A season can be given a date range where it is chosen, so winter crops that span two calendar years fall in one season. A flight over several neighboring trials can use *Mixed*: the field design's crop column then files each plot's results under its own crop.
3. **Date.** Enter one date, or let the app read it from the file names. Either way you confirm it before anything is uploaded.
4. **Platform and camera.** Drone, rover or handheld (handheld photos with GPS go through the ground pipeline like a rover's; without GPS they are paired with the field design, see [Ground pipeline](ground_pipeline.md#5-plot-images)); RGB, thermal, the drone's own camera, or another camera by name. Each camera is stored in its own folder, so an RGB and a thermal camera flown on the same date never mix.
5. **Where the files are.** See the next section.
6. **The upload area.** Drop files or whole folders here, or click to browse. Subfolders are included.

Further down the form:

![Treatment and diurnal options](img/upload/f-form-lower.webp)

- **Treatment (optional).** Use this when an experiment's data is collected separately per treatment, for example a well-watered and a drought block flown as two flights. Each treatment is kept as its own upload. Its runs are processed together, but the results stay apart.
- **Diurnal data.** Tick this when the field was covered more than once on the same date. Each pass then becomes its own run.

## 3. Where the files are

**This computer**: drop or browse files as above.

**On the cluster**: when the app runs on a cluster, type the folder's full path there. *Look* lists what is in it before anything is copied. The files are uploaded by a job on the cluster and never pass through your computer.

![Upload from a cluster folder](img/upload/f-where-hpc.webp)

**Online storage**: Box, Google Drive, Dropbox, S3, WebDAV, a web folder or SFTP. Connect an account once and browse its folders. A job copies the folder straight from the storage, so nothing passes through your computer. To take only some files, give the ending their names share (for example `_V.JPG`).

![Upload from online storage](img/upload/f-where-cloud.webp)

## 4. Check what is stored

Uploads run in the background and appear in the jobs panel at the bottom right.

**Manage** lists each experiment's uploads and results by season. Deleting an experiment removes everything it holds. Field measurement sheets are listed below the experiments under **Reference data**, each with its use: *check only* sheets are used to check image traits (field data columns in *Analyze → Table*, curve overlays, the field check); **Also analyze** copies a sheet into traits.

![Files → Manage](img/upload/f-manage.webp)

**View** counts what the app holds (experiments, datasets, traits, sensors, populations, genotyping studies). Its tabs show **trait records**, uploaded **images** and **weather**, filtered to an experiment.

![Files → View](img/upload/f-view.webp)

## Weather

*Files → View → Weather* shows the weather stations of an experiment, season and site beside the flights: the air temperature through each flight day, with the flight's window shaded, and a table that compares each flight's canopy temperature with the air temperature (CTD, canopy − air), with humidity, vapor pressure deficit (VPD) and light (PAR). Each treatment can have its own station. Growing degree days so far are shown too; they are the time axis for season curves.

- **Upload weather data** (station files, CIMIS daily sheets, spreadsheets) here or as **Weather Data** in Upload. The upload dialog also holds the **planting date** of each crop and season; the base temperature for degree days is set per crop.
- **No station?** *Fetch public daily weather* gets gridded daily weather (Open-Meteo) for the field's coordinates and the season's dates, and saves it as a station file.

![Files → View → Weather](img/upload/f-weather.webp)

!!! tip "Uploading by asking"
    The agent on the Home page can upload too. For example: *"upload the drone flight in /data/2026-08-17/RGB to GEMINI-26, Davis, Sorghum"*.
