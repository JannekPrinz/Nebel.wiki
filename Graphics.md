# Graphics

## Coming soon

### void InitGraphics();
Initializes Graphics to start drawing.

### void EndGraphics();
Deinitializes Graphics to start drawing.

### void SetViewport(uint32_t width, uint32_t height)

### void DrawRect(glm::mat4 &matrix, glm::vec4 &color);
Draws a Rectangle to the screen recruiring a mvp-matrix and a color.

### void DrawImage(glm::mat4 &matrix, glm::vec4 &color, Texture &image);
Draws a Image to the screen recruiring a mvp-matrix, a color and image data stored in a Texture struct.