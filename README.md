#Mechanical Design Report

### 1. Chassis
* Material: Lightweight and durable Aluminum box frame.
* Mass Distribution: Heavy parts (battery & controller) are placed in the absolute center to maintain balance around the Center of Gravity.

### 2. Leg Kinematics & Degrees of Freedom (DOF)
* Configuration: Quadrupedal (4 legs). Each leg has two links (Thigh and Shank) with revolute joints.
* Joints per leg: 
  * Hip Joint: Forward/backward movement (Pitch).
  * Knee Joint: Extension/flexion for limb clearance (Pitch).
* Total DOF: 2 joints × 4 legs = 8 Degrees of Freedom (8 DOF).

### 3. Actuator Selection
* Type: High-torque Metal Gear Servo Motors for all 8 joints.
* (They provide precise position control, high torque at low speeds, and easy interfacing with the controller)

### 4. Joint Torque Calculation
*Worst-case scenario (fully extended leg supporting the weight on 2 legs during a gait step):*
* Mass ($m$): $1 \text{ kg}$ per leg
* Link Length ($L$): $0.15 \text{ m}$
* Gravity ($g$): $9.81 \text{ m/s}^2$

$$\text{Force } (F) = m \times g = 1 \times 9.81 = 9.81 \text{ N}$$
$$\text{Torque } (T) = F \times L = 9.81 \times 0.15 = 1.47 \text{ N}\cdot\text{m}$$

* Conclusion: Selected servos must provide at least $1.5 \text{ N}\cdot\text{m}$ (around $15 \text{ kg}\cdot\text{cm}$) of torque.

### 5. Postural Stability & Center of Gravity (CoG)
* CoG Location: Located exactly at the geometric center of the body (the red point on the sketch).
* This keeps the CoG projection inside the "Support Polygon" formed by the feet on the ground
  preventing the robot from tipping over

### 6. Locomotion Strategy
* Static Crawl Gait: The robot moves one leg at a time, while the other 3 legs stay on the ground to form a stable tripod structure. This ensures full static balance without complex algorithms.

### 7. Functional Design of Secondary Elements
* Vision System (Eyes): Embedded inside recessed cavities in the head to shield the cameras from impact during a fall.
* Acoustic Assembly (Ears): Built with flexible joints to absorb shocks and protect sound sensors.
* Mechanical Tail: Acts as a dynamic counterweight. It moves in the opposite direction during turns to counteract inertia and prevent rolling over.

### 8. Failures & Mitigations
1. Slippage on Smooth Surfaces: Fixed by adding high-friction Rubber pads to the bottom of the feet.
2. Actuator Overheating (Standing Idle): Fixed by programming the legs to align vertically into a Mechanical Singularity, shifting the load onto the aluminum frame instead of consuming motor current.
