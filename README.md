# CS 330 Portfolio

## Final Project: Interactive Computer Desk Scene

My final project is an interactive computer desk scene built in C++ and OpenGL. It demonstrates low-poly modeling, texture mapping, Phong lighting, and camera navigation in perspective and orthographic views. The scene includes a monitor, keyboard, notepad, mug, and pencil holder arranged on a wooden desktop.

### Project artifacts

- [Completed 3D scene (ZIP)](CS330_Final_Project_Eddie_Loya.zip) — Visual Studio project, C++ source files, shaders, textures, and Windows executable.
- [Design Decisions (Word document)](CS330_Design_Decisions_Eddie_Loya.docx) — Explanation of the scene construction, lighting, navigation, and code organization.
- [View the final project source and run instructions](https://github.com/Bloccbot/CS-Portfolio/tree/main/CS330).

## Module Eight Journal

### 1. How do I approach designing software?

This project taught me to break complex objects down into smaller, reusable geometric shapes and to think about how placement, textures, and lighting affect the overall design. I started with a reference sketch of a computer desk, identified the basic shapes needed for each object, and built the scene one milestone at a time. I refined the arrangement and visual details as I tested the results from different camera angles. I can use this same approach in future projects by planning around requirements, dividing larger problems into manageable components, and revisiting design decisions as the software develops.

### 2. How do I approach developing programs?

I learned to separate responsibilities in my code rather than putting everything into one large function. I used reusable mesh transformations and texture-loading functions, while keeping the scene rendering and camera input in separate classes. Iteration was especially important: I adjusted camera movement, replaced textures that did not provide enough contrast, and added a second light to improve visibility. Each milestone built on the previous one, which helped me develop a habit of implementing, testing, and troubleshooting individual features before integrating them into the final application.

### 3. How can computer science help me in reaching my goals?

As I continue my computer science degree with a concentration in software engineering, this course gives me a stronger foundation in graphical programming, spatial reasoning, and interactive software design. I can apply these skills in future courses and personal projects involving game development, animation, and simulations. Professionally, I can also see these concepts being useful when building interactive applications, training simulations, or visualization tools that help users understand complex information. This project showed me how programming can combine technical problem-solving with creativity.

## Running the scene

The ZIP contains the Windows executable and Visual Studio project. Extract it into the standard CS330Content/Projects course environment to rebuild the project with the shared course libraries. Open the solution in Visual Studio 2022 and use the Win32/x86 configuration.

- **W/A/S/D:** Move forward, left, backward, or right
- **Q/E:** Move up or down
- **Left mouse drag:** Change camera orientation
- **Mouse scroll:** Adjust movement speed
- **P/O:** Switch between perspective and orthographic views
- **Esc:** Exit
