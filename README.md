<img src="img/banner.png" alt="Crosscurrents: where mechanics meets biology">

These are my projects in mechanical engineering, biology and computing. Each one asks a question, answers it with a model or a design, and says where the answer stops being true.

## Body and lab

<table>
<tr>
<td width="46%"><a href="https://hemu171.github.io/Gati/"><img src="img/gati.png" alt="Gati: a walking leg wearing an ankle exoskeleton"></a></td>
<td><b>What does an exoskeleton do when something breaks?</b><br><br>The real firmware of OpenExo, unmodified, controls a simulated leg. It showed a clock overflow that stops the control loop after 71.6 minutes. <a href="https://github.com/naubiomech/OpenExo/issues/29">Reported</a>, not yet tried on a real board.<br><br><a href="https://hemu171.github.io/Gati/"><b>Watch it</b></a> · <a href="https://github.com/hemu171/Gati">Code</a></td>
</tr>
<tr>
<td><a href="https://hemu171.github.io/Asthi/"><img src="img/asthi.png" alt="Asthi: a block of simulated bone in 3D"></a></td>
<td><b>How does bone find its shape?</b><br><br>Idle bone disappears and strained bone grows. When the load turns by 45°, the bone follows. The solver handles two million voxels in under 1 GB.<br><br><a href="https://hemu171.github.io/Asthi/"><b>Turn it in 3D</b></a> · <a href="https://github.com/hemu171/Asthi">Code</a></td>
</tr>
<tr>
<td><a href="https://hemu171.github.io/Bindu/"><img src="img/bindu.png" alt="Bindu: a plate map with the error growing from left to right"></a></td>
<td><b>How wrong is a perfect-looking plate?</b><br><br>Runs a pipetting robot's own protocol on thousands of slightly different plates. Using a different channel for each dilution step cuts the last well's error from 8.1 % to 3.3 %.<br><br><a href="https://hemu171.github.io/Bindu/"><b>Pipette a plate</b></a> · <a href="https://github.com/hemu171/Bindu">Code</a></td>
</tr>
</table>

## Heat and cold

<table>
<tr>
<td width="46%"><a href="https://github.com/hemu171/Ushma"><img src="img/ushma.png" alt="Ushma: a compact plate-fin heat exchanger in SOLIDWORKS"></a></td>
<td><b>Can 5 kW leave through a box 9 cm deep?</b><br><br>A plate-fin heat exchanger, from problem statement through thermal sizing and strength checks to a full SOLIDWORKS assembly and seven drawings. Calculated, not built.<br><br><a href="https://github.com/hemu171/Ushma"><b>See the design</b></a></td>
</tr>
<tr>
<td><a href="https://hemu171.github.io/Tushar/"><img src="img/tushar.png" alt="Tushar: water drops of many sizes on a cold wall"></a></td>
<td><b>Does the textbook count drops correctly?</b><br><br>Steam condenses on a wall and every drop is followed. The classical theory promises 33 to 45 % more heat than this simulation finds, because it counts too many small drops.<br><br><a href="https://hemu171.github.io/Tushar/"><b>Run the wall</b></a> · <a href="https://github.com/hemu171/Tushar">Code</a></td>
</tr>
<tr>
<td><a href="https://hemu171.github.io/Himank/"><img src="img/himank.png" alt="Himank: 300 dots, one for each vaccine carrier"></a></td>
<td><b>Can ice ruin a vaccine on a hot day?</b><br><br>300 plausible vaccine carriers, recalculated as you move a slider. With packs straight from the freezer, most of them get cold enough to freeze a vial. A research model, not guidance.<br><br><a href="https://hemu171.github.io/Himank/"><b>Move the slider</b></a> · <a href="https://github.com/hemu171/Himank">Code</a></td>
</tr>
</table>

## Sky and signal

<table>
<tr>
<td width="46%"><a href="https://hemu171.github.io/Vyom/"><img src="img/vyom.png" alt="Vyom: satellites over India with a laser path between two cities"></a></td>
<td><b>Can a satellite link in India survive the monsoon?</b><br><br>Every satellite of a Starlink or Kuiper shell, routed through failed gateways, rain and laser links between satellites.<br><br><a href="https://hemu171.github.io/Vyom/"><b>Spin the globe</b></a> · <a href="https://github.com/hemu171/Vyom">Code</a></td>
</tr>
<tr>
<td><a href="https://hemu171.github.io/Kavach/"><img src="img/kavach.png" alt="Kavach: a timeline of messages sent after an outage"></a></td>
<td><b>Which message goes first when the link returns?</b><br><br>A village gateway comes back after an outage with flood warnings, SOS messages and farm data all waiting. A training simulator only.<br><br><a href="https://hemu171.github.io/Kavach/"><b>Run a drill</b></a> · <a href="https://github.com/hemu171/Kavach">Code</a></td>
</tr>
</table>

## Merged into other projects

| Project | What I fixed |
|---|---|
| [svMultiPhysics #898](https://github.com/SimVascular/svMultiPhysics/pull/898) | The tool that compares solver histories no longer accepts malformed rows |
| [gym-pybullet-drones #338](https://github.com/learnsyslab/gym-pybullet-drones/pull/338) | Removed a plotting option that changed logged motor data |

---

Hemavardhan Juvvi, B.E. Mechanical Engineering and M.Sc. Biological Sciences, BITS Pilani
