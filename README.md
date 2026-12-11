<div align="center">

# 🚀 Model-Rocket

**A model rocket flight simulator in MATLAB App Designer: enter the rocket and motor, get the flight.**

![MATLAB](https://img.shields.io/badge/MATLAB-R2020b%2B-0076A8?logo=mathworks&logoColor=white)
![App Designer](https://img.shields.io/badge/GUI-App_Designer-e67e22)
![Model](https://img.shields.io/badge/model-1D_point_mass-6f42c1)
![Team](https://img.shields.io/badge/built_for-S%C4%B0MURG_Rocket_Team-d6336c)
![License](https://img.shields.io/badge/license-Apache_2.0-blue)

</div>

```mermaid
flowchart LR
    IN["Inputs<br/>mass · diameter · Cd<br/>thrust curve or average thrust"] --> F["Forces at t<br/>thrust − drag − gravity"]
    F --> I["Integrate<br/>a → v → h<br/>small time steps"]
    I -->|next step| F
    I --> OUT["Outputs<br/>h(t) · v(t) · a(t)<br/>apogee · flight time"]
```


A basic model rocket flight simulator built in MATLAB, using App Designer for the GUI. You enter rocket and motor parameters and it calculates the flight (thrust, drag, gravity) and plots altitude, velocity and acceleration over time.

## What it does

- Simple GUI made in App Designer, no need to touch code to run a simulation
- Takes inputs like rocket mass, diameter, drag coefficient (Cd)
- Uses either a motor thrust curve or an average thrust value
- Plots altitude/velocity/acceleration vs time
- Gives estimated apogee and total flight time

## Physics model

The rocket is treated as a 1D point mass. Forces considered:

- Thrust, from the motor curve or average thrust input
- Drag: F_d = 0.5 * rho * v^2 * Cd * A
- Gravity (g = 9.81 m/s^2, constant)

$$
m\,\frac{dv}{dt} = T(t) - \tfrac{1}{2}\,\rho\,v\,|v|\,C_d\,A - m\,g,
\qquad \frac{dh}{dt} = v
$$

The equations of motion are solved with numerical integration over small time steps (Euler / ode45).

## Requirements

- MATLAB R2020b or newer
- App Designer (comes bundled with MATLAB)
- No extra toolboxes needed unless noted otherwise in the code

## How to run

1. Clone or download this repo.
2. Open the folder in MATLAB.
3. Open the `.mlapp` file, it launches in App Designer.
4. Fill in rocket/motor parameters in the GUI.
5. Hit the simulate button.
6. Check the plots and the apogee/flight time output.

## Why this exists

Made for quick pre-design estimates of model rocket performance before committing to a motor or airframe geometry, mainly for use within SİMURG Roket Takımı. Not validated against real flight data, so treat numbers as rough estimates, not certainties.

## License

Apache License 2.0, see [LICENSE](LICENSE).
