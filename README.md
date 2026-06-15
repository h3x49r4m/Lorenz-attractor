# 🌌 Lorenz Attractor Visualization

A modern, interactive web visualization of the Lorenz Attractor, a foundational system in chaos theory. This application uses Three.js to render the complex, butterfly-shaped path of the strange attractor in 3D space, accompanied by customizable control panels.

## 🔬 Understanding the Lorenz System

The Lorenz Attractor is a set of three differential equations developed by Edward Lorenz. It models atmospheric convection and is famous for demonstrating the concept of **deterministic chaos**, where small changes in the initial conditions lead to large, unpredictable divergences over time.

The system is defined by:

$$
\begin{cases} 
\displaystyle \frac{dx}{dt} = \sigma (y - x) \\[12pt]
\displaystyle \frac{dy}{dt} = x (\rho - z) - y \\[12pt]
\displaystyle \frac{dz}{dt} = xy - \beta z
\end{cases}
$$

### Parameters
The behavior of the system is dictated by three key Prandtl numbers:
*   $\sigma$: The ratio of the background convection coefficient to the temperature gradient.
*   $\rho$: The Rayleigh number (controls instability).
*   $\beta$: The parameter representing the temperature variation in the vertical direction.

The default values used for the canonical chaotic regime are $\sigma = 10$, $\rho = 28$, and $\beta = 8/3$.

## ✨ Features & Interactivity

### Live 3D Simulation
The core of the application is a beautiful, dynamic 3D rendering of the attractor's trajectory.

*   **Interactive Viewing:** Use your mouse to drag and rotate the view, and scroll to zoom in and out.
*   **Real-time Flow:** The particle stream updates in real-time, showing the rate of flow and the current position (marked by the pulsating sphere).

### Control Panel 🎛️
The panel allows deep experimentation with the system's parameters:

*   **Parameter Adjustment:** Sliders control $\sigma$, $\rho$, and $\beta$. Changing these values instantly updates the simulation and automatically resets the trail to visualize the new dynamics.
*   **Speed Control:** Adjust the simulation speed factor.
*   **Trail Length:** Control the maximum length of the plotted trajectory.
*   **Controls:** Buttons are available to **Reset Camera** to the default god’s-eye view, or **Restart Trail** from a new random initial point.

### Aesthetic Details
*   **Typography:** Uses a modern combination of Inter and JetBrains Mono for a clean, scientific look.
*   **Visual Polish:** Features a subtle background starfield and glowing axis markers, enhancing the scientific mood.

## 🚀 Getting Started

**(Note: Since the provided `index.html` is a complete client-side application, the setup steps assume a standard Three.js environment.)**

1.  **Prerequisites:** Node.js and npm installed.
2.  **Dependencies:** This project relies on Three.js.
3.  **Execution:**
    *   [Insert build/run commands here, e.g., `npm run dev` or simply open `index.html`].

## 📄 Structure

*   `index.html`: Contains the entire visualization logic, including the HTML structure, CSS styling, and JavaScript/Three.js implementation.
*   **CSS:** Responsible for the modern, dark, semi-transparent aesthetic (glassmorphism/frosted glass effect).
*   **JavaScript (Three.js):** Handles the complex physics simulation (RK4 integration) and the rendering loop.

## 🛠️ Contributing

Feel free to fork this repository and contribution! Suggestions for new physics models or graphical embellishments are welcome.
