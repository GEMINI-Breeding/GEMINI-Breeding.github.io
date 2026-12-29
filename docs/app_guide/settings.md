# Settings & Console

## Settings

**Application**

- **Home**: show the dashboard, the agent, or both.
- **Data & services**: where the data is stored and which services the app talks to.
- **Compute**: see below.
- **Sign-in.**
- **Move data between installs**: see below.
- **About.**

![Settings → Application](img/settings/s-app.webp)

### Compute

Where the processing runs: this computer, or a cluster. Each kind of job has its own worker:

- rover extraction;
- stitching;
- orthomosaic;
- map tiles and plot images;
- models and traits;
- genome-wide association;
- the agent's language model.

A worker starts when a job needs it and stops after a while with no jobs. Two workers gain most from a graphics card: the orthomosaic worker (Standard quality and above run about twice as fast) and the models worker (the crop classifier's image features about 15-20 times faster). For each worker you can see whether it is running, start or stop it, and choose where it runs (*Run on*).

On a cluster, **Share this session with my group** lets members of your group join the same session: they start their own workers on their own allocation and work on the same data.

![Settings → Compute](img/settings/s-compute.webp)

On a cluster, the core starts a worker whenever jobs of its kind are waiting, so work started by you or the agent goes on with the app closed.

### Move data between installs

Export part of an experiment (season, site, population, traits, dates) to a bundle file: its layout and boundaries, trait records, field measurements and saved field checks. Choose whether plot images come along (none, smaller copies to look at, or full size, optionally with the orthomosaics); the export says how many files and how large before it starts. On the other install, import the bundle, see what it would add, and bring it in, optionally as a copy under another name.

### Keys & tokens

- A **Hugging Face access token**, for gated or private models.
- A **Roboflow API key**, for Roboflow models.

Keys are saved with your account and used by any model that has no key of its own. Only you can see them.

![Settings → Keys & tokens](img/settings/s-keys.webp)

**Account** changes your name and password. **People** sets who each experiment belongs to: a public experiment shows in everyone's lists, a private one only in the lists of the people linked to it. Administrators can add people there.

## Console

The running log of the app, the agent and the jobs, for when something seems stuck. Filter it by source (the jobs on the cluster, the agent, the app) or by text, and copy it to share.

![Console](img/settings/s-console.webp)
