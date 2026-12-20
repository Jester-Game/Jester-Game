# Hi, I'm Sid

I'm a high school student working on AI and robotics. I'm interested in building simulations and machine learning models, and I write up what worked and what didn't.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Jester-Game/ANLS-Microbot-Sim"><img src="https://raw.githubusercontent.com/Jester-Game/ANLS-Microbot-Sim/main/docs/img/benchmark.png" alt="Benchmark of a reinforcement learning controller against a heuristic baseline"></a>
<h3><a href="https://github.com/Jester-Game/ANLS-Microbot-Sim">Reinforcement learning for a microbot swarm</a></h3>
A PPO controller steers 20,000 magnetic agents through a simulated vessel flow. It beats a heuristic baseline by 22% on a 3-seed benchmark while using only a signal a real sensor could measure. GSDSEF 2026, 2nd place.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Jester-Game/ecg-heartage"><img src="https://raw.githubusercontent.com/Jester-Game/ecg-heartage/main/ecg-heartage/results/figures/saliency.png" alt="Saliency maps of a CNN on six ECG recordings"></a>
<h3><a href="https://github.com/Jester-Game/ecg-heartage">Age and sex from one ECG lead</a></h3>
A 133,730-parameter CNN trained on PTB-XL. It matches the published single-lead result on age (r = 0.679) and falls short on sex (AUC 0.765 vs 0.800). A model 17 times larger did no better.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Jester-Game/world-cup-predictor"><img src="https://raw.githubusercontent.com/Jester-Game/world-cup-predictor/main/docs/img/ledger.png" alt="Per-match Brier gap between the model and the betting market"></a>
<h3><a href="https://github.com/Jester-Game/world-cup-predictor">World Cup forecaster</a></h3>
Elo and Dixon-Coles models run live through the 2026 World Cup. Every forecast was committed before kickoff, and over 75 matches it finished level with the betting market.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Jester-Game/Simple-Catastrophic-Memory-Loss-Visualization-for-NNs"><img src="https://raw.githubusercontent.com/Jester-Game/Simple-Catastrophic-Memory-Loss-Visualization-for-NNs/main/results/figures/permuted_accuracy_matrix.png" alt="Accuracy matrix for naive training against EWC"></a>
<h3><a href="https://github.com/Jester-Game/Simple-Catastrophic-Memory-Loss-Visualization-for-NNs">Catastrophic forgetting, from scratch</a></h3>
Backprop, Fisher information and EWC written by hand in NumPy. EWC lifts permuted-digits accuracy from 0.544 to 0.755 and fails completely when the classes change.
</td>
</tr>
</table>

Also working on deep learning for NMR spectroscopy at two magnetic field strengths (private for now).
