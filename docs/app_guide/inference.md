# Inference & Training

Inference runs a trained model over a run's plot images, in the **Models** step (called *Inference* before v0.1.2). Models can detect and count things (panicles, flowers, pods, seedlings), segment them, or classify plots. A model's per-plot counts are stored as traits and appear in Analyze like any other trait. The step is the last one of both pipelines. Open it with **Open Tool** (or **Re-open Tool**) on a run's *Models* step.

The **Training** page in the sidebar holds the rest: the *Counting track* (checking detection models on your plots), *Plot classes* (labeling whole plots), and the *Library* of labels, models and their performance.

Models can come from:

- **Roboflow**: a model ID and an API key.
- **Hugging Face**: including zero-shot detectors that find objects from a text description.
- **Your own weights**: a model trained here, or uploaded.

Keys for Roboflow and Hugging Face are saved under *Settings → Keys & tokens*.

## Results on a run

![The inference tool](img/aerial/a-inf-tool.webp)

1. **Run a model** on this date's plot images.
2. **Label & train**: label images and train a model of your own (see below).
3. **Each model's runs on this date**, newest first: how many plots and the mean count per plot. **View results** opens the detections.

## Run a model

![Run a model](img/inference/i-run.webp)

1. **Model**: one set up for the pipeline (**Set up models**), or any saved one.
2. **Image source**: plot images from the orthomosaic, straightened views from the raw frames, whole raw images, or, for ground runs whose plot images came from the raw frames, **every frame of each plot, no overlap (counts summed)**: each plot's count is the sum over its non-overlapping frames, so no plant is counted twice.
3. **Run on** the image shown (to try the model) or on every image of the date.
4. **Preview**: step through the plot images.

To run a model on every date at once, use **Run across dates** on the workspace's run list (see [Workspaces & Runs](workspaces.md#run-across-dates)).

## Check the results

