# Home: Dashboard & Agent

**Home** has two tabs: the **Dashboard**, an overview built from your trait data, and the **Agent**, an assistant that does the work for you. You can turn either off in *Settings → Application → Home*.

## Dashboard

![The dashboard](img/home/h-dash.webp)

1. **Dashboard or agent.**
2. **The overview, and your own tabs** (*My views*). **+** adds one; any card or Analyze view can be pinned there.
3. **Experiment, year, site and crop.**
4. **Every flight** of the season, as a thumbnail. Click one to open that date's run.
5. **Next steps**: runs that need your input or stopped with an error, dates with no model run yet, and a suggested comparison.
6. **The field on a date**: plots colored by a trait. Click a plot to open it on the map.
7. **A model's highest and lowest plots**, with their detections. Click one to open it.
8. **Genotypes through the season**: the top genotypes named, the others in gray.
9. **Which traits are heritable**: broad-sense heritability (H²) of each trait on each date, from a mixed model with genotype as a random effect (REML): H² = σ²g / (σ²g + σ²e / r), where r is the mean number of plots per genotype.
10. **Through the season**: up to five traits measured through the season, each with a small curve and its first and last field mean in its own units. Click one to open it.

## Agent

The agent does in the app what you ask in plain words. It can:

- upload data;
- run pipeline steps and mark plots;
- check jobs and tell you why one failed;
- answer questions about the traits;
- check a trait against your field measurements, and fit season curves;
- run a GWAS.

It follows **skills**: written procedures for each kind of task. Its runs, and anything it changed, carry a small robot mark in Process.

It checks before it reports. A model's counts come with that model's report card for the date (see [Check a model on your plots](inference.md#check-a-model-on-your-plots)); where the counts are not checked against your plots, it says so and points to the fix.

When something needs you (plot boundaries to check, a failed step, tiles to answer), its reply carries a **link to the page**:

![The agent's reply, with links](img/home/h-agent-links.webp)

 In the app the link opens that page. The agent also works from a terminal or from another assistant (through MCP): there the link is a web address of the app, or a `gemi://` link that opens the page in the desktop app.

![The agent](img/home/h-agent.webp)

1. **Past runs** of the agent; **New run** starts another.
2. **Skills**: the procedures it can follow, each with the kind of request it is for.
3. **Pick a skill**, or let the agent decide.
4. **What to work on, in words**: for example *the Davis rover run of 2026-09-17*. The agent finds the run.
5. **The task**: what the agent should do.
6. **The model** the agent thinks with, and the **compute** it uses.

Some example requests:

- *"Process the drone flight of 2026-08-17 at Davis up to the plot images."*
- *"Which jobs failed this week, and why?"*
- *"Is panicle count related to canopy height in the sorghum?"*
- *"Run a GWAS of flowering time at Riverside 2015."*
- *"Count flowers on the late-season flights too."*
- *"Keep the Run across dates batch for the Davis dates going."*

The agent works through the same app, so everything it does shows in Process, Analyze and the jobs panel like your own work. For what it can save you, which model to choose and how it was tested, see [The GEMI Agent](../start_guide/agent.md).
