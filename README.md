<img src="img/banner.png" alt="Crosscurrents: where mechanics meets biology">

These are my projects in mechanical engineering, biology and computing. Each one asks a question, answers it with a model or a design, and says where the answer stops being true.

## Body and lab

<table>
<tr>
<td width="46%"><a href="https://hemavardhanjuvvi.github.io/GaitLoop/"><img src="img/gaitloop.png" alt="GaitLoop: a walking leg wearing an ankle exoskeleton"></a></td>
<td><b>What does an exoskeleton do when something breaks?</b><br><br>The real firmware of OpenExo, unmodified, controls a simulated leg. It showed a clock overflow that stops the control loop after 71.6 minutes. <a href="https://github.com/naubiomech/OpenExo/issues/29">Reported</a>, not yet tried on a real board. A shorted foot sensor would hold the wearer's toes 44° too far down mid-step.<br><br><a href="https://hemavardhanjuvvi.github.io/GaitLoop/"><b>Watch it</b></a> · <a href="https://github.com/hemavardhanjuvvi/GaitLoop">Code</a></td>
</tr>
<tr>
<td><a href="https://hemavardhanjuvvi.github.io/OsteoGrid/"><img src="img/osteogrid.png" alt="OsteoGrid: a block of simulated bone in 3D"></a></td>
<td><b>How does bone find its shape?</b><br><br>Idle bone disappears and strained bone grows. When the load turns by 45°, the bone follows. On a CT scan of real human bone, its stiffness agrees with the established program CalculiX to better than 0.01 %.<br><br><a href="https://hemavardhanjuvvi.github.io/OsteoGrid/"><b>Turn it in 3D</b></a> · <a href="https://github.com/hemavardhanjuvvi/OsteoGrid">Code</a></td>
</tr>
<tr>
<td><a href="https://hemavardhanjuvvi.github.io/PlateTwin/"><img src="img/platetwin.png" alt="PlateTwin: a plate map with the error growing from left to right"></a></td>
<td><b>How wrong is a perfect-looking plate?</b><br><br>Runs a pipetting robot's own protocol on thousands of slightly different plates. Using a different channel for each dilution step cuts the last well's error from 8.1 % to 3.3 %. A dye test of your own robot sets the error model.<br><br><a href="https://hemavardhanjuvvi.github.io/PlateTwin/"><b>Pipette a plate</b></a> · <a href="https://github.com/hemavardhanjuvvi/PlateTwin">Code</a></td>
</tr>
<tr>
<td><a href="https://github.com/hemavardhanjuvvi/probemux"><img src="img/probemux.png" alt="ProbeMux: capture against probe length, for a matched and a mismatched target"></a></td>
<td><b>Why can't a long probe tell two microRNAs apart?</b><br><br>In this model a full-length probe captures a close relative as completely as its target. Only probes of about 11 to 13 bases separate them. The model does not reproduce published PNA sensor data, and the README shows where it breaks.<br><br><a href="https://github.com/hemavardhanjuvvi/probemux"><b>Code</b></a></td>
</tr>
</table>

## Road and air

<table>
<tr>
<td width="46%"><a href="https://hemavardhan.itch.io/grand-traffic-auto-bengaluru"><img src="img/navigator.png" alt="Unmarked Road Navigator: a car driving itself along MG Road in Bengaluru"></a></td>
<td><b>Can a car drive where there are no lanes?</b><br><br>It looks for free space and weighs several guesses about what each auto, cow or person will do next. On 200 simulated roads that gave 6 close calls against 18 for a planner with one guess, but it drove slower. Also a 3D game on real Bengaluru streets. Simulation and recorded video only.<br><br><a href="https://hemavardhan.itch.io/grand-traffic-auto-bengaluru"><b>Play it</b></a> · <a href="https://hemavardhanjuvvi.github.io/unmarked-road-navigator-bengaluru/game/">Lighter version</a> · <a href="https://github.com/hemavardhanjuvvi/unmarked-road-navigator-bengaluru">Code</a></td>
</tr>
<tr>
<td><a href="https://hemavardhanjuvvi.github.io/f16-class-larger-wing/portfolio/"><img src="img/f16-wing.png" alt="An F-16-class jet with a larger wing, modelled in SOLIDWORKS"></a></td>
<td><b>What does a 25% larger wing buy a jet?</b><br><br>About 4% faster sustained turns and 6% more range, for 7% more empty weight. Below Mach 1 the autopilot cuts peak wing bending in a standard gust by 15 to 19%. Flight simulation, CFD, structure and SOLIDWORKS CAD from public data. An unarmed design study, not cleared to build or fly.<br><br><a href="https://hemavardhanjuvvi.github.io/f16-class-larger-wing/portfolio/"><b>See the results</b></a> · <a href="https://github.com/hemavardhanjuvvi/f16-class-larger-wing">Code and CAD</a></td>
</tr>
<tr>
<td><a href="https://github.com/hemavardhanjuvvi/Apex-V6"><img src="img/apex-v6.png" alt="Apex-V6: a turbocharged V6 engine modelled in SOLIDWORKS"></a></td>
<td><b>Does the crank really turn?</b><br><br>A 1.6 L turbocharged V6 in SOLIDWORKS, 82 components. Turn the flywheel and the pistons and camshafts follow.<br><br><a href="https://github.com/hemavardhanjuvvi/Apex-V6"><b>See it move, with CAD files</b></a></td>
</tr>
</table>

