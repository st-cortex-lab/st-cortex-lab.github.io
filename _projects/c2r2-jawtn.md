---
layout: project
title: C2R²-JawTN
subtitle: Towards General Imitation Pick and Place for Parallel Grippers
venue: Submitting to RSS 2027
authors: Halid A. Kadi, Emily Pondaven, John Oyekan, Kasim Terzić, Juan Ye
affiliation: University of St Andrews and Loughborough University
links:
  - { label: "Paper (coming soon)", url: "#" }
  - { label: "Code (coming soon)", url: "#" }
teaser_cols: 3
teaser:
  - { src: real_pick_red_in_green.mp4, caption: "C2R²-JawTN on the real UR3e: putting the red block in the green bowl" }
  - { src: real_stack_block_pyramid.mp4, caption: "C2R²-JawTN on the real UR3e: stacking the block pyramid" }
  - { src: real_towers_of_hanoi.mp4, caption: "C2R²-JawTN on the real UR3e: moving the rings of the towers of Hanoi" }
abstract: >-
  The pick-and-place primitive underlies most of a robot's manipulation activity, for which the parallel gripper is the most commonly adopted end-effector. With a parallel gripper, a policy must output a grasp angle and both heights, and the grasp holds only by friction, which is more complex than what simple pick-and-place policies output. For general pick and place across a wide range of tasks, a policy also needs precision, knowledge of the global and local scene, and a diverse set of actions, and dense action maps are too coarse for millimetre placement. We build <em>JawRaven</em>, Ravens' ten tasks in MuJoCo for a parallel gripper, and <em>Real-JawRaven</em>, a printable copy of every simulated object. We propose <em>C2R²-JawTN</em>, a coarse-to-fine Transporter that looks again twice in finer, turned windows and learns both heights. We find that a suction benchmark overstates how well a policy places, and that a parallel-gripper policy fails mainly because it places imprecisely. From one overhead RGB-D camera, one architecture solves both of the hardest tasks in most episodes, doubling the naive Transporter's success on the pyramid and more than tripling it on the kits.
sections:
  - title: Policies compared on the hard tasks
    text: "Every policy on the same held-out scenes, filmed from the front. Diffusion Policy and ACT act in closed loop and use their whole time budget when they fail, so their clips are sped up to end with the others. On the pyramid they are shown on the white-middle stand their training data show; the other policies' data show the grey-middle one."
    groups:
      - title: "Stack a pyramid, held-out episode 10"
        cols: 3
        centre: true
        items:
          - { src: cmp_stack-block-pyramid_ep010_dpact_diffusion_n100.gif, caption: "Diffusion Policy (sped up): fails" }
          - { src: cmp_stack-block-pyramid_ep010_dpact_act_n100.gif, caption: "ACT (sped up): fails" }
          - { src: cmp_stack-block-pyramid_ep010_px_naive.gif, caption: "naive JawTN: fails" }
          - { src: cmp_stack-block-pyramid_ep010_etn_base.gif, caption: "Equivariant TN: fails" }
          - { src: cmp_stack-block-pyramid_ep010_r13_c2r2.gif, caption: "C2R²-JawTN (ours): succeeds" }
      - title: "Stack a pyramid, held-out episode 11"
        cols: 3
        centre: true
        items:
          - { src: cmp_stack-block-pyramid_ep011_dpact_diffusion_n100.gif, caption: "Diffusion Policy (sped up): fails" }
          - { src: cmp_stack-block-pyramid_ep011_dpact_act_n100.gif, caption: "ACT (sped up): fails" }
          - { src: cmp_stack-block-pyramid_ep011_px_naive.gif, caption: "naive JawTN: fails" }
          - { src: cmp_stack-block-pyramid_ep011_etn_base.gif, caption: "Equivariant TN: fails" }
          - { src: cmp_stack-block-pyramid_ep011_r13_c2r2.gif, caption: "C2R²-JawTN (ours): succeeds" }
      - title: "Assemble kits, held-out episode 1"
        cols: 3
        centre: true
        items:
          - { src: cmp_assembling-kits_ep001_dpact_diffusion_n100.gif, caption: "Diffusion Policy (sped up): fails" }
          - { src: cmp_assembling-kits_ep001_dpact_act_n100.gif, caption: "ACT (sped up): fails" }
          - { src: cmp_assembling-kits_ep001_px_naive.gif, caption: "naive JawTN: fails" }
          - { src: cmp_assembling-kits_ep001_etn_base.gif, caption: "Equivariant TN: fails" }
          - { src: cmp_assembling-kits_ep001_r13_c2r2.gif, caption: "C2R²-JawTN (ours): succeeds" }
      - title: "Assemble kits, held-out episode 3"
        cols: 3
        centre: true
        items:
          - { src: cmp_assembling-kits_ep003_dpact_diffusion_n100.gif, caption: "Diffusion Policy (sped up): fails" }
          - { src: cmp_assembling-kits_ep003_dpact_act_n100.gif, caption: "ACT (sped up): fails" }
          - { src: cmp_assembling-kits_ep003_px_naive.gif, caption: "naive JawTN: fails" }
          - { src: cmp_assembling-kits_ep003_etn_base.gif, caption: "Equivariant TN: fails" }
          - { src: cmp_assembling-kits_ep003_r13_c2r2.gif, caption: "C2R²-JawTN (ours): succeeds" }
  - title: JawRaven
    groups:
      - cols: 2
        widths: "640fr 516fr"
        items:
          - { src: 01.jpg, caption: "The cell: a UR3e with a Hand-E jaw, the overhead D435i's beam (yellow), the region the policy sees (red) and the half-ring the arm works in (blue)" }
          - { src: 02.jpg, caption: "What the policy is given and returns: the RGB and height maps from the overhead camera, and the action (the jaw at the pick in red, at the place in blue)" }
      - items:
          - { src: 03.jpg, caption: "The ten tasks: each start scene in PyBullet Ravens, then JawRaven's start and goal" }
          - { src: 04.jpg, caption: "Why assembling kits is harder: in Ravens the cup drops a piece over a painted outline; in JawRaven the jaw must fit it into a pocket with 4 mm of play" }
  - title: C2R²-JawTN
    groups:
      - items:
          - { src: 05.png, caption: "The architecture of C2R²-JawTN, one row per level, each on a map twice as fine as the one above. Every level cuts its windows round the answer passed down (dashed) and adds a correction to it. Beside each network we show its input for the kits step below (colour above height; a key also gets the jaw-line mask), and on the arrows the key and query features of the same step. Shapes are turns × rows × columns × channels." }
          - { src: 06.png, caption: "C2R²-JawTN's action inference on one held-out kits step. A coarse Transporter scores the whole map, then two refinement levels look again in finer, turned windows round the answer passed down. Each row shows a level's input, its scores over the cells it searches and its scores over the turns at its choice. Boxes: red and purple where the pick and the place scores reach, yellow the next level's input window. We sum the three levels' answers, in the map's normalised coordinates [−1, 1]; this step seats its piece, with pick and place errors of 0.29 % and 0.27 % of the map's span." }
  - title: Real-JawRaven
    groups:
      - items:
          - { src: 07.jpg, caption: "Every object prints one to one from the simulation, in real filament colours" }
---

{% include c2r2_results.html %}
