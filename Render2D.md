# Render2D

The Render2D module provides functionality for rendering 2D graphics.

## Methods

### `Render2D::DrawPixel(vi2d pos, Color color)`

Draws a single pixel at the specified position with the specified color.

![DrawPixel](draw_pixel_example.png)

### `Render2D::DrawLine(vf2d start, vf2d end, Color color)`

Draws a line from the specified start point to the end point with the specified color.

![DrawLine](draw_line_example.png)

### `Render2D::DrawThickLine(vf2d start, vf2d end, Color color, float width)`

Draws a thick line from the specified start point to the end point with the specified color and width.

![DrawThickLine](draw_thick_line_example.png)

### `Render2D::DrawCircle(vf2d pos, float radius, Color color)`

Draws a circle with the specified position, radius, and color.

![DrawCircle](draw_circle_example.png)

### `Render2D::DrawCircleFilled(vf2d pos, float radius, Color color)`

Draws a filled circle with the specified position, radius, and color.

![DrawCircleFilled](draw_circle_filled_example.png)

### `Render2D::DrawEllipse(vf2d center, float radiusX, float radiusY, Color color)`

Draws an ellipse with the specified center, radii, and color.

![DrawEllipse](draw_ellipse_example.png)

### `Render2D::DrawEllipseFilled(vf2d center, float radiusX, float radiusY, Color color)`

Draws a filled ellipse with the specified center, radii, and color.

![DrawEllipseFilled](draw_ellipse_filled_example.png)

### `Render2D::DrawRectangle(vf2d pos, vf2d size, Color color)`

Draws a rectangle with the specified position, size, and color.

![DrawRectangle](draw_rectangle_example.png)

### `Render2D::DrawRectangleFilled(vf2d pos, vf2d size, Color color)`

Draws a filled rectangle with the specified position, size, and color.

![DrawRectangleFilled](draw_rectangle_filled_example.png)

### `Render2D::DrawRectangleRounded(vf2d pos, vf2d size, float radius, Color color)`

Draws a rounded rectangle with the specified position, size, radius, and color.

![DrawRectangleRounded](draw_rectangle_rounded_example.png)

### `Render2D::DrawRectangleRoundedFilled(vf2d pos, vf2d size, float radius, Color color)`

Draws a filled rounded rectangle with the specified position, size, radius, and color.

![DrawRectangleRoundedFilled](draw_rectangle_rounded_filled_example.png)

### `Render2D::DrawTriangle(vf2d v1, vf2d v2, vf2d v3, Color color)`

Draws a triangle with the specified vertices and color.

![DrawTriangle](draw_triangle_example.png)

### `Render2D::DrawTriangleFilled(vf2d v1, vf2d v2, vf2d v3, Color color)`

Draws a filled triangle with the specified vertices and color.

![DrawTriangleFilled](draw_triangle_filled_example.png)

### `Render2D::DrawArc(vf2d center, float radius, float startAngle, float endAngle, int segments, Color color)`

Draws an arc with the specified center, radius, start and end angles, number of segments, and color.

![DrawArc](draw_arc_example.png)

### `Render2D::DrawArcFilled(vf2d center, float radius, float startAngle, float endAngle, int segments, Color color)`

Draws a filled arc with the specified center, radius, start and end angles, number of segments, and color.

![DrawArcFilled](draw_arc_filled_example.png)

### `Render2D::DrawTexture(Texture texture, vf2d pos, vf2d size, Color color = WHITE)`

Draws a texture at the specified position and size with the specified color.

![DrawTexture](draw_texture_example.png)

### `Render2D::DrawTexturePart(Texture texture, vf2d pos, vf2d size, rectf src, Color color = WHITE)`

Draws a part of a texture at the specified position and size with the specified color.

![DrawTexturePart](draw_texture_part_example.png)

### `Render2D::BeginMode2D()`

Begins 2D rendering mode.

### `Render2D::EndMode2D()`

Ends 2D rendering mode.

### `Render2D::BeginScissorMode(rectf area)`

Begins scissor mode with the specified area.

### `Render2D::EndScissorMode()`

Ends scissor mode.
