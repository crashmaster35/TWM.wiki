# **Technical Specification of the VESA Graphics Mode**

This section outlines the technical aspects of implementing **VESA** graphics mode in ToroWM. It covers the specific graphical modes to be used, how the video buffer and video memory access will be managed, and how basic drawing functions such as pixels, lines, and rectangles will be implemented. It also details how window management (creation, resizing, and movement) will be handled.

---

## **VESA Graphics Modes**

**VESA** (Video Electronics Standards Association) provides a standardized interface to operate in high-resolution graphics modes with advanced color depths. We will utilize **VESA BIOS Extensions (VBE)**, which offer a consistent interface to initialize and control the video modes across various video cards.

### **Selected Mode**
The chosen graphics mode for ToroWM will be **1024x768** with a **32-bit color depth**. This mode offers a balance between providing sufficient resolution for window management and maintaining system efficiency while offering full color depth (16.7 million colors).

### **Technical Specifications of 1024x768x32**
- **Resolution**: 1024 pixels wide by 768 pixels high.
- **Color depth**: 32 bits per pixel, allowing color representation in RGBA format (8 bits per color channel).
- **Video buffer size**: For 1024x768 at 32 bits, the video buffer will require approximately 3 MB (1024 * 768 * 4 bytes per pixel).

### **VESA Mode Initialization**
To configure this mode, we will use **interrupt 0x10** with the function `0x4F02`, which switches the VESA video mode. The desired mode ID (1024x768x32) will be passed to the interrupt to set the system to this graphics mode.

---

## **Managing the Video Buffer and Accessing Video Memory**

Once the graphics mode is activated, the next step is to access the **video buffer**, where the pixel data to be displayed is stored. In **VESA**, the video buffer is mapped to a specific section of memory, and this region will be accessed directly for pixel manipulation.

### **Accessing the Video Buffer**
The video buffer is mapped to **physical memory**, typically between addresses 0xA0000 and 0xBFFFF on x86 systems. A pointer to the video buffer is retrieved during the graphics mode setup using interrupt 0x10, which returns a pointer to the video memory.

This pointer will be used to write data directly into the video memory, where each pixel is represented as a 32-bit value (RGBA).

### **Coordinate System**
Each pixel on the screen has a specific coordinate **(x, y)**. To access a specific pixel in the video buffer, the formula is as follows:
\[ \text{position} = (y \times \text{screen width}) + x \]

Where **x** is the horizontal position, **y** is the vertical position, and the screen width is 1024 pixels. This returns the position in the buffer where the color value can be written.

---

## **Implementing Basic Drawing Functions**

With the video buffer configured and accessible, we can implement basic drawing functions to render graphics on the screen. These functions will form the foundation for window management and the graphical user interface (GUI) in ToroWM.

### **Drawing a Pixel**
The most basic function will draw a single pixel on the screen at a specified coordinate (x, y). This is done by writing directly to the video buffer using the coordinate system described above.

**Function prototype in Pascal**:
```pascal
procedure DrawPixel(x, y: Word; color: LongWord);
var
  pos: LongInt;
  buffer: ^LongWord;
begin
  pos := (y * SCREEN_WIDTH) + x;  // Calculate pixel position
  buffer := GetVideoBuffer();     // Get pointer to the video buffer
  buffer[pos] := color;           // Set the color at the desired position
end;
```

**Parameters**:
- **x, y**: Coordinates of the pixel on the screen.
- **color**: Color in RGBA format (32 bits).

### **Drawing Lines**
To draw a line, we will use the **Bresenham’s algorithm**, which is efficient for calculating intermediate points between two given coordinates.

**Function prototype in Pascal**:
```pascal
procedure DrawLine(x1, y1, x2, y2: Word; color: LongWord);
var
  dx, dy, sx, sy, err, e2: Integer;
begin
  dx := abs(x2 - x1);
  dy := abs(y2 - y1);
  if x1 < x2 then sx := 1 else sx := -1;
  if y1 < y2 then sy := 1 else sy := -1;
  err := dx - dy;

  while (x1 <> x2) or (y1 <> y2) do
  begin
    DrawPixel(x1, y1, color);
    e2 := err * 2;
    if e2 > -dy then
    begin
      err := err - dy;
      x1 := x1 + sx;
    end;
    if e2 < dx then
    begin
      err := err + dx;
      y1 := y1 + sy;
    end;
  end;
end;
```

### **Drawing Rectangles**
To draw a rectangle, four lines will be drawn: two horizontal and two vertical, based on the coordinates of the opposite corners of the rectangle.

**Function prototype in Pascal**:
```pascal
procedure DrawRectangle(x1, y1, x2, y2: Word; color: LongWord);
begin
  DrawLine(x1, y1, x2, y1, color);  // Top line
  DrawLine(x1, y2, x2, y2, color);  // Bottom line
  DrawLine(x1, y1, x1, y2, color);  // Left line
  DrawLine(x2, y1, x2, y2, color);  // Right line
end;
```

### **Window Management (Creation, Resizing, Moving)**
Windows in ToroWM will be represented by structures that store:
- **Position** (x, y) of the top-left corner.
- **Size** (width and height).
- **Buffer**: A memory area that will hold the graphical content of the window.

When a window is moved or resized, the graphical server must update its position and size on the screen, redrawing only the necessary areas to avoid CPU overuse and maintain efficiency.

---

## **Conclusion**

The implementation of VESA graphics mode in ToroWM will enable the drawing of basic graphics such as pixels, lines, and rectangles, and will manage the video buffer efficiently to handle windows. The architecture will focus on maximizing rendering efficiency while maintaining simplicity in the codebase.
