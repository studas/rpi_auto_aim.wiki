### Control System

The **Auto-Aiming System** employs a discrete PID (Proportional-Integral-Derivative) controller implemented on the ESP32 microcontroller to achieve precise and dynamic control of the pan-tilt mechanism. The PID controller is responsible for calculating servo adjustments based on the error between the target's position (centroid) and the center of the camera's field of view.

#### Core Functionality

The core of the PID control is encapsulated in the method `calculateControl`, which computes the control output using the following principles:

1. **Proportional Control (P)**: Directly proportional to the error, providing immediate correction.  
   \[
   u_p = k_p \cdot \text{error}
   \]

2. **Integral Control (I)**: Accumulates past errors to address steady-state offset.  
   \[
   u_i = \text{prev\_ui} + k_p \cdot k_i \cdot \text{prev\_error}
   \]

3. **Derivative Control (D)**: Predicts future trends by considering the rate of change in error.  
   \[
   u_d = k_p \cdot k_d \cdot (\text{error} - \text{prev\_error})
   \]

4. **Scaled Output (S)**: A scaling factor \( k_s \) adjusts the overall control output.  
   \[
   u = k_s \cdot (u_p + u_i + u_d)
   \]

The combined output is then used to adjust the servo positions, minimizing the error in subsequent iterations.

#### Controller Code Walkthrough

Below is a detailed explanation of the key components of the PID controller:

- **`calculateControl`**:  
  This function receives the current error as input, computes the proportional, integral, and derivative terms, and scales the total output before returning it to the servo control logic. The state variables `prev_error` and `prev_ui` are updated for the next iteration.

- **`reset`**:  
  Resets the internal state of the controller, clearing accumulated integral values and the last error. This is particularly useful when initializing the system or recovering from disturbances.

- **Parameter Update Functions**:  
  - `updateKp(double kp)`  
  - `updateKi(double ki)`  
  - `updateKd(double kd)`  
  - `updateKs(double ks)`  
  These functions allow runtime adjustment of the PID gains and the scaling factor, providing flexibility to fine-tune the control system for optimal performance.

#### Implementation Highlights

The PID controller's modular design ensures that it is reusable and easily configurable. It logs all updates and resets using the ESP-IDF logging library, ensuring traceability during debugging and testing. Each parameter can be adjusted dynamically, allowing real-time experimentation without recompilation.

#### Control Workflow

1. The Raspberry Pi calculates the positional error based on the target's centroid.
2. The error is transmitted to the ESP32 via I2C.
3. The ESP32’s PID controller processes the error to compute servo adjustments.
4. The servos move the pan-tilt mechanism, aiming the camera to center the target.

By leveraging the PID controller, the system achieves smooth and responsive movements, maintaining consistent tracking accuracy even under dynamic conditions.