📖 About the Project
This project is an infinite, non-interactive 3D animated wallpaper based on the classic Pac-Man, built entirely in the browser using JavaScript and Three.js.

Designed to be a visually captivating live background, this repository serves as a laboratory for WebGL aesthetics and AI Prompt Engineering. The core codebase was generated through pair-programming with AI assistants (Claude and Gemini). My role was to act as the project director and tech lead: defining the "neon/cyberpunk" visual aesthetic, debugging complex visual glitches (like broken planar reflections and transparency layers), iterating on prompts, and orchestrating the final ambient logic.

🧠 Rendering Concepts Explored
To create a smooth, lightweight animated wallpaper, several rendering tricks were implemented to optimize performance:

Planar Reflections (Fake Mirrors): Instead of calculating heavy real-time light reflections, this project uses a classic PS1/N64 era trick. Cloned models are inverted (scale.y = -1) and placed directly beneath a translucent "glass" floor, creating a perfect and highly optimized reflection illusion without tanking the frame rate.

Sine Wave Floating: Using trigonometric functions (Math.sin()) within the animation loop to create organic, continuous hovering effects for the characters and items, bringing the diorama to life.

Distance-Based Pathing: Characters move along a predefined mathematical track using linear interpolation, creating a perfect, infinite loop ideal for a live wallpaper setup.

🛠️ Tech Stack
JavaScript (ES6+)

Three.js (WebGL 3D Engine)

GLTFLoader (For handling 3D models)

Generative AI (Claude 3.5 & Gemini 1.5 Pro for code generation)

🚀 How to Run
Clone this repository.

Serve the directory using a local web server (e.g., VSCode Live Server or Python's http.server). Browsers block local 3D model loading via the file:// protocol due to CORS policies.

Open index.html in your browser and enjoy the loop!
