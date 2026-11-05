Freight diesel loco for Train Simulator Classic

Implemented:

PBR map conversion for the TSC (RW) engine

Diesel logic — positions, startup, shutdown

Thermal model

Traction characteristics based on real graphs (with verification of their calculation in the simulator)

Traction collection

Traction cut-off due to overheating, currents, control errors

Scripted smoke

"VK" button to reset the red light on the locomotive signal

ALS frequency switching 25/50 Hz

Call sound signals from the locomotive radio station

Advanced bot logic. Coasting or powering up a grade depending on conditions. Corresponding audio and visual accompaniment

Audio:

Two unique sound sets — diesel, startup, shutdown, coasting.
4 horns and whistles.
Rail resonance from joint clicks.
When the window is opened, some sounds become clearer (as on the ChS2. Although, first tested on the TE3).
Joint click sounds (inside and outside), startup and shutdown sounds, coasting sounds (inside and outside) — synthesized from scratch (technology without AI involvement, manual work), due to the lack of source material.
The diesel sound itself is based on recordings by Boris proton2, but is their deep restoration.


Credits:

Script:
General diesel algorithm, traction, thermal model, sectionalization — hellishfire (edwardtheiron)

Digitization, interpolation and extrapolation of traction graphs used in the script; development of smoke logic for positions and startup, variation thereof for different numbers and sound sets; bot logic — IntegralF

Brake implementation, safety systems, testing and successful experiments with the simulation file configuration — byStoune

Audio:
Search, cutting, processing of samples, creation of sound configs and adjustment of the script part for the needs of the audio framework — IntegralF

Model:
External model and cab — Boris proton2

Initial assembly of the external model and cab into a single whole — alexei999



By DepoT Team
