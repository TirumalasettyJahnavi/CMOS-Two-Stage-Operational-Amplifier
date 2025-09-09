# CMOS-Two-Stage-Operational-Amplifier
This project implements a two-stage CMOS operational amplifier (op-amp) designed in Cadence Virtuoso. The op-amp is built using current mirror biasing and active loads to achieve high gain and stability.
🔹 Circuit Description

1. Input Stage – Differential Amplifier
The op-amp begins with a differential NMOS pair.
The sources are connected to a tail current source that sets a constant bias current.
This stage converts input voltage difference into current variations.

2. Active Load (Current Mirror)
A PMOS current mirror acts as the load for the differential pair.
This improves gain and converts the differential current into a single-ended signal.

3. Second Gain Stage
The signal is further amplified by another transistor stage.
This provides higher gain needed for op-amp applications.

4. Frequency Compensation
A Miller compensation capacitor (Cc) is connected between the gain stage and the output.
This ensures stability and avoids oscillations.

5. Biasing Network
A current mirror biasing circuit generates reference currents for all stages.
This guarantees proper operation independent of variations in supply.

6. Output Stage
The final stage drives the output node Vo.
It ensures the op-amp can deliver current to the load.
🧠 My Learnings

I completed this during my MeitY C2S Internship on VLSI Design at VR Siddhartha Engineering College, and I also had exposure to tools like Cadance Virtuoso.
