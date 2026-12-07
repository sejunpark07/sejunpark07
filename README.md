<div align="center">

# Hi, I'm Sejun Park 👋

**Robot learning × robust control — toward *self-improving physical intelligence***

Researcher @ Agency for Defense Development (ADD), Korea

[![ISA Trans.](https://img.shields.io/badge/ISA%20Trans.-2024-1f6feb)](https://doi.org/10.1016/j.isatra.2024.01.001)
[![IEEE TSMC](https://img.shields.io/badge/IEEE%20TSMC-2024-1f6feb)](https://doi.org/10.1109/TSMC.2024.3388853)
[![IEEE ICCE](https://img.shields.io/badge/IEEE%20ICCE-2023%20Oral-1f6feb)](https://doi.org/10.1109/ICCE56470.2023.10043386)

</div>

I build robots that **learn from data without giving up the guarantees of control theory**: imitation learning for contact-rich manipulation, physics-informed learning of unknown dynamics, and learning MPC that improves with experience while staying provably stable.

**Research interests:** imitation learning · self-improving physical intelligence · safe robot learning · sim-to-real transfer · robust control

---

## 🔬 Featured research

<table>
<tr>
<td width="33%" valign="top" align="center">
<a href="https://github.com/sejunpark07/lstm-imitation-learning-robot-writing"><img src="https://raw.githubusercontent.com/sejunpark07/lstm-imitation-learning-robot-writing/main/assets/writing_experiment.gif" width="100%"></a>
<br><b><a href="https://github.com/sejunpark07/lstm-imitation-learning-robot-writing">Imitation Learning for Robot Writing</a></b>
<br><sub>LSTM learns position <i>and</i> contact force from direct demonstrations; hybrid impedance control on a 7-DOF Franka Panda.</sub>
<br><sub><code>IEEE ICCE 2023 · J. ICROS 2023</code></sub>
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/sejunpark07/state-observer-piml-leader-following"><img src="https://raw.githubusercontent.com/sejunpark07/state-observer-piml-leader-following/main/assets/leader_following_sim.gif" width="100%"></a>
<br><b><a href="https://github.com/sejunpark07/state-observer-piml-leader-following">State Observer-Based PIML</a></b>
<br><sub>Physics-informed network constrained by observer dynamics recovers an unknown leader's velocity for leader-following control.</sub>
<br><sub><code>ISA Transactions 2024 · M.S. thesis</code></sub>
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/sejunpark07/iclmpc-sampled-data-ts-fuzzy"><img src="https://raw.githubusercontent.com/sejunpark07/iclmpc-sampled-data-ts-fuzzy/main/assets/iclmpc_tracking.gif" width="100%"></a>
<br><b><a href="https://github.com/sejunpark07/iclmpc-sampled-data-ts-fuzzy">Iterative Cost-Learning MPC</a></b>
<br><sub>Learning MPC for networked systems: improves every iteration and stays stable under aperiodic sampling.</sub>
<br><sub><code>IEEE TSMC: Systems 2024</code></sub>
</td>
</tr>
</table>

## 🚤 Industry project

<table>
<tr>
<td width="40%" valign="top"><a href="https://github.com/sejunpark07/usv-autonomous-navigation-gcs"><img src="https://raw.githubusercontent.com/sejunpark07/usv-autonomous-navigation-gcs/main/assets/sea_trials.gif" width="100%"></a></td>
<td valign="top">
<b><a href="https://github.com/sejunpark07/usv-autonomous-navigation-gcs">Unmanned Surface Vehicle: Autonomy &amp; Ground Control Software</a></b> · <sub>SonarTech, 2023–2025</sub>
<br><br>LiDAR-based obstacle avoidance on NVIDIA Jetson, MCU motor control, and a ground control station for remote driving, waypoint missions and real-time telemetry. Validated in water-tank tests and sea trials.
<br><br><sub><code>C/C++</code> <code>CUDA</code> <code>Jetson</code> <code>RTK GNSS/INS</code> <code>LiDAR</code></sub>
</td>
</tr>
</table>

---

## 📄 Publications

**Journal**
- **S. Park** and S. Lee, “State Observer-Based Physics-Informed Machine Learning for Leader-Following Tracking Control of Mobile Robot,” *ISA Transactions*, vol. 146, pp. 582–591, 2024. **(IF: 6.6, JCR Top 5%)**
- S. Han, **S. Park**, and S. Lee, “Sampled-Data-Based Iterative Cost-Learning Model Predictive Control for T–S Fuzzy Systems,” *IEEE Trans. Systems, Man, and Cybernetics: Systems*, vol. 54, no. 8, pp. 4701–4712, 2024. **(IF: 8.4, JCR Top 5%)**
- **S. Park**, S. Jo, and S. Lee, “LSTM-Based Imitation Learning of Robot Manipulator Using Impedance Control,” *J. Institute of Control, Robotics and Systems*, vol. 29, no. 2, pp. 107–112, 2023.

**Conference**
- **S. Park**, J. H. Park, and S. Lee, “Direct Demonstration-Based Imitation Learning and Control for Writing Task of Robot Manipulator,” *IEEE ICCE*, Las Vegas, 2023. *(Oral)*
- J. Kim, **S. Park**, J. H. Park, and S. Lee, “Parameter Estimation for LTV Uncertain System Using Physics-Informed Machine Learning,” *NODYCON*, Rome, 2023. *(Oral)*
- J. Park, S. Han, **S. Park**, J. Kim, and S. Lee, “Restored Action Generative Adversarial Imitation Learning from Observation for Robot Manipulator,” *ICCAS*, Busan, 2022.
- **S. Park**, J. Kim, and S. Lee, “Time-Invariant Uncertain Model Estimation Method Using Physics-Informed Machine Learning,” *ISET*, Jeju, 2023.
- **S. Park**, “Design of a State Data Model for a Generic Unmanned Platform Vehicle Controller Based on Open Architecture,” *KIMST Annual Conference*, 2026.

*Reviewer:* ISA Transactions, IEEE Trans. SMC: Systems

---

## 🧭 Experience

| | |
|---|---|
| **Agency for Defense Development (ADD)** · Researcher, Ground Technology Research Institute | 2025.09 – present |
| Mobility control and MPC-based path following for unmanned ground vehicles; co-simulation (MATLAB/Simulink, IPG CarMaker); field testing; DDS-based open-architecture data models | |
| **SonarTech** · Software Engineer | 2023.12 – 2025.09 |
| [Autonomous navigation](https://github.com/sejunpark07/usv-autonomous-navigation-gcs) for an unmanned surface vehicle (LiDAR + Jetson), GCS software, sonar target detection, CUDA-accelerated sonar processing | |
| **Physical Intelligence Lab, Kyungpook National University** · Undergraduate intern → M.S. researcher (advisor: Prof. Sangmoon Lee) | 2021.12 – 2023.12 |

**Education** — M.S. (2024) / B.S. (2022), Electronic & Electrical Engineering, Kyungpook National University (integrated B.S.–M.S. program)

---

## 🛠️ Tools

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?logo=nvidia&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB%2FSimulink-0076A8?logo=mathworks&logoColor=white)
![ROS](https://img.shields.io/badge/ROS-22314E?logo=ros&logoColor=white)
![Jetson](https://img.shields.io/badge/NVIDIA%20Jetson-76B900?logo=nvidia&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)
