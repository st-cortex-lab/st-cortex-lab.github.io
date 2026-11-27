---
layout: project
title: LaGarNet
subtitle: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening
venue: Under review, IEEE RA-L
authors: Halid A. Kadi, John Oyekan, Kasim Terzić
affiliation: University of St Andrews, University of York and Loughborough University
links:
  - { label: arXiv, url: "https://arxiv.org/abs/2508.17070" }
  - { label: Code, url: "https://github.com/st-cortex-lab/LaGarNet" }
  - { label: Dataset & Models, url: "https://drive.google.com/drive/folders/1XZmaZHlttVr4IizSIaFIwCtVYrEf-SkZ?usp=sharing" }
teaser:
  - { src: lagarnet-talk.mp4, track: lagarnet-talk.vtt, caption: "Presentation video: the method, the results and real-robot rollouts (robot footage at 10× speed)" }
abstract: >-
  Manipulating cloth is a grand challenge in robotics: its many degrees of freedom yield an enormous state-action space that makes learning-based control extremely difficult to train. We present a goal-conditioned recurrent state-space model (GC-RSSM) that learns the latent dynamics of pick-and-place garment manipulation. Unlike the velocity- and position-controlled settings where world models are usually studied, high-level pick-and-place is quasi-static: the garment rests between primitive actions, so consecutive observations are not temporally continuous and each transition is one large deformation. We show that a latent world model nonetheless learns useful dynamics in this regime; our method LaGarNet matches the state-of-the-art performance of mesh-based continuous planning methods on the difficult task of garment flattening whilst using five times fewer parameters and inferring over an order of magnitude faster. Trained on our proposed coverage-alignment reward and generalisable data-collection procedure, LaGarNet is, to our knowledge, the first integrated latent world model system to flatten four garment topologies with a single policy in the real world.
sections:
  - title: Overview
    groups:
      - cols: 3
        items:
          - { src: sim-garments.jpg, caption: "Initial and goal states of the simulated Cloth3D garments in our benchmark" }
          - { src: real-garments.jpg, caption: "Real garments used for evaluation; the cream longsleeved dress is out of distribution" }
          - { src: real-setup.jpg, caption: "Single-arm UR5e setup with a top-down camera, flattening a skirt" }
      - items:
          - { src: real-dress-rollout.jpg, caption: "LaGarNet flattening a real dress. Blue arrows are early MPC action means, purple the final ones; the bottom row gives NC, NI, Max IoU and the true and predicted prior rewards (×100)." }
  - title: Method
    text: "GC-RSSM conditions both the prior and the posterior latent states on the goal observation. The policy plans in this latent space with mask-constrained CEM, scoring actions with a coverage-alignment reward that needs only garment masks, so it transfers unchanged from simulation to the real robot. Training data come from a Diffusion Policy learned from 50 human demonstrations, mixed with a mask-biased random policy; no hand-engineered oracle is needed."
    groups:
      - items:
          - { src: gc-rssm-pgm.png, caption: "Probabilistic graphical model of GC-RSSM: grey action nodes are inputs, yellow ones are sampled during planning" }
          - { src: architecture.png, caption: "Network architecture and training: the prior (red, solid) predicts the latent from h and the goal g; the posterior (orange, dashed) also integrates the observation x; a joint decoder (blue) reconstructs the observation and the reward" }
      - cols: 2
        items:
          - { src: reward.jpg, caption: "Sensitivity of the coverage-alignment reward to its weight α" }
          - { src: data-collection.png, caption: "Data collection: a Diffusion Policy expert mixed at ratio ξ with the mask-biased random policy" }
  - title: Simulation Results
    groups:
      - cols: 2
        widths: "1.45fr 1fr"
        items:
          - { src: sim-heatmap.jpg, caption: "Longsleeve flattening against SoTA baselines over 5, 10, 20 and 30 steps (best within N steps, and value at step N). LaGarNet matches the mesh-based planner MEDOR." }
          - { src: sim-radar.jpg, caption: "All four garment types by action step 20, with a single policy" }
  - title: Ablations
    text: "Mask-constrained action sampling matters most, then the reward, then the architecture. Success falls to 53.9%, 9.0% and 0.0% under the PlaNet-ClothPick, Learning2Unfold and ClothFunnels rewards, and the greedy one-step planner beats longer horizons."
    groups:
      - cols: 4
        items:
          - { src: ablation-latent-bar.png, caption: "Latent dynamics and goal" }
          - { src: ablation-reward-bar.png, caption: "Reward" }
          - { src: ablation-data-size-line.png, caption: "Data size" }
          - { src: ablation-data-ratio-bar.png, caption: "Data composition" }
      - items:
          - { src: ablation-mpc-horizon.png, caption: "Flattening against the MPC planning horizon H. Left: only the first action is constrained to the cloth mask; right: every step is constrained to the predicted mask." }
  - title: Real-World Garment Flattening
    groups:
      - cols: 2
        items:
          - { src: 02.mp4 }
          - { src: 03.mp4 }
bibtex: |
  @article{kadi2025lagarnet,
    title={LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening},
    author={Kadi, Halid Abdulrahim and Oyekan, John and Terzi{\'c}, Kasim},
    journal={arXiv preprint arXiv:2508.17070},
    year={2025}
  }
---
<h2>Real-World Results</h2>
<p>Zero-shot transfer to a UR5e, 10 trials per garment, best normalised coverage (NC, %) and successes within 20 actions. A trial succeeds when NC &gt; 90% and Max IoU &gt; 80%.</p>
<div class="table-scroll">
<table class="results">
  <thead>
    <tr><th rowspan="2">Garment</th><th colspan="2">PlaNet-ClothPick</th><th colspan="2">LaGarNet (ours)</th><th colspan="2">Human</th></tr>
    <tr><th>NC</th><th>SR</th><th>NC</th><th>SR</th><th>NC</th><th>SR</th></tr>
  </thead>
  <tbody>
    <tr><td>Longsleeve</td><td>69.2</td><td>0/10</td><td><strong>84.5</strong></td><td><strong>4/10</strong></td><td>96.8</td><td>9/10</td></tr>
    <tr><td>Trousers</td><td>60.6</td><td>1/10</td><td><strong>80.2</strong></td><td><strong>3/10</strong></td><td>100.0</td><td>10/10</td></tr>
    <tr><td>Dress</td><td>75.8</td><td>3/10</td><td><strong>100.0</strong></td><td><strong>10/10</strong></td><td>100.0</td><td>10/10</td></tr>
    <tr><td>Skirt</td><td>80.4</td><td>5/10</td><td><strong>96.5</strong></td><td><strong>10/10</strong></td><td>97.4</td><td>9/10</td></tr>
    <tr><td><strong>Total</strong></td><td>71.5</td><td>9/40</td><td><strong>90.3</strong></td><td><strong>27/40</strong></td><td>98.6</td><td>38/40</td></tr>
  </tbody>
</table>
</div>

LaGarNet matches the mesh-based planner [MEDOR](https://sites.google.com/view/occlusion-reason/home) in simulation with 7.11M rather than 37.5M parameters, and plans an action in 6 s rather than 103 s.
{: .note-text}