![A model's results](img/inference/i-results.webp)

1. **Confidence**: hide detections below a threshold, and see the counts change.
2. **Use this threshold in Analyze**: the per-plot counts in Analyze use it from then on. Tick *other dates* to apply it to the same model on the other dates.
3. **Label**: correct the boxes on this image (see below).
4. **Plots**, sorted by plot number or by count. Very high or very low counts are the first to check.
5. **The detections** on the plot. Zoom with the wheel and drag to move. Arrow keys step through the plots.

**CSV** downloads the counts.

## Label & train

When no model counts what you need, or counts it badly in your conditions, label some images and train one. Glare, a different growth stage or another camera are common reasons.

![Label & train](img/inference/i-menu.webp)

- **Start from a model's detections**: the model's boxes are a first draft. Correct them, adding what it missed and removing what it got wrong.
- **Start blank**: draw the boxes by hand, or find objects from an example box or a description.

Labeled images are kept as a **set**, one set per kind of object, shared across dates. **Train** fits a model on the set. Include labeled images from several dates, so the model sees different light and growth stages. When training finishes, the new model appears in the model list for every run.

Models get readable names (**Rename models**, beside the model picker); the stored trait names stay as they are.

## Check a model on your plots

Before trusting a model's counts, check it against a few plots you have looked at yourself. **Training → Counting track** does this for every model and every kind of object in an experiment. (This checks a model against what you labeled in the images; to check a trait against what was measured in the field, see [Improve a trait](analyze.md#improve-a-trait).)

![Training → Counting track](img/inference/i-validate.webp)

1. **Experiment.**
2. **The counting track**: *Validate*, *Model health*, *Improve*, *Model check*, *Use*. A click goes to that part of the page.
3. **One column per date.** Each cell says how many plots are validated on that date: **Prepare** makes a sample of plots with the model's boxes, **Validate** opens the next plot. In a plot, keep or reject each box, draw the ones the model missed, then **Plot validated**. Some dates are set aside as a **test set**: their plots are never trained on, so they can check any model fairly.
4. **The model and the label set** for each object.
5. **Model health**, one row per kind of object (flower, pod…): on how many dates it was checked, how many of your objects it **found**, how many of its boxes were **false**, the recommended route (see below), and the **next plot to validate**.

Below it are three tabs: *3 · Improve (crop classifier)*, *4 · Model check (count error per date)* and *How validating works*.

Model health is each model's **report card** from the validated plots: how many of your objects it found, how many of its boxes were wrong, and whether its counts rank the test-set plots the way your counts do, date by date. The table recommends a route:

| Route | When |
|---|---|
| **Use as is** | it finds most objects and agrees with your plots |
| **Add a crop classifier** | it finds the objects but also boxes look-alikes, or disagrees on some dates |
| **Replace** | it finds under a tenth of the objects |

**Model check** compares every model for one kind of object on the validated plots it never trained on.

![Model check](img/inference/i-health.webp)

1. **4 · Model check (count error per date).**
2. **One object** (flower, pod…): click it to open its comparison.
3. **Count error and threshold**: each model's count error per plot on those fresh plots (with its 95 % range), the threshold that best matches your counts, and the bias.
4. **Use it**: **Count with** that threshold (Analyze's counts use it after the next run), **Validate with this** model from now on, or **Run on** the validated plots the model has not run on yet.
5. **Count error per date**: the same error, date by date, with count / hand count and the number of plots in brackets. Amber: too few plots on that date, so its threshold comes from the other dates.

## Classifier loop

When the report card says *Add a crop classifier*, the model's boxes are kept as candidates and a small classifier decides which of them count. You answer yes or no on single boxes, never draw.

![The classifier loop](img/inference/i-loop.webp)

1. **The tabs** below the model health table.
2. **Pick the object.** The one the report card sends to a classifier is marked *recommended*.
3. **Start from** your validated plots or from scratch, and the **goal**: filled in with the fewest answers that can settle (15 on each date and 100 in all, in whole pages). Type over it if you like. The first time, **Prepare all dates** reads every candidate box on every plot and date once (a few minutes per date on a graphics card).
4. **Next page**, or **Save as model** once it has settled.
5. **Next:** always says what to do.
6. **Settled or not yet**, and what is still missing.
7. **Per date**: the mean index per plot (or counts, where calibrated), the answers on that date, and the check against held-out plots, with *accept unchecked*.

Below it, a page of 25 tiles: the boxes the classifier is least sure about, from all dates. Each shows its current guess: green ✓ is the object, red ✕ is not. Click the wrong ones, then **Confirm page**; the classifier is fitted again.

![A page of tiles](img/inference/i-loop-tiles.webp)

The loop is done when three things hold:

- the plot ranking no longer changes from one page to the next;
- every date has enough answers;
- on every date, the ranking agrees with that date's test-set plots (Spearman 0.5 or more on at least 3 plots), or you tick **accept unchecked** for that date. Saved results record which dates were checked and which were accepted unchecked.

**What it gives.** Each plot gets an **index**: the sum of the classifier's yes-probabilities over its boxes. It ranks plots within a date. On a date with test-set plots, a factor fitted to their hand counts turns the index into **counts**, shown with their typical error (± per plot). Other dates stay a relative index.

In our cowpea flower test, 400 answers (13 minutes) ranked held-out plots as well as a classifier trained on 53 fully validated plots, and fixed late-season dates where the detector alone failed.

## Plot classes

Some traits are a property of the whole plot rather than a count: a growth stage, a disease or stress score, dry pods visible or not. **Training → Plot classes** labels them.

![Training → Plot classes](img/inference/i-classes.webp)

1. **Experiment** and a **set name** (a set with that name already in the experiment opens with its labels).
2. **Classes**: name them, or start from a ready list (*Legume growth stage*, *Severity score (0–4)*, *Stress*).
3. **Start labeling**: plot images one at a time; a number key picks the class and moves on, the arrows go back and forth, `S` skips.
4. **Train a classifier** once each class has at least 10 plots: *Standard (YOLO11s-cls)*, *Fast*, *Larger*, or *For other images (ConvNeXt-T, slower)*, which carried over best to blurrier images from other flights. Pick a date it never sees to check it, or a random fifth of the plots.

The classifier saves each class's score per plot as a trait, which can be followed through the season like any other.

!!! tip "Compare plots within a date"
    Counts from images depend on the light and the growth stage: sunny dates often count fewer flowers than overcast ones. Compare plots within one date, and compare dates only where test-set plots calibrate them.
