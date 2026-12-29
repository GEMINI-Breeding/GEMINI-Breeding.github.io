# The GEMI Agent

GEMI's agent is an assistant built into the app. You tell it in plain words what you want: *"process all the Davis drone flights up to plot images"*, *"why did last night's orthomosaic fail?"*, *"which lines flowered earliest, and does the drone data agree?"*. It does the work through the same steps you would use in the app. Everything it does shows up in Process, Analyze and the jobs panel, as if you had done it yourself.

You never have to use it: every step can be done by hand. But much of image-based phenotyping is repetitive work between decisions: starting the next step on every flight date, waiting for a job, checking why one failed, filing images under the right plot. The agent takes that work over and leaves you the decisions.

![The agent's reply, with links into the app](../app_guide/img/home/h-agent-links.webp)

## What it can save you

| Without the agent | With the agent |
|---|---|
| Open each flight date, start the orthomosaic, come back hours later, start plot boundaries, then plot images, then traits, date by date. | *"Process all the 2026 Davis drone flights up to traits."* It starts every step that is due on every date, earliest date first, and carries on as jobs finish. It stops only for what needs you. |
| Draw plot boundaries again on every date. | It draws them once on the earliest date, from your field design, shows you an overlay to confirm, and moves the same plots onto every later date. Each plot keeps its label and genotype. |
| Step through a rover track frame by frame to mark where each plot starts and ends. | It marks the whole track from the crop itself: plants in the plots, bare ground in the alleys. It shows you only the passes it is unsure of. On a Riverside cowpea track it placed all 56 plots correctly. |
| Read a job log to work out why it failed. | *"Why did the orthomosaic fail?"* It reads the log and tells you the cause: a setup fault, missing images, too little overlap or memory. It also tells you what to change. |
| Set up a cluster: install the stack, choose partitions, write job scripts, start workers. | Give it your SSH login. It surveys the cluster, proposes where each part should run, and asks before each change. |
| Choose processing settings by trial and error. | It asks once what you are measuring and picks settings to match. For counting flowers or pods it uses the quick orthomosaic, then plot images cut from the sharper raw photos. On one cowpea flight (1,031 photos) that took 17 minutes, against 101 minutes for the standard map. |
| Export traits, then write a script to answer a question. | *"Which cowpea lines flowered earliest, and does the drone data agree with our hand-recorded flowering times?"* It finds the traits, runs the analysis and answers, with a link that opens the analysis in Analyze. |

!!! example "A real answer"
    Asked the flowering question above about the GEMINI 2026 Davis cowpea data, the agent used an open model (Gemma 4 31B) on the group's cluster and answered in 83 seconds. It looked up which traits were measured, ranked the lines by days to flowering, and compared plot by plot: *"Earliest: MAGIC005, CB27 and MAGIC202. Drone flower counts agree with the hand flowering times (r −0.46 over 104 plots): earlier lines had more flowers."* The run was read-only: nothing was saved or changed.

Long jobs keep going when you close the app. The agent can queue later steps (*"run the flower model on every date once its plot images are ready"*). The queue is shared with the Process tab's **Run across dates**, so whichever side is around starts each step when its inputs are ready. On a cluster, workers start for waiting jobs and stop when idle, so an overnight batch costs only the compute it uses.

## What it asks you, and what it never guesses

The agent is built to ask rather than guess wherever a wrong guess would file data under the wrong plot or waste hours of compute:

- **Facts only you know.** Which end of the field tier 1 is at, which side the first bed is on, how many plots per bed, where the rover started, which field design file belongs to a flight. It asks once and remembers them for the run.
- **A look before anything is saved.** Plot boundaries are shown as an overlay for you to confirm. Uploads are tried as a dry run first.
- **Permission before changes.** Starting or ending a cluster session, changing the setup and deleting anything all need your yes. Routine work inside your setup (uploads, pipeline jobs, reading results) goes ahead without asking.
- **No made-up results.** A model that found nothing is reported as a result, not "fixed" by lowering its threshold.

When it needs you to do something in the app, such as drawing or checking boundaries or picking ground control points, its reply links straight to that page.

## Choosing a model

The agent "thinks" with a language model. You choose it in the first-run walkthrough, or later from the gear icon on the Agent tab:

| Option | Your data | What you need |
|---|---|---|
| **An open model on this computer** (through Ollama, installed for you) | stays on your computer | a graphics card helps a lot; small models fit a 6 GB laptop GPU |
| **An open model on your cluster** | stays on your cluster | a GPU partition; setup takes 20 to 60 minutes the first time |
| **A hosted model** (Anthropic Claude, OpenAI or a compatible service) | goes to that provider | an API key; quickest to start |

Open models are free and keep field data in-house. That is why we tested how small an open model can be and still run GEMI's steps reliably.

## How we tested smaller models

A large hosted model can usually work out what to do from instructions. A small model you can run on a laptop often cannot. Small models get the meaning right but the details wrong: they assemble a storage path wrongly, skip the "preview before saving" step, or guess a missing label instead of asking. We wanted the agent to work on the free models people can run themselves, so we measured where those models fail and changed the app around them.

**The checks.** Each check gives the real agent one request a person might type, such as *"upload this drone flight"*, *"why did this job fail?"*, *"mark the plots on this rover track"* or *"stop the idle worker"*. It runs the request against a simulated copy of the app, where heavy jobs are replaced by stand-ins. Then it inspects what the agent *did*: which steps it called, with which settings, and whether its reply gave you the facts you need. There are 27 scenarios across nine areas, each worded three ways: 81 checks per model.

**What made the difference.** Better instructions barely helped. Moving decisions out of the model and into the app's tools did:

| Small models struggled to… | So the tools now… |
|---|---|
| compose storage paths and job ids | accept everyday names ("the Davis drone flight of 21 August") and find the run themselves |
| hold a long multi-step order in mind | hand back the next step after each one, already filled in |
| match exact wording ("north" vs "north end") | accept ordinary words and normalize them |
| know when to ask | refuse to go on without a missing fact, and name exactly what to ask you |
| carry facts to the final reply | repeat what you need to hear in their last result |
| read positions off pictures | measure them instead (rover plot marking from plant cover, no stakes or picture reading) |

On top of these, a **guided mode** gives smaller models extra help. It hands them the stage guide that fits the request before they start, makes "wait" and "read the result" steps for them, and adds any page links their reply left out. In v0.1.2 it is turned on in the agent's settings file (see *For developers* below).

**Results** (checks passed out of 81; models served on one GPU):

| Model | Size | Without guided mode | With guided mode |
|---|---|---|---|
| Gemma 4 31B | 31B | 70 | 78 |
| Gemma 4 26B A4B | 26B, 4B active | 56 | 75 |
| Gemma 4 12B | 12B | 50 | 64 |
| Gemma 4 E4B | about 8B | 34 | 76* |
| Gemma 4 E2B | about 5B | 26 | 53 |

\* The tool changes were developed on E4B's failures, so its score flatters it somewhat.

The smallest model went from passing 5 of 11 early checks to 76 of 81, mostly through changes to the app's tools rather than to the model. Those changes also made the app easier for people: steps that ask for facts up front, accept ordinary words and say what comes next.

!!! tip "Which model to pick"
    - **Running whole pipelines unattended:** Gemma 4 31B, on a cluster GPU (about 40 GB) or a large workstation.
    - **On a laptop:** Gemma 4 E4B handles status questions, uploads and single steps well. Check its work on long runs.
    - **Steps that look at pictures** (plot photos, checking markings) need a model that reads images. All the Gemma 4 models do.

We keep testing new open models as they appear. The full record of the rounds, what failed and what was changed is in the repository: [agent/EVALUATION.md](https://github.com/GEMINI-Breeding/GEMINI-App/blob/main/agent/EVALUATION.md).

## Using GEMI from another assistant

The installed app includes `gemi-agent`, a program with every tool the built-in agent has. A coding assistant (Claude Code, Codex, Gemini CLI or any MCP client) can drive GEMI with its own model, so you don't have to set up a model in the app:

```bash
claude mcp add gemi -- /Applications/GEMI.app/Contents/MacOS/gemi-agent mcp
```

Then ask, for example: *"Use the gemi tools. Read the skill connect-hpc and set GEMI up on my cluster; my login is `ssh you@login.cluster.edu`."* The terminal and the app share their settings, so what one sets up appears in the other. For the program's location on Windows and Linux, see the [agent guide](https://github.com/GEMINI-Breeding/GEMINI-App/blob/main/docs/AGENT.md).

## For developers: how it is built

- **Skills.** The procedures the agent follows, one per stage (upload, aerial pipeline, ground pipeline, inference, analysis, genotyping, cluster), are plain Markdown in [`agent/skills/`](https://github.com/GEMINI-Breeding/GEMINI-App/tree/main/agent/skills). Edit one to change how the agent does that stage.
- **Tools.** One tool table (`agent/gemi_agent/tools.py`, `app_tools.py`) is served to the in-app agent, the terminal (`gemi-agent chat`) and MCP clients. Tools call the same REST API the app's pages use. A tool that deletes is marked so that every runner asks first.
- **Scoped tools.** A run starts with a short list of core tools; reading a skill adds that stage's tools. Small models choose far better from 20 tools than from 60.
- **Guardrails.** A policy file decides which calls are free, ask first or are refused. On a cluster, every action goes through a single gate script confined to GEMI's folder, with job-size limits and a log of every call.
- **Guided mode.** Set `"harness": "guided"` in `agent/config.json`. Each part can be switched on its own (`harness_options`).
- **The checks.** `agent/tests/model_eval.py` runs the scenarios above against the simulated app, for any OpenAI-compatible model server.
