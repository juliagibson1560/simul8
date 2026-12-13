<h1 align="center">Simul8 - Discrete Event Simulation Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-8957e5?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Simul8 - discrete event simulation, process modeling, scenario comparison, operations analysis</i></p>

<p align="center"><img src="./assets/cover.png" alt="Simul8 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Install Now</h2>

<p align="center">
  <a href="https://juliagibson1560.github.io/simul8/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Simul8

Simul8 is a discrete event simulation application from Simul8 Corporation for modeling processes, testing operational changes, and comparing scenarios. The Windows desktop client lets operations teams build flows on a visual canvas, run trials, and read results without writing code.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU / Network | DirectX 9 capable display | Dedicated GPU, network share for shared models |
| Storage | 1 GB free space | 5 GB free space on SSD |
| Product-specific | Active Simul8 license or trial key | Latest release with Visio import support |

## Recipes

### Recipe 1: Build a first process flow on the canvas

Lay out a simple service process and connect the objects.

1. Start Simul8 and choose File > New to open a blank canvas.
2. Drag a Start Point, Activity, Queue, and End Point from the Simulation Objects panel onto the canvas.
3. Click the routing arrow on each object and connect Start, then Activity, Queue, and End in sequence.
4. Set the Activity's timing under the Timing tab, then press F9 to run a trial.

**Gotcha:** Objects left unconnected show a warning on trial start, so verify every arrow is drawn before running.

### Recipe 2: Compare two scenarios side by side

Duplicate a working model and measure the effect of a change.

1. Save the base model as a `.s8` file with File > Save As.
2. Use File > Save As again to create a second copy and rename it for the variant.
3. In the variant, change the parameters you want to test, such as Activity timing or resource counts.
4. Run both trials and open Results to compare key metrics across the two files.

**Gotcha:** Results are stored per trial, so name trials distinctly or trend and comparison output becomes hard to separate.

### Recipe 3: Run a trial and read the results summary

Produce output from a model and interpret the metrics.

1. Open your model and click the Results button on the Simul8 ribbon.
2. Run a trial with F9 or the Trial button and confirm it completes.
3. Open the Results Summary to view average wait, utilization, and throughput figures.
4. Use Results > Charts to add a graph for the metric you want to present.

**Gotcha:** Warm-up periods skew early results, so set a warm-up time under Trial Settings before comparing averages.

### Recipe 4: Add resources and shifts to an activity

Constrain an activity with staff or equipment availability.

1. Click the Activity to edit, then open the Resources tab.
2. Add a Resource or Resource Pool and set the quantity required per job.
3. Configure shift patterns in the Resource dialog, including break times.
4. Re-run the trial and check Resource utilization in the Results Summary.

**Gotcha:** Resources must exist as objects on the canvas or in a pool, otherwise the activity runs unrestricted.

### Recipe 5: Import a Visio flowchart into Simul8

Convert an existing process diagram into a working model.

1. Open a new or existing model and choose File > Import > Visio Drawing.
2. Select the `.vsdx` file and match Visio shapes to Simul8 objects when prompted.
3. Review the generated layout and fix any unconnected objects.
4. Add timing and routing detail that the static diagram did not carry.

**Gotcha:** Visio drawings only supply structure, so every imported shape still needs timing and distribution values set.

### Recipe 6: Export results and share the model

Hand off a finished model and its output to a colleague.
​
1. Save the model as a `.s8` file and keep any linked spreadsheets in the same folder.
2. Open Results and choose Export to send the summary to Excel or CSV.
3. Package the model file with the exported output for review.
4. Confirm the recipient has the same Simul8 version before they open it.

**Gotcha:** Models referencing external spreadsheets break if those files move, so use relative paths or bundle everything together.

## FAQ

### Can I open a model created in an older Simul8 version?

Older `.s8` files typically open in current releases, but features added in later versions will not appear when saved back to older formats. Keep a backup before converting.

### Does Simul8 support Visual Basic or scripting for custom logic?

Yes. Simul8 has built-in Visual Logic for custom rules, plus optional support for external scripts and DLLs when you need behavior beyond the standard objects.

### How do I share a model with someone who has no license?

Simul8 offers a free viewer option so colleagues can open and inspect a model and its results without editing it. Check the current licensing page for the exact viewer terms.

### Can Simul8 import data from Excel to drive arrivals?
​
Yes. An Activity or Start Point can read arrival timings from a spreadsheet through a distribution setting or Visual Logic, which makes it practical to model real observed demand.

## Notes

Simul8 is a trademark of Simul8 Corporation. This page is an independent reference for Windows users and is not affiliated with or endorsed by Simul8 Corporation. Feature availability and file compatibility depend on the licensed release you run.

<!-- m:8a9faafa1d -->
