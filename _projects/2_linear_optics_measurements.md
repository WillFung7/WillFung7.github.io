---
title: 2. Linear Optics Measurements
has_children: true
nav_order: 2
layout: default
toc: true
---

# Linear Optics Measuremenets

Measuring the linear optics allows accelerator physicists to estimate how the beam behaves linearly around the ring. One type of measurement is done by measuring turn-by-turn (TBT) data from beam position monitors (BPMs). These BPMs keep track of transverse ($$x, y$$) beam centroid positions (average values). A measurement can then done using numerous different methods developed throughout the years.

## What are Linear Optics?
An accelerator contains many multipole magnets to help bend and focus the beam around a ring. **Dipoles** are used to steer a beam to make sure it curves along with the accelerator. **Quadrupoles** are used to focus the beam so that it stays in the middle of the desired beam trajectory. **Drift spaces** are regions with no magnets, and the beam is expected to "drift" in these regions, maintaining their momentum.

Imagine taking a slice of the accelerator at one of these regions, and imagine one of the beam's particles hitting that slice at some horizontal position $$x$$ and some speed (momenta) $$p_x$$ (ignoring vertical plane for now). Now imagine the particle coming back around the accelerator hitting that slice in a different $$x$$ with some $$p_x$$. For many revolutions in an accelerator, we can plot this postion-momentum space. Physicists call this a poincaré map; accelerator physicists just call it a **phase space** plot. These plots show the phase space "trajectory" of a particle with revolution. When the amplitude (distance between $$x$$ and 0) is small, it is called the linear regime.

Within this regime, the phase space trajectory anywhere in the accelerator is approximated as an ellipse, as shown in the figure below. At each revolution, the particle moves along this ellipse. This ellipse is determined mainly by dipoles and quadrupoles. This trajectory can be described with what we call the **linear optics** of the beam ($$\beta, \alpha, \gamma$$).

<figure>
  <img src="/assets/images/2_linear_optics_measurements/twiss_ellipse.png" alt="Twiss ellipse" width="400">
  <figcaption><strong>Figure 1.</strong> Twiss ellipse illustrating the phase–space boundary.</figcaption>
</figure>

These parameters are indicators of the beam's phase space properties:\
$$\beta$$: Width of the ellipse\
$$\alpha$$: Tilt of the ellipse\
$$\gamma$$: Height of the ellipse\
$$\epsilon$$: Area of the ellipse

Changing the twiss parameters around shows that $$\beta$$ is not only changing the width, and that $$\alpha$$ is not only changing the tilt, but that is what is generally done to the beam's phase space. $$\epsilon$$ is not a twiss parameter, but an invariant containing all the twiss parameters. This invariant describes the equation of an ellipse:

$$\epsilon = \gamma x^2 + 2\alpha x x' + \beta x'^2 $$

<hr />

## Twiss Plot
This is an interactive plot of the twiss parameters in relationship to the phase space of the beam. The user can also choose between distribution types. 

<div id="twiss" style="width: 100%; max-width: 700px; height: 600px;"></div>

<script src="https://cdn.plot.ly/plotly-2.35.2.min.js"></script>
<script src="/assets/js/2_linear_optics_measurements/twiss.js"></script>

<div style="max-width: 600px;">
    <label>
        \( \alpha \):
        <input id="alf-input" type="range" min="-5" max="5" step="0.05" value="0.0">
        <span id="alf-value">0.00</span>
    </label>
    <br>
    <label>
        \( \beta \):
        <input id="bet-input" type="range" min=".1" max="2" step="0.1" value="0.5">
        <span id="bet-value">0.5</span>
    </label>
    <br>
    <strong>\( \gamma = \frac{1 + \alpha^2}{\beta} = \) <span id="gam-value"></span></strong>
    <br>
    <label>
        \( \epsilon \):
        <input id="eps-input" type="range" min="0.0005" max=".01" step="0.0005" value="0.005">
        <span id="eps-value">0.005</span>
    </label>
    <br>
    <label>
        Number of Particles:
        <input id="N-input" type="range" min="100" max="5000" step="100" value="2500">
        <span id="N-value">2500</span>
    </label>
    <br>
    <button id="reset-button" style="margin-top: 10px;">
    RESET
    </button>
<div>

<hr />

The linear optics we are then measuring from BPMs are primarily the beta function. This is the beta value at every point along the ring, and it depends on the placement of the magnets as well as the properties of the beam.

At interaction regions, the beta function before and after are set to be large so that in between them (interaction point), the beta function is relatively small compared to the rest of the ring. This makes the transverse beam size small so that when opposing beams collider, the luminosity is relatively larger.