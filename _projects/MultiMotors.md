---
layout: page
title: Catch bonds in dynein-driven transport
description: How dynein's catch bond shapes cargo transport in optical trap experiments
img: assets/img/motor-schematic.png
importance: 2
category: work
related_publications: true
---
*This project was done in collaboration with [Dr. Sougata Guha](https://scholar.google.com/citations?user=jJ4noRYAAAAJ) under the supervision of [Dr. Sudipto Muhuri](https://scholar.google.com/citations?user=Ll07FsIAAAAJ) and [Dr. Mithun K. Mitra](https://scholar.google.com/citations?user=7MbmRfAAAAAJ).*

Inside our cells, molecular motors such as dynein and kinesin walk along microtubule filaments, carrying cargo from one place to another. Dynein has an unusual property called a **catch bond**: the harder it is pulled backwards, the *longer* it stays attached to the microtubule, which is the opposite of an ordinary bond.

In this project we asked how this catch bond changes the way dynein carries cargo, especially in optical trap experiments, where a laser holds the cargo like a spring and the pulling force grows as the motors walk.

## Stochastic model of catch-bonded dynein in a harmonic optical trap

We built a theoretical model and ran stochastic simulations of cargo carried by a single dynein motor and by teams of motors in an optical trap. We tracked two biologically relevant measures: the **first passage time**, how long the cargo stays bound to the microtubule, and the **detachment force**, the force at which the cargo lets go.

{% include figure.liquid loading="eager" path="assets/img/motor-schematic.png" title="Model schematic" class="img-fluid rounded z-depth-1" %}
<div class="caption">
    Cargo held in an optical trap and pulled by dynein motors, each modelled as a spring attached to the microtubule.
</div>

## Single-motor trap data bound the catch-bond onset force

Catch bonding can matter even for a single motor, depending on the force at which the catch bond switches on. Comparing the model's detachment forces with optical trap measurements on single dynein motors let us estimate realistic bounds for that force.

{% include figure.liquid path="assets/img/motor-experiment-comparison.png" title="Comparison with experiments" class="img-fluid rounded z-depth-1" %}
<div class="caption">
    Detachment forces from the model compared with optical trap measurements on single dynein motors.
</div>

## Run times grow sharply with motor number under catch bonding

Catch bonding makes cargo motion more persistent. Teams of catch-bonded motors stay attached far longer, and resist larger forces, than ordinary slip-bonded motors would, and the gap widens quickly as more motors share the load.

{% include figure.liquid path="assets/img/motor-team-size.png" title="Effect of motor number" class="img-fluid rounded z-depth-1" %}
<div class="caption">
    With catch bonds, the time cargo stays attached grows sharply as more motors share the load.
</div>

## Re-entrant first passage times with motor velocity and stall force

Catch bonding also produces non-monotonic, re-entrant behaviour: as motor speed or stall force changes, the time to detachment can fall, rise and then fall again. Slip-bonded motors do not show this.

## [Implications for dynein transport in cells]

[Write 2–3 sentences on the bigger picture, e.g. what this means for how cells move cargo, or which experiments could test it.]

Read the full paper: {% cite sundararajan2024 %}
