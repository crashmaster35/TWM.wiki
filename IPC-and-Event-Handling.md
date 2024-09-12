This section describes the **IPC (Inter-Process Communication)** protocol that the **ToroWM** window manager will use to communicate with applications, as well as how hardware interrupts will be handled. The goal is to establish a clear and efficient structure for applications to interact with the graphical server and for ToroWM to process user-generated events, such as mouse movements and key presses.

---

## **IPC Protocol (Inter-Process Communication)**

**IPC** will be the main mechanism by which **ToroWM** communicates with applications in **ToroOS**. This system will allow applications to send requests to the window manager to perform actions such as opening, moving, or closing windows. Similarly, ToroWM will notify applications of events affecting their windows, such as resizing or focus changes.

### **Communication between Applications and ToroWM**
Any application wishing to interact with the graphical system will send messages to ToroWM via **IPC**. These messages will contain structured information about the requested action and relevant parameters (e.g., window size or position).

### **IPC Message Structure**
Each message sent through IPC must follow a standardized format to ensure the graphical server can interpret and process requests correctly. The basic structure of an IPC message might be:

- **Message Type**: Defines the requested action (e.g., `CREATE_WINDOW`, `MOVE_WINDOW`, `RESIZE_WINDOW`, etc.).
- **Application ID**: A unique identifier for the application sending the message.
- **Parameters**: Additional information depending on the message type. For instance, to create a window, the parameters would include the initial size and position.

**Example of a window request message**:
```plaintext
IPC Message:
{
  Type: "CREATE_WINDOW",
  AppID: 1001,
  Width: 800,
  Height: 600,
  PosX: 100,
  PosY: 50
}
```

### **Message Processing in ToroWM**
When ToroWM receives a request message via IPC:
1. **Message Interpretation**: The graphical server analyzes the message type (e.g., create, move, or close a window).
2. **Action Execution**: Depending on the message type, ToroWM will perform the requested action (e.g., create a new window at the specified coordinates).
3. **Response to the Application**: Once the action is completed, ToroWM sends a response back to the application, confirming that the action was successfully executed or reporting an error if the request could not be fulfilled.

**Example response**:
```plaintext
{
  Type: "WINDOW_CREATED",
  WindowID: 2001,   // ID assigned to the new window
  Status: "OK"
}
```

### **Supported IPC Message Types**
Some of the message types that ToroWM will support include:

- **CREATE_WINDOW**: Requests the creation of a new window.
- **MOVE_WINDOW**: Requests to move an existing window to a new position.
- **RESIZE_WINDOW**: Requests to change the size of a window.
- **CLOSE_WINDOW**: Requests to close an existing window.
- **SET_FOCUS**: Changes the focus to a specific window.

These operations allow applications to manage their interaction with windows within the graphical system.

---

## **Event Handling via Interrupts**

ToroWM will be responsible for capturing and managing user input events, such as mouse movements and key presses. To ensure quick and efficient responses, these events will be handled via **hardware interrupts**. This avoids the need for constant polling and ensures that the system only processes events when they occur.

### **Keyboard Interrupts**
When the user presses a key, the keyboard controller generates a **hardware interrupt**. ToroWM will have an interrupt handler configured to capture these events, which will then be translated into events that can be processed by the window system.

**Keyboard event flow**:
1. The user presses a key.
2. The hardware generates an interrupt.
3. ToroWM captures the interrupt and retrieves the key’s scancode.
4. ToroWM identifies the window in focus and sends the key press event to the corresponding application via IPC.

### **Mouse Interrupts**
Mouse movements, clicks, and scroll actions also generate hardware interrupts, which ToroWM must handle.

**Mouse event flow**:
1. The user moves the mouse or clicks a button.
2. A hardware interrupt is generated.
3. ToroWM captures the interrupt and retrieves the cursor coordinates and button states.
4. If the cursor is over a specific window, ToroWM processes the event and sends it to the appropriate application.

### **Translation of Interrupts into System Events**
Once an interrupt is captured, it is translated into a **manageable event** for the window system. These events can include:
- **EVENT_KEY_DOWN**: A key was pressed.
- **EVENT_KEY_UP**: A key was released.
- **EVENT_MOUSE_MOVE**: The mouse was moved.
- **EVENT_MOUSE_CLICK**: A mouse button was clicked.

These events are then sent to the active window (or the window that was clicked in the case of mouse events), and the corresponding application can respond accordingly.

---

## **Event Handling Examples in ToroWM**

1. **Keyboard Event Handling**:
   When the user presses a key, ToroWM captures the key’s scancode and sends an IPC message to the active application. The application receives the message and can respond, for instance, by updating text in an input field.

**Example of a keyboard event message**:
```plaintext
{
  Type: "EVENT_KEY_DOWN",
  KeyCode: 65,  // ASCII code for the 'A' key
  WindowID: 2001
}
```

2. **Mouse Event Handling**:
   When the mouse moves or a button is clicked, ToroWM captures the event and processes it. If the user clicks on a window, ToroWM can send an IPC message to the corresponding application to respond, for instance, by selecting a button or moving the window.

**Example of a mouse event message**:
```plaintext
{
  Type: "EVENT_MOUSE_CLICK",
  Button: "LEFT",
  PosX: 150,
  PosY: 120,
  WindowID: 2001
}
```

---

## **Conclusion**

The **IPC** system will enable efficient communication between **ToroWM** and applications, while event handling via **interrupts** ensures a quick and responsive user experience. This design ensures that the system can manage multiple windows and applications while maintaining optimal performance.