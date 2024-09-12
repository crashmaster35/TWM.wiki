# **System Flow Description in ToroWM**

This section provides a detailed overview of the complete flow, from the boot process of **ToroWM**, the window manager for **ToroKernel**, to the interaction between applications and the graphical environment. All key steps involved in configuring the graphical system, initializing windows, and handling user events are discussed.

---

## **Booting ToroOS and ToroWM**

1. **Initializing ToroOS**:
   When **ToroOS** boots, it follows its typical process of kernel setup. ToroKernel, being a unikernel, loads only the essential components required for the execution of the main application, which in this case will be **ToroWM**.

2. **Loading the graphical mode**:
   Once the operating system is operational, the system proceeds to initialize the graphical mode through the **VESA** interface. The kernel invokes the interrupt handler that configures the graphical mode using **interrupt 0x10**. During this phase, the screen resolution (e.g., 1024x768) and color depth (32 bits) are set.

   The flow includes:
   - Identifying the available VESA-supported graphical modes.
   - Selecting the desired graphical mode.
   - Mapping the video memory to allow direct access to the screen pixels.

3. **Initializing ToroWM**:
   After the graphical mode is activated, **ToroWM** loads as the primary application. At this point, ToroWM sets up the necessary data structures for managing windows, events, and communication with other applications. This step also involves initializing the interrupt handlers that will capture keyboard and mouse events.

   The flow of ToroWM at this stage includes:
   - Initializing window management structures.
   - Creating graphical buffers for each window.
   - Setting up event handlers, such as interrupts for keyboard and mouse input.

---

## **Setting Up the Graphical Server**

ToroWM functions as a **graphical server** that manages the windows of applications running on the system. The graphical server is responsible for:
   - Rendering windows on the screen.
   - Handling the rendering and redrawing of graphical user interfaces (GUIs).
   - Interacting with applications through IPC (Inter-Process Communication).

The graphical server first creates a main window that serves as the workspace. It then configures a memory structure to store information about each window, such as its position, size, and graphical content. Applications can request new windows via the IPC protocol by sending details such as window size and properties.

---

## **Interaction Between ToroWM and Applications**

1. **Window Requests from Applications**:
   Applications in ToroOS communicate with ToroWM via IPC. When an application needs to open a window, it sends a message to the graphical server containing details about the requested window (position, size, etc.). ToroWM creates a new window structure in memory and sends a confirmation message back to the application, indicating that the window has been created.

   This process includes:
   - Creating a structure for each window that contains geometry and state information.
   - Allocating a memory buffer for drawing the window's content.

2. **Window Rendering**:
   ToroWM is responsible for redrawing the windows on the screen when necessary. When a window moves, resizes, or changes its content, the graphical server updates the corresponding video buffer. The graphical server uses VESA drawing functions to render graphics directly into the mapped video memory.

3. **Event Handling**:
   ToroWM also captures and handles user events, such as mouse movements and key presses. These events are processed by the interrupt handlers configured during initialization, and then sent to the corresponding applications via IPC.

   The event handling flow includes:
   - The hardware generates an interrupt when an input event (keyboard or mouse) is detected.
   - ToroWM captures the interrupt and processes the event.
   - The event is assigned to the active window or relevant application.
   - ToroWM sends the event to the application through IPC.

---

## **1.4. Window Management**

ToroWM supports the following basic window operations:
   - **Opening Windows**: Applications can open windows by requesting them through the IPC protocol. ToroWM creates a new window structure and assigns a memory area in the graphical buffer.
   - **Moving Windows**: When a user moves a window, ToroWM adjusts the window’s position in its internal structure and redraws its content at the new location.
   - **Resizing Windows**: If a window is resized, ToroWM updates its internal structure and redraws the window with the new dimensions.
   - **Closing Windows**: Applications can close a window by sending a close request to ToroWM. The graphical server frees the memory associated with the window and removes its structure.

Each of these operations requires ToroWM to efficiently manage the video buffer, ensuring that only the changed areas of the screen are redrawn.

---

## **System Shutdown Flow**

When the user closes an application or ends a session in ToroWM, the graphical server:
   - Frees all windows and associated memory buffers.
   - Restores the graphical mode to its initial state (e.g., reverting to text mode or turning off the graphical system).
   - Terminates its execution and shuts down the system.

---

## **Conclusion**

This system flow provides a solid foundation for the implementation of ToroWM, covering the process from the initialization of the graphical mode to application interaction and event handling. The core design emphasizes simplicity and efficiency, ensuring that ToroWM remains lightweight and functional, in line with the philosophy of ToroKernel and ToroOS.
