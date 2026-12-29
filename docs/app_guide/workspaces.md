# Workspaces & Runs

**Process** is where uploads are turned into results:

- A **workspace** groups the pipelines of one field experiment.
- A **pipeline** holds the processing settings for one kind of data: *Aerial* for drone images, *Ground* for Amiga rover runs.
- Each upload processed by a pipeline is a **run**: one date, one flight or rover pass.

<video controls muted playsinline width="100%" poster="../video/process-tour.webp" src="../video/process-tour.webm"></video>

## Workspaces

![Process: workspaces](img/workspaces/w-workspaces.webp)

1. **New workspace**: give it a name and a short description.
2. **By workspace or by experiment.** *By experiment* lists every run by experiment and date, whatever workspace it is in.
3. **A workspace card** shows previews of its latest runs, how many runs are in each pipeline, and how many need you (input needed, failed, complete). Runs started or changed by the agent carry a small robot mark.

![Create a workspace](img/workspaces/w-new-workspace.webp)

## A workspace's runs

Open a workspace to see its runs: one row per date, one column per step.

![A workspace's runs](img/workspaces/w-runs.webp)

1. **New run**: pick an uploaded dataset to process.
2. **Run across dates**: run the same steps on every date at once (see below).
3. **Filter runs** by status or crop.
4. **One column per step** (*Sync, Review, GCPs, Ortho, Bounds, Plot imgs, Traits, Models* for drone runs). The header counts how many runs have that step done.
5. **Click any cell** to open that date at that step. A tick means done. *next* is what that date needs next.
6. **Several runs on one date** (a field flown in parts, several treatments, or diurnal passes) fold into one row. Expand it for a row per run.
7. **Add another pipeline**, for example a ground pipeline beside the aerial one.

**Settings** holds the pipeline's processing settings: orthomosaic quality, stitching parameters and models.

### Run across dates

Starts the same steps on every date of the pipeline and skips dates where a step is already done. It works for drone and ground pipelines. Tick the steps to run:

- **Quick map** (drone): a fast orthomosaic per flight, enough to place plot boundaries and pick raw frames.
- **Plot images**: from the orthomosaic, or from the raw frames.
- **Trait extraction.**
- **Models**, with one or more models per crop.

Under **Image source**, set the order in which each date's plot images are tried. The table at the bottom shows each date's progress.

The queue is saved with the runs, not in the window:

- **It carries on after the app is closed.** Open the app again, or ask the agent, and each step starts when the one before it has finished.
- **It is shared with the agent.** A batch the agent queued shows here as *Queued by the agent*; one you started, the agent carries on (*"keep the Davis dates going"*).
- **Nothing starts twice.** Each step is claimed before it starts, whichever side starts it.

![Run across dates](img/workspaces/w-across-dates.webp)

## A run

A run page shows one step at a time.

![A run page](img/workspaces/w-run.webp)

1. **What this run is on**: experiment, site, crop, date, platform, camera, the treatments flown, and how many images were found.
2. **Cameras of this flight.** A flight can carry more than one camera, for example a thermal camera beside the RGB one. Every camera's upload belongs to the one run:
    - The RGB camera builds the orthomosaic, the boundaries and the traits.
    - The other cameras' frames are matched to the RGB frames by capture time. They go into the plot images, and a thermal camera also gives each plot's canopy temperature. Nothing needs doing for that.
    - When the field was flown in parts (for example one flight per treatment), each camera's row lists those parts. An orthomosaic of another camera is optional, and can be built per part from here.
3. **The steps, in three phases**: *Images in* (data sync, review images, ground control points; plot marking on ground runs), *Map and plots* (orthomosaic or stitching, plot boundaries, plot images) and *Traits* (trait extraction, models). Each step shows its status; click one to open it. Optional steps are marked *optional*.
4. **The open step.** A finished step shows what it made: the orthomosaic's preview, the ground it covers and its resolution, the plots drawn over the map, how many images got a position.
5. **Next: *step*** goes to the step to do next. A step unlocks once what it needs is done.

Any finished step can be re-run; the earlier result is kept as a version.

The steps of each pipeline are described in [Aerial Pipeline](aerial_pipeline.md) and [Ground Pipeline](ground_pipeline.md).