## Heat and cold

<table>
<tr>
<td width="46%"><a href="https://hemavardhanjuvvi.github.io/BrazeCore/"><img src="img/brazecore.png" alt="BrazeCore: a compact plate-fin heat exchanger in SOLIDWORKS"></a></td>
<td><b>Can 5 kW leave through a box 9 cm deep?</b><br><br>A plate-fin heat exchanger, from problem statement through thermal sizing and strength checks to a full SOLIDWORKS assembly and seven drawings. A closer model found that narrow ports overfed two layers, so the ports were widened. Calculated, not built.<br><br><a href="https://hemavardhanjuvvi.github.io/BrazeCore/"><b>Take it apart</b></a> · <a href="https://github.com/hemavardhanjuvvi/BrazeCore">Code and CAD</a></td>
</tr>
<tr>
<td><a href="https://hemavardhanjuvvi.github.io/SteamDrop/"><img src="img/steamdrop.png" alt="SteamDrop: water drops of many sizes on a cold wall"></a></td>
<td><b>Does the textbook count drops correctly?</b><br><br>Steam condenses on a wall and every drop is followed. The classical theory promises 33 to 45 % more heat than this simulation finds, because it counts too many small drops. In a real condenser tube, even perfect drops add at most about half.<br><br><a href="https://hemavardhanjuvvi.github.io/SteamDrop/"><b>Run the wall</b></a> · <a href="https://github.com/hemavardhanjuvvi/SteamDrop">Code</a></td>
</tr>
<tr>
<td><a href="https://hemavardhanjuvvi.github.io/Frostline/"><img src="img/frostline.png" alt="Frostline: 300 dots, one for each vaccine carrier"></a></td>
<td><b>Can ice ruin a vaccine on a hot day?</b><br><br>300 plausible vaccine carriers, recalculated as you move a slider. With packs straight from the freezer, most of them get cold enough to freeze a vial. About 150 g of water between ice and vials prevents it. A research model, not guidance.<br><br><a href="https://hemavardhanjuvvi.github.io/Frostline/"><b>Move the slider</b></a> · <a href="https://github.com/hemavardhanjuvvi/Frostline">Code</a></td>
</tr>
</table>

## Sky and signal

<table>
<tr>
<td width="46%"><a href="https://hemavardhanjuvvi.github.io/OrbitHop/"><img src="img/orbithop.png" alt="OrbitHop: satellites over India with a laser path between two cities"></a></td>
<td><b>Can a satellite link in India survive the monsoon?</b><br><br>Every satellite of a Starlink or Kuiper shell, routed through failed gateways, rain and laser links between satellites. An average year of rain costs a terminal in Kochi four times the hours it costs one in Pune.<br><br><a href="https://hemavardhanjuvvi.github.io/OrbitHop/"><b>Spin the globe</b></a> · <a href="https://github.com/hemavardhanjuvvi/OrbitHop">Code</a></td>
</tr>
<tr>
<td><a href="https://hemavardhanjuvvi.github.io/SignalTriage/"><img src="img/signaltriage.png" alt="SignalTriage: a timeline of messages sent after an outage"></a></td>
<td><b>Which message goes first when the link returns?</b><br><br>A village gateway comes back after an outage with flood warnings, SOS messages and farm data all waiting. Planning ahead beats fixed rules even when half the link forecast is wrong. A training simulator only.<br><br><a href="https://hemavardhanjuvvi.github.io/SignalTriage/"><b>Run a drill</b></a> · <a href="https://github.com/hemavardhanjuvvi/SignalTriage">Code</a></td>
</tr>
</table>

## Merged into other projects

| Project | What I fixed |
|---|---|
| [pyomeca #150](https://github.com/pyomeca/pyomeca/pull/150) | The yxz and zyzz joint angle sequences now give correct angles, and unsupported ones raise an error |
| [AeroSandbox #202](https://github.com/peterdsharpe/AeroSandbox/pull/202) | Corrected the wing leading edge mass estimate for human-powered aircraft |
| [TESPy #1173](https://github.com/oemof/tespy/pull/1173) | Corrected the friction factor equations in the docs |
| [svMultiPhysics #898](https://github.com/SimVascular/svMultiPhysics/pull/898) | The tool that compares solver histories no longer accepts malformed rows |
| [gym-pybullet-drones #338](https://github.com/learnsyslab/gym-pybullet-drones/pull/338) | Removed a plotting option that changed logged motor data |

---

Hemavardhan Juvvi, B.E. Mechanical Engineering and M.Sc. Biological Sciences, BITS Pilani
