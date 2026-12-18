---
layout: project
title: STRIPS-WM
subtitle: Learning Grounded Propositional STRIPS‑style World Models from Images
description: STRIPS-WM learns symbolic predicates and STRIPS operators directly from action-labeled image transitions, enabling classical planning from start and goal images.
permalink: /projects/strips-wm/
og_image: /assets/projects/strips-wm/intro.webp
color_theme: strips-wm
authors:
  - name: Abhiroop Ajith
    url: https://abhiroopajith.github.io/
  - name: Constantinos Chamzas
    url: https://cchamzas.com/
affiliation: Worcester Polytechnic Institute · ELPIS Lab
venue: Conference on Robot Learning 2026
links:
  - label: Paper
    url: https://arxiv.org/pdf/2606.06832v2
    icon: fa-regular fa-file-pdf
    external: true
  - label: arXiv
    url: https://arxiv.org/abs/2606.06832
    icon: ai ai-arxiv
    external: true
---

<p>
  Once the robot picks up the red mug, it can put it in the bowl, but it can’t pick it up from the plate again. A classical planner needs both rules. Can we learn them just by watching how the table changes after each action?
</p>

<figure class="project-figure">
  <img src="{{ '/assets/projects/strips-wm/intro.webp' | relative_url }}" alt="The red mug moves from the plate to the bowl. Each image maps to a graph node and then to a vector of binary predicates." fetchpriority="high" data-zoomable>
  <figcaption>We record the images and action IDs in the top row. STRIPS-WM learns the graph in the middle and the binary states and action rules at the bottom.</figcaption>
</figure>

<p>
  We give <strong>STRIPS-WM</strong> pairs of images taken before and after an action. Each pair comes with a single label like <em>a</em><sub>0</sub>. To us, that label means “pick up the mug from the plate.” The model gets only the ID. Picking up the same mug from the bowl has a different ID.
</p>
<p>
  From these examples, STRIPS-WM learns which facts each action requires and which ones it changes. Given just a start image and a goal image, a planner using these rules solved every query we tested on photographs of the real table. Searching the recorded transitions directly solved 93.5%.
</p>

<section aria-labelledby="graph-heading">
  <h2 id="graph-heading">When do two images represent the same state?</h2>
  <p>
    The lighting changes between the first two photographs. So does the position of the mug. We want an image representation that ignores the change in lighting but preserves the difference between a mug on the plate and a mug in the gripper.
  </p>
  <p>
    We train an encoder to assign each image a discrete code. Given the current code and the action ID, a forward model predicts the next code. We also train an inverse model to infer the action from the two codes. If the encoder gave every image the same code, the forward prediction would be easy, but the inverse model would have no way to tell actions apart.
  </p>
  <figure class="project-figure">
    <img src="{{ '/assets/projects/strips-wm/method.webp' | relative_url }}" alt="A student encoder and a moving-average teacher produce codes for the forward and inverse dynamics models." loading="lazy" data-zoomable>
    <figcaption>Finite scalar quantization (FSQ) turns the encoder output into a discrete code. A moving average of the student encoder provides the target for the next image.</figcaption>
  </figure>
  <p>
    Each distinct code becomes a node in a task graph. Each recorded action draws an edge from the code before the action to the code after it.
  </p>
</section>

<section aria-labelledby="operators-heading">
  <h2 id="operators-heading">What missing edges tell us</h2>
  <p>
    Suppose we’ve seen the robot pick up the mug from the plate a hundred times. A rule that allows that action <em>everywhere</em> would fit all hundred examples. It would also let the planner pick up the same mug twice in a row.
  </p>
  <p>
    At each node with at least one outgoing edge, we look for actions we never saw the robot take there. A missing action is evidence that the robot can’t take it in that state. We allow exceptions because the robot may simply never have tried it.
  </p>
  <p>
    We use a constraint solver (CP-SAT) to assign each node a set of binary facts, or <em>predicates</em>. For each action ID, it learns a STRIPS operator. Its <em>preconditions</em> say which facts must be true or false before the action. Its <em>effects</em> say which facts to add or delete. All other facts keep their values.
  </p>
  <p>
    The solver first tries to reproduce every recorded transition, then to rule out as many missing actions as possible. It breaks ties by preferring fewer effects and then fewer preconditions.
  </p>
  <p>
    We tried ignoring missing edges in both versions of our DinnerTable task, one with simulated images and one with real photographs. In each case the solver assigned just two distinct predicate states to the entire graph. Planning success fell to <strong>0%</strong> in both.
  </p>
</section>

