# Speed vs. Comfort: Treatment Planning with Markov Decision Processes

A fictional illness ("Twizzleflu") progresses through disease states, and each treatment changes the transition probabilities. **Should a treatment plan minimize total discomfort, or get the patient well fastest, and how different are those plans?**

📓 [Notebook](mdp_treatment_planner.ipynb)

## Approach
- Modeled the illness as an **MDP** from given transition and reward tables
- Evaluated a **do-nothing baseline** with iterative policy evaluation
- Found the **minimum-discomfort policy** with value iteration (converged in 74 iterations)
- **Redesigned the reward function** (−1 per sick day) to find the **minimum-duration policy**, then computed expected sick days
- **Compared the two policies** state by state on expected discomfort

## Insight
The fastest-recovery plan isn't the most comfortable one. Changing the objective in the reward function produces a different treatment plan, which is the core trade-off in designing any decision system.

**Skills:** MDPs · value iteration · policy evaluation · reward design

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
