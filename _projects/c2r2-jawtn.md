---
layout: project
title: C2R²-JawTN
subtitle: Towards General Imitation Pick and Place for Parallel Grippers
venue: Preprint 2026
authors: Halid A. Kadi, Emily Pondaven, John Oyekan, Kasim Terzić, Juan Ye
affiliation: University of St Andrews and Loughborough University
links:
  - { label: "Paper (coming soon)", url: "#" }
  - { label: "Code (coming soon)", url: "#" }
teaser:
  - { src: real_pick_red_in_green.mp4, caption: "C2R²-JawTN on the real UR3e: putting the red block in the green bowl" }
abstract: >-
  The pick-and-place primitive underlies most of a robot's manipulation activity, for which the parallel gripper is the most commonly adopted end-effector. With a parallel gripper, a policy must output a grasp angle and both heights, and the grasp holds only by friction, which is more complex than what simple pick-and-place policies output. For general pick and place across a wide range of tasks, a policy also needs precision, knowledge of the global and local scene, and a diverse set of actions, and dense action maps are too coarse for millimetre placement. We build JawRaven, Ravens' ten tasks in MuJoCo for a parallel gripper, and Real-JawRaven, a printable copy of every simulated object. We propose C2R²-JawTN, a coarse-to-fine Transporter that looks again twice in finer, turned windows and learns both heights. We find that a suction benchmark overstates how well a policy places, and that a parallel-gripper policy fails mainly because it places imprecisely. From one overhead RGB-D camera, one architecture solves both of the hardest tasks in most episodes, doubling the naive Transporter's success on the pyramid and more than tripling it on the kits. The results below are generated from the same evaluations as the paper. We are currently conducting real-world training and experiments to further validate this approach in the real world.
sections:
  - title: JawRaven
    groups:
      - cols: 2
        items:
          - { src: 01.jpg, caption: "The cell: a UR3e with a Hand-E jaw, the overhead D435i's beam (yellow), the region the policy sees (red) and the half-ring the arm works in (blue)" }
          - { src: 02.jpg, caption: "What the policy is given and returns: the colour and height maps, and the action (the jaw at the pick in red, at the place in blue)" }
      - items:
          - { src: 03.jpg, caption: "The ten tasks: each start scene in PyBullet Ravens, then JawRaven's start and goal" }
          - { src: 04.jpg, caption: "Why assembling kits is harder: in Ravens the cup drops a piece over a painted outline; in JawRaven the jaw must fit it into a pocket with 4 mm of play" }
  - title: C2R²-JawTN
    groups:
      - items:
          - { src: 05.jpg, caption: "The architecture: a coarse Transporter, then two refinement levels on finer, turned crops, and a depth network for both heights; pick, key, query and place outputs each in their own colour" }
          - { src: 06.jpg, caption: "Every map the networks compute for one held-out kits step that places the letter G, level by level, to the final action" }
  - title: Policies compared on the hard tasks
    groups:
      - title: "Stack a pyramid, held-out episode 10"
        cols: 3
        items:
          - { src: cmp_stack-block-pyramid_ep010_px_naive.gif, caption: "naive JawTN: fails" }
          - { src: cmp_stack-block-pyramid_ep010_etn_base.gif, caption: "Equivariant TN: fails" }
          - { src: cmp_stack-block-pyramid_ep010_r13_c2r2.gif, caption: "C2R²-JawTN (ours): succeeds" }
      - title: "Stack a pyramid, held-out episode 11"
        cols: 3
        items:
          - { src: cmp_stack-block-pyramid_ep011_px_naive.gif, caption: "naive JawTN: fails" }
          - { src: cmp_stack-block-pyramid_ep011_etn_base.gif, caption: "Equivariant TN: fails" }
          - { src: cmp_stack-block-pyramid_ep011_r13_c2r2.gif, caption: "C2R²-JawTN (ours): succeeds" }
      - title: "Assemble kits, held-out episode 1"
        cols: 3
        items:
          - { src: cmp_assembling-kits_ep001_px_naive.gif, caption: "naive JawTN: fails" }
          - { src: cmp_assembling-kits_ep001_etn_base.gif, caption: "Equivariant TN: fails" }
          - { src: cmp_assembling-kits_ep001_r13_c2r2.gif, caption: "C2R²-JawTN (ours): succeeds" }
      - title: "Assemble kits, held-out episode 3"
        cols: 3
        items:
          - { src: cmp_assembling-kits_ep003_px_naive.gif, caption: "naive JawTN: fails" }
          - { src: cmp_assembling-kits_ep003_etn_base.gif, caption: "Equivariant TN: fails" }
          - { src: cmp_assembling-kits_ep003_r13_c2r2.gif, caption: "C2R²-JawTN (ours): succeeds" }
  - title: Real-JawRaven
    groups:
      - items:
          - { src: 07.jpg, caption: "Every object prints one to one from the simulation, in real filament colours" }
---

{% include c2r2_results.html %}