<section aria-labelledby="abstraction-heading">
  <h2 id="abstraction-heading">From 111 visual nodes to 71 planning states</h2>
  <p>
    In DinnerTable, five objects can move among seven locations. Our real photographs cover 71 task states, yet the encoder produced 111 nodes. Two views of the same arrangement could end up at different nodes, each with only some of the actions we had recorded for that arrangement.
  </p>
  <figure class="project-figure">
    <img src="{{ '/assets/projects/strips-wm/learned-task-graphs.webp' | relative_url }}" alt="The 16-node BlocksWorld graph alongside the 71-state reference graph and 111-node visual graph for DinnerTable Real." loading="lazy" data-zoomable>
    <figcaption>In BlocksWorld (left), three identical blocks can stack in three regions. The learned graph matches the reference graph. For DinnerTable Real, the learned graph (right) splits several states in the reference graph (center).</figcaption>
  </figure>
  <div class="graph-comparison">
    <div>
      <p>
        The solver can give several nodes the same predicate values. In DinnerTable Real, it mapped the 111 nodes back to 71 distinct predicate states while reproducing every observed transition.
      </p>
      <p>
        Searching the recorded edges directly solved <strong>93.5%</strong> of the planning queries. Searching with the learned operators solved <strong>100%</strong>.
      </p>
    </div>
    <figure class="project-figure">
      <img src="{{ '/assets/projects/strips-wm/task-graph-comparison.webp' | relative_url }}" alt="DinnerTable Real planning success for STRIPS-WM and breadth-first search on the learned task graph." loading="lazy" data-zoomable>
    </figure>
  </div>
  <details>
    <summary>Data and learned states across all three domains</summary>
    <div class="project-table-wrap">
      <table class="project-table" aria-label="Data and learned model statistics">
        <thead>
          <tr><th scope="col">Domain</th><th scope="col">Blocks<wbr>World</th><th scope="col">Dinner<wbr>Table</th><th scope="col">Dinner<wbr>Table Real</th></tr>
        </thead>
        <tbody>
          <tr><th scope="row">Actions</th><td>18</td><td>70</td><td>64</td></tr>
          <tr><th scope="row">Transitions</th><td>5,000</td><td>12,000</td><td>3,000</td></tr>
          <tr><th scope="row">Reference states</th><td>16</td><td>101</td><td>71</td></tr>
          <tr><th scope="row">Graph nodes</th><td>16</td><td>101</td><td>111</td></tr>
          <tr><th scope="row">Predicate states</th><td>16</td><td>101</td><td>71</td></tr>
          <tr><th scope="row">Predicates</th><td>9</td><td>35</td><td>35</td></tr>
          <tr><th scope="row">Transition slack</th><td>0</td><td>0</td><td>0</td></tr>
          <tr><th scope="row">Applicability slack</th><td>0</td><td>9</td><td>13</td></tr>
        </tbody>
      </table>
    </div>
    <p>All three models reproduce every recorded transition. Applicability slack counts unobserved node–action pairs that the learned rules still allow. Some of those actions may be valid.</p>
  </details>
</section>

<section aria-labelledby="planning-heading">
  <h2 id="planning-heading">Planning from two photographs</h2>
  <p>
    We use the solver’s assignments to train an image classifier. It predicts the predicates for the start and goal images. Breadth-first search then finds a shortest sequence of actions in the learned model, if one exists.
  </p>
  <p>
    To check each plan independently, we follow its actions in a reference graph built by hand from the collected data. A query succeeds only if the plan reaches the correct goal in that graph.
  </p>
  <figure class="project-figure">
    <img src="{{ '/assets/projects/strips-wm/planning-success.webp' | relative_url }}" alt="Planning success by shortest-path length for STRIPS-WM, WM-Rollout, WM-BFS, LSR and LatPlan across three domains." loading="lazy" data-zoomable>
    <figcaption>Each point summarizes 200 start–goal queries. The horizontal axis gives the length of the shortest path in the reference graph.</figcaption>
  </figure>
  <p>
    STRIPS-WM solved every query in BlocksWorld and DinnerTable Real at every horizon we tested. The latent roadmap (LSR) also solved BlocksWorld, but struggled with longer plans in both DinnerTable settings. In simulated DinnerTable, even STRIPS-WM lost accuracy on longer plans despite reproducing every training transition.
  </p>
</section>

<section aria-labelledby="example-heading">
  <h2 id="example-heading">Why does a four-action task take 20 actions?</h2>
  <p>
    The robot starts with a peach in hand. It could put the peach down, pick up the soup can, place it in its goal position, and pick up the mug. So why does the plan below move the banana four times, only to put it back where it started?
  </p>
  <figure class="project-figure">
    <img src="{{ '/assets/projects/strips-wm/example-plan.webp' | relative_url }}" alt="Twenty pick and place actions on the simulated table, starting with the peach in hand and ending with the mug in hand." loading="lazy" data-zoomable>
    <figcaption>Read left to right, then top to bottom. Slots 1–3 are in the top row of each image, 4–5 in the middle and 6–7 at the bottom. Objects in the gripper are out of view.</figcaption>
  </figure>
  <p>
    We never recorded the arrangement halfway through the shortcut, with the peach in slot 4, the mug still in slot 3 and the soup can in hand. The robot had picked up and placed the can in other arrangements (steps 6 and 17), but the edges through this one were missing. The shortest route in both the learned task graph and the reference graph took 20 actions.
  </p>
</section>

<section aria-labelledby="execution-heading">
  <h2 id="execution-heading">Replanning after a failed grasp</h2>
  <p>
    We also ran the plans on a simulated UR10 in PyBullet. The gripper holds objects by friction, so a grasp can fail or a placement can miss. After each action, we take another image and estimate the new predicate state.
  </p>
  <figure class="project-figure">
    <img src="{{ '/assets/projects/strips-wm/robot-execution.webp' | relative_url }}" alt="Success falls with plan length when a simulated UR10 executes the actions, especially with added noise." loading="lazy" data-zoomable>
    <figcaption>We varied finger friction and introduced up to 25 mm of error in the estimated object pose and up to 15 mm of camera displacement in the noisy condition.</figcaption>
  </figure>
  <p>
    At 20 steps, very few plans succeeded in simulation, even without added noise. Where an object landed after a slip affected whether the robot could try again.
  </p>
  <p>
    If an object lands in the wrong slot but the arrangement is familiar, the robot can replan from the new image. On images of the 101 known states, the classifier was 100% accurate without perturbations and 99.7% accurate with them. An object that lands <em>between</em> slots falls outside that set. In our experiments the robot couldn’t recover from those drops.
  </p>
</section>

<section aria-labelledby="acknowledgments-heading">
  <h2 id="acknowledgments-heading">Acknowledgments</h2>
  <p>This work was supported in part by NSF CRII Grant No. 2451108 and WPI funds.</p>
</section>
