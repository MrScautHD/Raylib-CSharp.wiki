<p align="center">
  <img alt="Logo" src="https://github.com/MrScautHD/Raylib-CSharp/assets/72702101/f798360f-5c61-4b0b-b028-41b36c094fba)" />
</p>

<h1 align="center" style="margin-top: 0px;">Welcome to the Raylib-CSharp Wiki 🎉</h1>
<h4 align="center">This wiki is dedicated to all things in Raylib-CSharp. Explore our documentation and guides to get started!</h4>

## Raylib
```cs
void TakeScreenshot(string fileName);                // Takes a screenshot of current screen (filename extension defines format)
void SetConfigFlags(ConfigFlag flags);               // Setup init configuration flags (view FLAGS)
void OpenURL(string url);                            // Open URL with default system browser (if available)

void SetRandomSeed(uint seed);                        // Set the seed for the random number generator
int GetRandomValue(int min, int max);                 // Get a random value between min and max (both included)
ReadOnlySpan<int> LoadRandomSequence(int count, int min, int max);   // Load random values sequence, no values repeated
void UnloadRandomSequence(ReadOnlySpan<int> sequence);    // Unload random values sequence

T* MemAlloc<T>(int size) where T : unmanaged;         // Internal memory allocator
T* MemRealloc<T>(T* ptr, int size) where T : unmanaged;    // Internal memory reallocator
void MemFree<T>(T* ptr) where T : unmanaged;          // Internal memory free
```

## Window
```cs 
void Init(int width, int height, string title);       // Initialize window and OpenGL context
void Close();                                         // Close window and unload OpenGL context
bool ShouldClose();                                   // Check if application should close (KEY_ESCAPE pressed or windows close icon clicked)
bool IsReady();                                       // Check if window has been initialized successfully
bool IsFullscreen();                                  // Check if window is currently fullscreen
bool IsHidden();                                      // Check if window is currently hidden (only PLATFORM_DESKTOP)
bool IsMinimized();                                   // Check if window is currently minimized (only PLATFORM_DESKTOP)
bool IsMaximized();                                   // Check if window is currently maximized (only PLATFORM_DESKTOP)
bool IsFocused();                                     // Check if window is currently focused (only PLATFORM_DESKTOP)
bool IsResized();                                     // Check if window has been resized last frame
bool IsState(ConfigFlag flag);                        // Check if one specific window flag is enabled
void SetState(ConfigFlag flags);                      // Set window configuration state using flags (only PLATFORM_DESKTOP)
void ClearState(ConfigFlag flags);                    // Clear window configuration state flags
void ToggleFullscreen();                              // Toggle window state: fullscreen/windowed (only PLATFORM_DESKTOP)
void ToggleBorderless();                              // Toggle window state: borderless windowed (only PLATFORM_DESKTOP)
void Maximize();                                      // Set window state: maximized, if resizable (only PLATFORM_DESKTOP)
void Minimize();                                      // Set window state: minimized, if resizable (only PLATFORM_DESKTOP)
void Restore();                                       // Set window state: not minimized/maximized (only PLATFORM_DESKTOP)
void SetIcon(Image image);                            // Set icon for window (single image, RGBA 32bit, only PLATFORM_DESKTOP)
void SetIcons(Span<Image> images);         // Set icon for window (multiple images, RGBA 32bit, only PLATFORM_DESKTOP)
void SetTitle(string title);                          // Set title for window (only PLATFORM_DESKTOP and PLATFORM_WEB)
void SetPosition(int x, int y);                       // Set window position on screen (only PLATFORM_DESKTOP)
void SetMonitor(int monitor);                         // Set monitor for the current window
void SetMinSize(int width, int height);               // Set window minimum dimensions (for FLAG_WINDOW_RESIZABLE)
void SetMaxSize(int width, int height);               // Set window maximum dimensions (for FLAG_WINDOW_RESIZABLE)
void SetSize(int width, int height);                  // Set window dimensions
void SetOpacity(float opacity);                       // Set window opacity [0.0f..1.0f] (only PLATFORM_DESKTOP)
void SetFocused();                                    // Set window focused (only PLATFORM_DESKTOP)
nint GetHandle();                                    // Get native window handle
int GetScreenWidth();                                 // Get current screen width
int GetScreenHeight();                                // Get current screen height
int GetRenderWidth();                                 // Get current render width (it considers HiDPI)
int GetRenderHeight();                                // Get current render height (it considers HiDPI)
int GetMonitorCount();                                // Get number of connected monitors
int GetCurrentMonitor();                              // Get current connected monitor
Vector2 GetMonitorPosition(int monitor);              // Get specified monitor position
int GetMonitorWidth(int monitor);                     // Get specified monitor width (current video mode used by monitor)
int GetMonitorHeight(int monitor);                    // Get specified monitor height (current video mode used by monitor)
int GetMonitorPhysicalWidth(int monitor);             // Get specified monitor physical width in millimetres
int GetMonitorPhysicalHeight(int monitor);            // Get specified monitor physical height in millimetres
int GetMonitorRefreshRate(int monitor);               // Get specified monitor refresh rate
Vector2 GetPosition();                                // Get window position XY on monitor
Vector2 GetScaleDPI();                                // Get window scale DPI factor
string GetMonitorName(int monitor);                   // Get the human-readable, UTF-8 encoded name of the specified monitor
void SetClipboardText(string text);                   // Set clipboard text content
string GetClipboardText();                            // Get clipboard text content
void EnableEventWaiting();                            // Enable waiting for events on EndDrawing(), no automatic event polling
void DisableEventWaiting();                           // Disable waiting for events on EndDrawing(), automatic events polling
```

## Graphics
```cs
void ClearBackground(Color color);                    // Set background color (framebuffer clear color)
void BeginDrawing();                                  // Setup canvas (framebuffer) to start drawing
void EndDrawing();                                    // End canvas drawing and swap buffers (double buffering)
void BeginMode2D(Camera2D camera);                    // Begin 2D mode with custom camera (2D)
void EndMode2D();                                     // Ends 2D mode with custom camera
void BeginMode3D(Camera3D camera);                    // Begin 3D mode with custom camera (3D)
void EndMode3D();                                     // Ends 3D mode and returns to default 2D orthographic mode
void BeginTextureMode(RenderTexture2D target);        // Begin drawing to render texture
void EndTextureMode();                                // Ends drawing to render texture
void BeginShaderMode(Shader shader);                  // Begin custom shader drawing
void EndShaderMode();                                 // End custom shader drawing (use default shader)
void BeginBlendMode(BlendMode mode);                  // Begin blending mode (alpha, additive, multiplied, subtract, custom)
void EndBlendMode();                                  // End blending mode (reset to default: alpha blending)
void BeginScissorMode(int x, int y, int width, int height);     // Begin scissor mode (define screen area for following drawing)
void EndScissorMode();                                // End scissor mode
void BeginVrStereoMode(VrStereoConfig config);        // Begin stereo rendering (requires VR simulator)
void EndVrStereoMode();                               // End stereo rendering (requires VR simulator)
void SwapScreenBuffer();                              // Swap back buffer with front buffer (screen drawing)

 /* --------------------------------- Text Drawing --------------------------------- */
void DrawFPS(int posX, int posY);                                                     // Draw current FPS
void DrawText(string text, int posX, int posY, int fontSize, Color color);            // Draw text (using default font)
void DrawTextEx(Font font, string text, Vector2 position, float fontSize, float spacing, Color tint);                                    // Draw text using font and additional parameters
void DrawTextPro(Font font, string text, Vector2 position, Vector2 origin, float rotation, float fontSize, float spacing, Color tint);   // Draw text using Font and pro parameters (rotation)
void DrawTextCodepoint(Font font, int codepoint, Vector2 position, float fontSize, Color tint);                                          // Draw one character (codepoint)
void DrawTextCodepoints(Font font, ReadOnlySpan<int> codepoints, int codepointCount, Vector2 position, float fontSize, float spacing, Color tint);    // Draw multiple character (codepoint)

/* --------------------------------- Mesh Drawing --------------------------------- */
void DrawMesh(Mesh mesh, Material material, Matrix4x4 transform);                     // Draw a 3d mesh with material and transform
void DrawMeshInstanced(Mesh mesh, Material material, Matrix4x4* transforms, int instances);    // Draw multiple mesh instances with material and different transforms

/* --------------------------------- Model Drawing --------------------------------- */
void DrawLine3D(Vector3 startPos, Vector3 endPos, Color color);                                    // Draw a line in 3D world space
void DrawPoint3D(Vector3 position, Color color);                                                   // Draw a point in 3D space, actually a small line
void DrawCircle3D(Vector3 center, float radius, Vector3 rotationAxis, float rotationAngle, Color color);    // Draw a circle in 3D world space
void DrawTriangle3D(Vector3 v1, Vector3 v2, Vector3 v3, Color color);                              // Draw a color-filled triangle (vertex in counter-clockwise order!)
void DrawTriangleStrip3D(Vector3* points, int pointCount, Color color);                            // Draw a triangle strip defined by points
void DrawCube(Vector3 position, float width, float height, float length, Color color);             // Draw cube
void DrawCubeV(Vector3 position, Vector3 size, Color color);                                       // Draw cube (Vector version)
void DrawCubeWires(Vector3 position, float width, float height, float length, Color color);        // Draw cube wires
void DrawCubeWiresV(Vector3 position, Vector3 size, Color color);                                  // Draw cube wires (Vector version)
void DrawSphere(Vector3 centerPos, float radius, Color color);                                     // Draw sphere
void DrawSphereEx(Vector3 centerPos, float radius, int rings, int slices, Color color);            // Draw sphere with extended parameters
void DrawSphereWires(Vector3 centerPos, float radius, int rings, int slices, Color color);         // Draw sphere wires
void DrawCylinder(Vector3 position, float radiusTop, float radiusBottom, float height, int slices, Color color);        // Draw a cylinder/cone
void DrawCylinderEx(Vector3 startPos, Vector3 endPos, float startRadius, float endRadius, int sides, Color color);      // Draw a cylinder with base at startPos and top at endPos
void DrawCylinderWires(Vector3 position, float radiusTop, float radiusBottom, float height, int slices, Color color);   // Draw a cylinder/cone wires
void DrawCylinderWiresEx(Vector3 startPos, Vector3 endPos, float startRadius, float endRadius, int sides, Color color); // Draw a cylinder wires with base at startPos and top at endPos
void DrawCapsule(Vector3 startPos, Vector3 endPos, float radius, int slices, int rings, Color color);                   // Draw a capsule with the center of its sphere caps at startPos and endPos
void DrawCapsuleWires(Vector3 startPos, Vector3 endPos, float radius, int slices, int rings, Color color);              // Draw capsule wireframe with the center of its sphere caps at startPos and endPos
void DrawPlane(Vector3 centerPos, Vector2 size, Color color);                                      // Draw a plane XZ
void DrawRay(Ray ray, Color color);                                                                // Draw a ray line
void DrawGrid(int slices, float spacing);                                                          // Draw a grid (centered at (0, 0, 0))

void DrawModel(Model model, Vector3 position, float scale, Color tint);               // Draw a model (with texture if set)
void DrawModelEx(Model model, Vector3 position, Vector3 rotationAxis, float rotationAngle, Vector3 scale, Color tint);    // Draw a model with extended parameters
void DrawModelWires(Model model, Vector3 position, float scale, Color tint);          // Draw a model wires (with texture if set)
void DrawModelWiresEx(Model model, Vector3 position, Vector3 rotationAxis, float rotationAngle, Vector3 scale, Color tint);    // Draw a model wires (with texture if set) with extended parameters
void DrawBoundingBox(BoundingBox box, Color color);                                   // Draw bounding box (wires)
void DrawBillboard(Camera3D camera, Texture2D texture, Vector3 position, float size, Color tint);   // Draw a billboard texture
void DrawBillboardRec(Camera3D camera, Texture2D texture, Rectangle source, Vector3 position, Vector2 size, Color tint);    // Draw a billboard texture defined by source
void DrawBillboardPro(Camera3D camera, Texture2D texture, Rectangle source, Vector3 position, Vector3 up, Vector2 size, Vector2 origin, float rotation, Color tint); // Draw a billboard texture defined by source and rotation

/* --------------------------------- Shape Drawing --------------------------------- */
void DrawPixel(int posX, int posY, Color color);                                                   // Draw a pixel
void DrawPixelV(Vector2 position, Color color);                                                    // Draw a pixel (Vector version)
void DrawLine(int startPosX, int startPosY, int endPosX, int endPosY, Color color);                // Draw a line
void DrawLineV(Vector2 startPos, Vector2 endPos, Color color);                                     // Draw a line (using gl lines)
void DrawLineEx(Vector2 startPos, Vector2 endPos, float thick, Color color);                       // Draw a line (using triangles/quads)
void DrawLineStrip(Vector2* points, int pointCount, Color color);                                  // Draw lines sequence (using gl lines)
void DrawLineBezier(Vector2 startPos, Vector2 endPos, float thick, Color color);                   // Draw line segment cubic-bezier in-out interpolation
void DrawCircle(int centerX, int centerY, float radius, Color color);                              // Draw a color-filled circle
void DrawCircleSector(Vector2 center, float radius, float startAngle, float endAngle, int segments, Color color);    // Draw a piece of a circle
void DrawCircleSectorLines(Vector2 center, float radius, float startAngle, float endAngle, int segments, Color color);     // Draw circle sector outline
void DrawCircleGradient(int centerX, int centerY, float radius, Color color1, Color color2);       // Draw a gradient-filled circle
void DrawCircleV(Vector2 center, float radius, Color color);                                       // Draw a color-filled circle (Vector version)
void DrawCircleLines(int centerX, int centerY, float radius, Color color);                         // Draw circle outline
void DrawCircleLinesV(Vector2 center, float radius, Color color);                                  // Draw circle outline (Vector version)
void DrawEllipse(int centerX, int centerY, float radiusH, float radiusV, Color color);             // Draw ellipse
void DrawEllipseLines(int centerX, int centerY, float radiusH, float radiusV, Color color);        // Draw ellipse outline
void DrawRing(Vector2 center, float innerRadius, float outerRadius, float startAngle, float endAngle, int segments, Color color);         // Draw ring
void DrawRingLines(Vector2 center, float innerRadius, float outerRadius, float startAngle, float endAngle, int segments, Color color);    // Draw ring outline
void DrawRectangle(int posX, int posY, int width, int height, Color color);                        // Draw a color-filled rectangle
void DrawRectangleV(Vector2 position, Vector2 size, Color color);                                  // Draw a color-filled rectangle (Vector version)
void DrawRectangleRec(Rectangle rec, Color color);                                                 // Draw a color-filled rectangle
void DrawRectanglePro(Rectangle rec, Vector2 origin, float rotation, Color color);                 // Draw a color-filled rectangle with pro parameters
void DrawRectangleGradientV(int posX, int posY, int width, int height, Color color1, Color color2);// Draw a vertical-gradient-filled rectangle
void DrawRectangleGradientH(int posX, int posY, int width, int height, Color color1, Color color2);// Draw a horizontal-gradient-filled rectangle
void DrawRectangleGradientEx(Rectangle rec, Color col1, Color col2, Color col3, Color col4);       // Draw a gradient-filled rectangle with custom vertex colors
void DrawRectangleLines(int posX, int posY, int width, int height, Color color);                   // Draw rectangle outline
void DrawRectangleLinesEx(Rectangle rec, float lineThick, Color color);                            // Draw rectangle outline with extended parameters
void DrawRectangleRounded(Rectangle rec, float roundness, int segments, Color color);              // Draw rectangle with rounded edges
void DrawRectangleRoundedLines(Rectangle rec, float roundness, int segments, float lineThick, Color color);     // Draw rectangle with rounded edges outline
void DrawTriangle(Vector2 v1, Vector2 v2, Vector2 v3, Color color);                                // Draw a color-filled triangle (vertex in counter-clockwise order!)
void DrawTriangleLines(Vector2 v1, Vector2 v2, Vector2 v3, Color color);                           // Draw triangle outline (vertex in counter-clockwise order!)
void DrawTriangleFan(Vector2* points, int pointCount, Color color);                                // Draw a triangle fan defined by points (first vertex is the center)
void DrawTriangleStrip(Vector2* points, int pointCount, Color color);                              // Draw a triangle strip defined by points
void DrawPoly(Vector2 center, int sides, float radius, float rotation, Color color);               // Draw a regular polygon (Vector version)
void DrawPolyLines(Vector2 center, int sides, float radius, float rotation, Color color);          // Draw a polygon outline of n sides
void DrawPolyLinesEx(Vector2 center, int sides, float radius, float rotation, float lineThick, Color color);    // Draw a polygon outline of n sides with extended parameters

void DrawSplineLinear(Span<Vector2> points, int pointCount, float thick, Color color);                  // Draw spline: Linear, minimum 2 points
void DrawSplineBasis(Span<Vector2> points, int pointCount, float thick, Color color);                   // Draw spline: B-Spline, minimum 4 points
void DrawSplineCatmullRom(Span<Vector2> points, int pointCount, float thick, Color color);              // Draw spline: Catmull-Rom, minimum 4 points
void DrawSplineBezierQuadratic(Span<Vector2> points, int pointCount, float thick, Color color);         // Draw spline: Quadratic Bezier, minimum 3 points (1 control point): [p1, c2, p3, c4...]
void DrawSplineBezierCubic(Span<Vector2> points, int pointCount, float thick, Color color);             // Draw spline: Cubic Bezier, minimum 4 points (2 control points): [p1, c2, c3, p4, c5, c6...]
void DrawSplineSegmentLinear(Vector2 p1, Vector2 p2, float thick, Color color);                    // Draw spline segment: Linear, 2 points
void DrawSplineSegmentBasis(Vector2 p1, Vector2 p2, Vector2 p3, Vector2 p4, float thick, Color color);         // Draw spline segment: B-Spline, 4 points
void DrawSplineSegmentCatmullRom(Vector2 p1, Vector2 p2, Vector2 p3, Vector2 p4, float thick, Color color);    // Draw spline segment: Catmull-Rom, 4 points
void DrawSplineSegmentBezierQuadratic(Vector2 p1, Vector2 c2, Vector2 p3, float thick, Color color);           // Draw spline segment: Quadratic Bezier, 2 points, 1 control point
void DrawSplineSegmentBezierCubic(Vector2 p1, Vector2 c2, Vector2 c3, Vector2 p4, float thick, Color color);   // Draw spline segment: Cubic Bezier, 2 points, 2 control points

/* --------------------------------- Texture Drawing --------------------------------- */
void DrawTexture(Texture2D texture, int posX, int posY, Color tint);                               // Draw a Texture2D
void DrawTextureV(Texture2D texture, Vector2 position, Color tint);                                // Draw a Texture2D with position defined as Vector2
void DrawTextureEx(Texture2D texture, Vector2 position, float rotation, float scale, Color tint);  // Draw a Texture2D with extended parameters
void DrawTextureRec(Texture2D texture, Rectangle source, Vector2 position, Color tint);            // Draw a part of a texture defined by a rectangle
void DrawTexturePro(Texture2D texture, Rectangle source, Rectangle dest, Vector2 origin, float rotation, Color tint);    // Draw a part of a texture defined by a rectangle with 'pro' parameters
void DrawTextureNPatch(Texture2D texture, NPatchInfo nPatchInfo, Rectangle dest, Vector2 origin, float rotation, Color tint);    // Draws a texture (or part of it) that stretches or shrinks nicely
```

## VrStereoConfig
```cs
VrStereoConfig Load(VrDeviceInfo device);  // Load VR stereo config for VR simulator device parameters
void Unload();                             // Unload VR stereo config
```

## Shader
```cs
Shader LoadShader(string vsFileName, string fsFileName);    // Load shader from files and bind default locations
Shader LoadShaderFromMemory(string vsCode, string fsCode);  // Load shader from code strings and bind default locations

bool IsReady();                        // Check if a shader is ready
int GetLocation(string uniformName);   // Get shader uniform location
int GetLocationAttrib(string attribName);    // Get shader attribute location
void SetValue<T>(int locIndex, T value, ShaderUniformDataType uniformType);       // Set shader uniform value
void SetValueV<T>(int locIndex, T[] value, ShaderUniformDataType uniformType);    // Set shader uniform value vector
void SetValueMatrix(int locIndex, Matrix4x4 mat);        // Set shader uniform value (matrix 4x4)
void SetValueTexture(int locIndex, Texture2D texture);   // Set shader uniform value for texture (sampler2d)
void Unload();                           // Unload shader from GPU memory (VRAM)
```

## Camera3D
```cs
void Update(CameraMode mode);                                     // Update camera position for selected mode
void UpdatePro(Vector3 movement, Vector3 rotation, float zoom);   // Update camera movement/rotation
Vector3 GetForward();                                             // Get Forward
Vector3 GetUp();                                                  // Get Up
Vector3 GetRight();                                               // Get Right
void MoveForward(float distance, bool moveInWorldPlane);          // Move Forward
void MoveUp(float distance);                                      // Move Up
void MoveRight(float distance, bool moveInWorldPlane);            // Move Right
void MoveToTarget(float delta);                                   // Move to Target
void RotateYaw(float angle, bool rotateAroundTarget);             // Rotate Y Axe
void RotatePitch(float angle, bool lockView, bool rotateAroundTarget, bool rotateUp);   // Rotate X Axe
void RotateRoll(float angle);                                     // Rotate Z Axe
Matrix4x4 GetViewMatrix();                                        // Get View Matrix
Matrix4x4 GetProjectionMatrix(float aspect);                      // Get Projection Matrix

Ray GetScreenToWorldRay(Vector2 position);                        // Get Screen to World Ray
Ray GetScreenToWorldRayEx(Vector2 position, int width, int height);    // Get Screen to World Ray
Vector2 GetWorldToScreen(Vector3 position, Camera3D camera);                           // Get the screen space position for a 3d world space position
Vector2 GetWorldToScreenEx(Vector3 position, Camera3D camera, int width, int height);  // Get size position for a 3d world space position
Matrix4x4 GetMatrix(Camera3D camera);                                                  // Get camera transform matrix (view matrix)
```

## Camera2D
```cs
Vector2 GetScreenToWorld2D(Vector2 position);                         // Get the world space position for a 2d camera screen space position
Vector2 GetWorldToScreen2D(Vector2 position);                         // Get the screen space position for a 2d camera world space position
Matrix4x4 GetMatrix2D();                                              // Get camera 2d transform matrix
```

## Input
```cs
void ShowCursor();                                    // Shows cursor
void HideCursor();                                    // Hides cursor
bool IsCursorHidden();                                // Check if cursor is not visible
void EnableCursor();                                  // Enables cursor (unlock cursor)
void DisableCursor();                                 // Disables cursor (lock cursor)
bool IsCursorOnScreen();                              // Check if cursor is on the screen

bool IsKeyPressed(KeyboardKey key);                   // Check if a key has been pressed once
bool IsKeyPressedRepeat(KeyboardKey key);             // Check if a key has been pressed again (Only PLATFORM_DESKTOP)
bool IsKeyDown(KeyboardKey key);                      // Check if a key is being pressed
bool IsKeyReleased(KeyboardKey key);                  // Check if a key has been released once
bool IsKeyUp(KeyboardKey key);                        // Check if a key is NOT being pressed
KeyboardKey GetKeyPressed();                          // Get key pressed (keycode), call it multiple times for keys queued, returns 0 when the queue is empty
int GetCharPressed();                                 // Get char pressed (unicode), call it multiple times for chars queued, returns 0 when the queue is empty
void SetExitKey(KeyboardKey key);                     // Set a custom key to exit program (default is ESC)

bool IsGamepadAvailable(int gamepad);                 // Check if a gamepad is available
string GetGamepadName(int gamepad);                   // Get gamepad internal name id
bool IsGamepadButtonPressed(int gamepad, GamepadButton button);    // Check if a gamepad button has been pressed once
bool IsGamepadButtonDown(int gamepad, GamepadButton button);       // Check if a gamepad button is being pressed
bool IsGamepadButtonReleased(int gamepad, GamepadButton button);   // Check if a gamepad button has been released once
bool IsGamepadButtonUp(int gamepad, GamepadButton button);         // Check if a gamepad button is NOT being pressed
int GetGamepadButtonPressed();                        // Get the last gamepad button pressed
int GetGamepadAxisCount(int gamepad);                 // Get gamepad axis count for a gamepad
float GetGamepadAxisMovement(int gamepad, int axis);  // Get axis movement value for a gamepad axis
int SetGamepadMappings(string mappings);              // Set internal gamepad mappings (SDL_GameControllerDB)

bool IsMouseButtonPressed(MouseButton button);        // Check if a mouse button has been pressed once
bool IsMouseButtonDown(MouseButton button);           // Check if a mouse button is being pressed
bool IsMouseButtonReleased(MouseButton button);       // Check if a mouse button has been released once
bool IsMouseButtonUp(MouseButton button);             // Check if a mouse button is NOT being pressed
int GetMouseX();                                      // Get mouse position X
int GetMouseY();                                      // Get mouse position Y
Vector2 GetMousePosition();                           // Get mouse position XY
Vector2 GetMouseDelta();                              // Get mouse delta between frames
void SetMousePosition(int x, int y);                  // Set mouse position XY
void SetMouseOffset(int offsetX, int offsetY);        // Set mouse offset
void SetMouseScale(float scaleX, float scaleY);       // Set mouse scaling
float GetMouseWheelMove();                            // Get mouse wheel movement for X or Y, whichever is larger
Vector2 GetMouseWheelMoveV();                         // Get mouse wheel movement for both X and Y
void SetMouseCursor(MouseCursor cursor);              // Set mouse cursor

int GetTouchX();                                      // Get touch position X for touch point 0 (relative to screen size)
int GetTouchY();                                      // Get touch position Y for touch point 0 (relative to screen size)
Vector2 GetTouchPosition(int index);                  // Get touch position XY for a touch point index (relative to screen size)
int GetTouchPointId(int index);                       // Get touch point identifier for given index
int GetTouchPointCount();                             // Get number of touch points

void PollInputEvents();                               // Register all input events
```

## Time
```cs
void SetTargetFPS(int fps);                           // Set target FPS (maximum)
float GetFrameTime();                                 // Get time in seconds for last frame drawn (delta time)
double GetTime();                                     // Get elapsed time in seconds since InitWindow()
int GetFPS();                                         // Get current FPS
void WaitTime(double seconds);                        // Wait for some time (halt program execution)
```

## Logger
```cs
void Init();                                          // Initialize logger (custom logger)
void TraceLog(TraceLogLevel logLevel, string text);   // Show trace log messages (LOG_DEBUG, LOG_INFO, LOG_WARNING, LOG_ERROR...)
void SetTraceLogLevel(TraceLogLevel logLevel);        // Set the current threshold (minimum) log level
void Destroy();                                       // Destroys the logger (sets the trace log callback to null).
```

## FileManager
```cs
ReadOnlySpan<byte> LoadFileData(string fileName);   // Load file data as byte array (read)
void UnloadFileData(ReadOnlySpan<byte> data);                        // Unload file data allocated by LoadFileData()
bool SaveFileData(string fileName, ReadOnlySpan<byte> data);         // Save data to file from byte array (write), returns true on success
bool ExportDataAsCode(ReadOnlySpan<byte> data, string fileName);     // Export data to code (.h), returns true on success

string LoadFileText(string fileName);                 // Load text data from file (read), returns a '\0' terminated string
void UnloadFileText(string text);                     // Unload file text data allocated by LoadFileText()
bool SaveFileText(string fileName, string text);      // Save text data to file (write), string must be '\0' terminated, returns true on success
bool FileExists(string fileName);                     // Check if file exists
bool DirectoryExists(string dirPath);                 // Check if a directory path exists
bool IsFileExtension(string fileName, string ext);    // Check file extension (including point: .png, .wav)
int GetFileLength(string fileName);                   // Get file length in bytes (NOTE: GetFileSize() conflicts with windows.h)
string GetFileExtension(string fileName);             // Get pointer to extension for a filename string (includes dot: '.png')
string GetFileName(string filePath);                  // Get pointer to filename for a path string
string GetFileNameWithoutExt(string filePath);        // Get filename string without extension (uses static string)
string GetDirectoryPath(string filePath);             // Get full path for a given fileName with path (uses static string)
string GetPrevDirectoryPath(string dirPath);          // Get previous directory path for a given path (uses static string)
string GetWorkingDirectory();                         // Get current working directory (uses static string)
string GetApplicationDirectory();                     // Get the directory of the running application (uses static string)
bool ChangeDirectory(string dir);                     // Change working directory, return true on success
bool IsPathFile(string path);                         // Check if a given path is a file or a directory
FilePathList LoadDirectoryFiles(string dirPath);      // Load directory filepaths
FilePathList LoadDirectoryFilesEx(string basePath, string filter, bool scanSubdirs);    // Load directory filepaths with extension filtering and recursive directory scan
void UnloadDirectoryFiles(FilePathList files);        // Unload filepaths
bool IsFileDropped();                                 // Check if a file has been dropped into window
FilePathList LoadDroppedFiles();                      // Load dropped filepaths
void UnloadDroppedFiles(FilePathList files);          // Unload dropped filepaths
long GetFileModTime(string fileName);                 // Get file modification time (last write time)

ReadOnlySpan<byte> CompressData(ReadOnlySpan<byte> data);               // Compress data (DEFLATE algorithm), memory must be MemFree()
ReadOnlySpan<byte> DecompressData(ReadOnlySpan<byte> compData);         // Decompress data (DEFLATE algorithm), memory must be MemFree()
string EncodeDataBase64(ReadOnlySpan<byte> data, out int outputSize);   // Encode data to Base64 string, memory must be MemFree()
ReadOnlySpan<byte> DecodeDataBase64(ReadOnlySpan<byte> data);           // Decode Base64 string data, memory must be MemFree()
```

## AutomationEvent
```cs
void SetBaseFrame(int frame);                                   // Set automation event internal base frame to start recording
void StartRecording();                                          // Start recording automation events (AutomationEventList must be set)
void StopRecording();                                           // Stop recording automation events
void Play();                                                    // Play a recorded automation event
```

## AutomationEventList
```cs
AutomationEventList Load(string fileName);                  // Load automation events list from file, NULL for empty list, capacity = MAX_AUTOMATION_EVENTS
void Unload();                                              // Unload automation events list from file
bool Export(string fileName);                               // Export automation events list as text file
void Set();                                                 // Set automation event list to record to
```

## AudioDevice
```cs
void Init();                                         // Initialize audio device and context
void Close();                                        // Close the audio device and context
bool IsReady();                                      // Check if audio device has been initialized successfully
void SetMasterVolume(float volume);                  // Set master volume (listener)
float GetMasterVolume();                             // Get master volume (listener)
```

## Wave
```cs
Wave Load(string fileName);                                 // Load wave data from file
Wave LoadFromMemory(string fileType, ReadOnlySpan<byte> fileData);    // Load wave from memory buffer, fileType refers to extension: i.e. '.wav'
void UnloadSamples(ReadOnlySpan<float> samples);            // Unload samples data loaded with LoadWaveSamples()
bool IsReady();                                             // Checks if wave data is ready
void Unload();                                              // Unload wave data
bool Export(string fileName);                               // Export wave data to file, returns true on success
bool ExportAsCode(string fileName);                         // Export wave sample data to code (.h), returns true on success

Wave Copy();                                                // Copy a wave to a new wave
void Crop(int initSample, int finalSample);                 // Crop a wave to defined samples range
void Format(int sampleRate, int sampleSize, int channels);  // Convert wave data to desired format
ReadOnlySpan<float> LoadSamples();                          // Load samples data from wave as a 32bit float data array
```

## Sound
```cs
Sound Load(string fileName);                                    // Load sound from file
Sound LoadFromWave(Wave wave);                                  // Load sound from wave data
Sound LoadAlias(Sound source);                                  // Create a new sound that shares the same sample data as the source sound, does not own the sound data
bool IsReady();                                                 // Checks if a sound is ready
void Update(nint data, int sampleCount);                        // Update sound buffer with new data
void Unload();                                                  // Unload sound
void UnloadAlias(Sound alias);                                  // Unload a sound alias (does not deallocate sample data)

void Play();                                                    // Play a sound
void Stop();                                                    // Stop playing a sound
void Pause();                                                   // Pause a sound
void Resume();                                                  // Resume a paused sound
bool IsPlaying();                                               // Check if a sound is currently playing
void SetVolume(float volume);                                   // Set volume for a sound (1.0 is max level)
void SetPitch(float pitch);                                     // Set pitch for a sound (1.0 is base level)
void SetPan(float pan);                                         // Set pan for a sound (0.5 is center)
```

## Music
```cs
Music LoadStream(string fileName);                              // Load music stream from file
Music LoadStreamFromMemory(string fileType, ReadOnlySpan<byte> data);    // Load music stream from data
bool IsReady();                                                 // Checks if a music stream is ready
void UnloadStream();                                            // Unload music stream

void PlayStream();                                              // Start music playing
bool IsStreamPlaying();                                         // Check if music is playing
void UpdateStream();                                            // Updates buffers for music streaming
void StopStream();                                              // Stop music playing
void PauseStream();                                             // Pause music playing
void ResumeStream();                                            // Resume playing paused music
void SeekStream(float position);                                // Seek music to a position (in seconds)
void SetVolume(float volume);                                   // Set volume for music (1.0 is max level)
void SetPitch(float pitch);                                     // Set pitch for a music (1.0 is base level)
void SetPan(float pan);                                         // Set pan for a music (0.5 is center)
float GetTimeLength();                                          // Get music time length (in seconds)
float GetTimePlayed();                                          // Get current music time played (in seconds)
```

## AudioStream
```cs
AudioStream Load(int sampleRate, int sampleSize, int channels);   // Load audio stream (to stream raw audio pcm data)
void SetBufferSizeDefault(int size);                              // Default size for new audio streams
void SetCallback(AudioStream stream, delegate* unmanaged[Cdecl]<void*, uint, void> callback);    // Audio thread callback to request new data
void AttachProcessor(AudioStream stream, delegate* unmanaged[Cdecl]<void*, uint, void> processor);   // Attach audio stream processor to stream, receives the samples as <float>s
void DetachProcessor(AudioStream stream, delegate* unmanaged[Cdecl]<void*, uint, void> processor);   // Detach audio stream processor from stream
void AttachAudioMixedProcessor(delegate* unmanaged[Cdecl]<void*, uint, void> processor);   // Attach audio stream processor to the entire audio pipeline, receives the samples as <float>s
void DetachAudioMixedProcessor(delegate* unmanaged[Cdecl]<void*, uint, void> processor);   // Detach audio stream processor from the entire audio pipeline

bool IsReady();                                                   // Checks if an audio stream is ready
void Unload();                                                    // Unload audio stream and free memory
void Update(ReadOnlySpan<byte> data, int frameCount);             // Update audio stream buffers with data
bool IsProcessed();                                               // Check if any audio stream buffers requires refill

void Play();                       // Play audio stream
void Pause();                      // Pause audio stream
void Resume();                     // Resume audio stream
bool IsPlaying();                  // Check if audio stream is playing
void Stop();                       // Stop audio stream
void SetVolume(float volume);      // Set volume for audio stream (1.0 is max level)
void SetPitch(float pitch);        // Set pitch for audio stream (1.0 is base level)
void SetPan(float pan);            // Set pan for audio stream (0.5 is centered)
```

## ShapeHelper
```cs
void SetShapesTexture(Texture2D texture, Rectangle source);                                        // Set texture and rectangle to be used on shapes drawing

Vector2 GetSplinePointLinear(Vector2 startPos, Vector2 endPos, float t);                           // Get (evaluate) spline point: Linear
Vector2 GetSplinePointBasis(Vector2 p1, Vector2 p2, Vector2 p3, Vector2 p4, float t);              // Get (evaluate) spline point: B-Spline
Vector2 GetSplinePointCatmullRom(Vector2 p1, Vector2 p2, Vector2 p3, Vector2 p4, float t);         // Get (evaluate) spline point: Catmull-Rom
Vector2 GetSplinePointBezierQuad(Vector2 p1, Vector2 c2, Vector2 p3, float t);                     // Get (evaluate) spline point: Quadratic Bezier
Vector2 GetSplinePointBezierCubic(Vector2 p1, Vector2 c2, Vector2 c3, Vector2 p4, float t);        // Get (evaluate) spline point: Cubic Bezier

bool CheckCollisionRecs(Rectangle rec1, Rectangle rec2);                                           // Check collision between two rectangles
bool CheckCollisionCircles(Vector2 center1, float radius1, Vector2 center2, float radius2);        // Check collision between two circles
bool CheckCollisionCircleRec(Vector2 center, float radius, Rectangle rec);                         // Check collision between circle and rectangle
bool CheckCollisionPointRec(Vector2 point, Rectangle rec);                                         // Check if point is inside rectangle
bool CheckCollisionPointCircle(Vector2 point, Vector2 center, float radius);                       // Check if point is inside circle
bool CheckCollisionPointTriangle(Vector2 point, Vector2 p1, Vector2 p2, Vector2 p3);               // Check if point is inside a triangle
bool CheckCollisionPointPoly(Vector2 point, Span<Vector2> points);                                 // Check if point is within a polygon described by array of vertices
bool CheckCollisionLines(Vector2 startPos1, Vector2 endPos1, Vector2 startPos2, Vector2 endPos2, ref Vector2 collisionPoint);    // Check the collision between two lines defined by two points each, returns collision point by reference
bool CheckCollisionPointLine(Vector2 point, Vector2 p1, Vector2 p2, int threshold);                // Check if point belongs to line created between two points [p1] and [p2] with defined margin in pixels [threshold]
Rectangle GetCollisionRec(Rectangle rec1, Rectangle rec2);                                         // Get collision rectangle for two rectangles collision
```

## Image
```cs
Image Load(string fileName);                                                                       // Load image from file into CPU memory (RAM)
Image LoadRaw(string fileName, int width, int height, int format, int headerSize);                 // Load image from RAW file data
Image LoadSvg(string fileName, int width, int height);                                             // Load image from SVG file data or string with specified size
Image LoadAnim(string fileName, out int frames);                                                   // Load image sequence from file (frames appended to image.data)
Image LoadFromMemory(string fileType, ReadOnlySpan<byte> fileData);                                // Load image from memory buffer, fileType refers to extension: i.e. '.png'
Image LoadFromTexture(Texture2D texture);                                                          // Load image from GPU texture data
Image LoadFromScreen();                                                                            // Load image from screen buffer and (screenshot)
bool IsReady();                                                                                    // Check if an image is ready
void Unload();                                                                                     // Unload image from CPU memory (RAM)
bool Export(string fileName);                                                                      // Export image data to file, returns true on success
string ExportToMemory(string fileType, out int fileSize);                                          // Export image to memory buffer
bool ExportAsCode(string fileName);                                                                // Export image as code file defining an array of bytes, returns true on success

Image GenColor(int width, int height, Color color);                                           // Generate image: plain color
Image GenGradientLinear(int width, int height, int direction, Color start, Color end);        // Generate image: linear gradient, direction in degrees [0..360], 0=Vertical gradient
Image GenGradientRadial(int width, int height, float density, Color inner, Color outer);      // Generate image: radial gradient
Image GenGradientSquare(int width, int height, float density, Color inner, Color outer);      // Generate image: square gradient
Image GenChecked(int width, int height, int checksX, int checksY, Color col1, Color col2);    // Generate image: checked
Image GenWhiteNoise(int width, int height, float factor);                                     // Generate image: white noise
Image GenPerlinNoise(int width, int height, int offsetX, int offsetY, float scale);           // Generate image: perlin noise
Image GenCellular(int width, int height, int tileSize);                                       // Generate image: cellular algorithm, bigger tileSize means bigger cells
Image GenText(int width, int height, string text);                                            // Generate image: grayscale image from text data

Image Copy();                                                                      // Create an image duplicate (useful for transformations)
Image FromImage(Rectangle rec);                                                  // Create an image from another image piece
Image Text(string text, int fontSize, Color color);                                           // Create an image from text (default font)
Image TextEx(Font font, string text, float fontSize, float spacing, Color tint);              // Create an image from text (custom sprite font)
void UnloadColors(ReadOnlySpan<Color> colors);                                           // Unload color data loaded with LoadImageColors()
void UnloadPalette(ReadOnlySpan<Color> colors);                                          // Unload colors palette loaded with LoadImagePalette()
void FromFormat(int newFormat);                                              // Convert image data to desired format
void ToPOT(Color fill);                                                      // Convert image to POT (power-of-two)
void Crop(Rectangle crop);                                                   // Crop an image to a defined rectangle
void CropAlpha(float threshold);                                             // Crop image depending on alpha value
void ClearAlpha(Color color, float threshold);                               // Clear alpha channel to desired color
void AlphaMask(Image alphaMask);                                             // Apply alpha mask to image
void AlphaPremultiply();                                                       // Premultiply alpha channel
void BlurGaussian(int blurSize);                                             // Apply Gaussian blur using a box blur approximation
void KernelConvolution(Span<float> kernel)                                                    // Apply custom square convolution kernel to image
void Resize(int newWidth, int newHeight);                                    // Resize image (Bicubic scaling algorithm)
void ResizeNN(int newWidth,int newHeight);                                   // Resize image (Nearest-Neighbor scaling algorithm)
void ResizeCanvas(int newWidth, int newHeight, int offsetX, int offsetY, Color fill);    // Resize canvas and fill with color
void GenMipmaps();                                                             // Compute all mipmap levels for a provided image
void Dither(int rBpp, int gBpp, int bBpp, int aBpp);                         // Dither image data to 16bpp or lower (Floyd-Steinberg dithering)
void FlipVertical();                                                           // Flip image vertically
void FlipHorizontal();                                                         // Flip image horizontally
void Rotate(int degrees);                                                    // Rotate image by input angle in degrees (-359 to 359)
void RotateCW();                                                               // Rotate image clockwise 90deg
void RotateCCW();                                                              // Rotate image counter-clockwise 90deg
void TintColor(Color color);                                                 // Modify image color: tint
void InvertColor();                                                            // Modify image color: invert
void GrayscaleColor();                                                         // Modify image color: grayscale
void ColorContrast(float contrast);                                          // Modify image color: contrast (-100 to 100)
void ColorBrightness(int brightness);                                        // Modify image color: brightness (-255 to 255)
void ReplaceColor(Color color, Color replace);                               // Modify image color: replace color
Color* LoadColors();                                                               // Load color data from image as a Color array (RGBA - 32bit)
Color* LoadPalette(int maxPaletteSize, int* colorCount);                         // Load colors palette from image as a Color array (RGBA - 32bit)
Rectangle GetAlphaBorder(float threshold);                                       // Get image alpha border rectangle
Color GetColor(int x, int y);                                                    // Get image pixel color at (x, y) position

void ClearBackground(Color color);                                             // Clear image background with given color
void DrawPixel(int posX, int posY, Color color);                               // Draw pixel within an image
void DrawPixelV(Vector2 position, Color color);                                // Draw pixel within an image (Vector version)
void DrawLine(int startPosX, int startPosY, int endPosX, int endPosY, Color color);    // Draw line within an image
void DrawLineV(Vector2 start, Vector2 end, Color color);                       // Draw line within an image (Vector version)
void DrawCircle(int centerX, int centerY, int radius, Color color);            // Draw a filled circle within an image
void DrawCircleV(Vector2 center, int radius, Color color);                     // Draw a filled circle within an image (Vector version)
void DrawCircleLines(int centerX, int centerY, int radius, Color color);       // Draw circle outline within an image
void DrawCircleLinesV(Vector2 center, int radius, Color color);                // Draw circle outline within an image (Vector version)
void DrawRectangle(int posX, int posY, int width, int height, Color color);    // Draw rectangle within an image
void DrawRectangleV(Vector2 position, Vector2 size, Color color);              // Draw rectangle within an image (Vector version)
void DrawRectangleRec(Rectangle rec, Color color);                             // Draw rectangle within an image
void DrawRectangleLines(Rectangle rec, int thick, Color color);                // Draw rectangle lines within an image
void Draw(Image src, Rectangle srcRec, Rectangle dstRec, Color tint);          // Draw a source image within a destination image (tint applied to source)
void DrawText(string text, int posX, int posY, int fontSize, Color color);     // Draw text (using default font) within an image (destination)
void DrawTextEx(Font font, string text, Vector2 position, float fontSize, float spacing, Color tint);    // Draw text (custom sprite font) within an image (destination)
```

## Texture
```cs
Texture2D Load(strin fileName);                                                 // Load texture from file into GPU memory (VRAM)
Texture2D LoadFromImage(Image image);                                           // Load texture from image data
Texture2D LoadCubemap(Image image, int layout);                                 // Load cubemap from image, multiple image cubemap layouts supported
bool IsReady();                                                                 // Check if a texture is ready
void Unload();                                                                  // Unload texture from GPU memory (VRAM)
void Update(nint pixels);                                                       // Update GPU texture with new data
void UpdateRec(Rectangle rec, nint pixels);                                     // Update GPU texture rectangle with new data

void GenMipmaps();                                                              // Generate GPU mipmaps for a texture
void SetFilter(int filter);                                                     // Set texture scaling filter mode
void SetWrap(int wrap);                                                         // Set texture wrapping mode
```

## RenderTexture
```cs
RenderTexture2D Load(int width, int height);                                    // Load texture for rendering (framebuffer)
bool IsReady();                                                                 // Check if a render texture is ready
void Unload();                                                                  // Unload render texture from GPU memory (VRAM)
```

## Color
```cs
bool IsEqual(Color col1, Color col2)                             // Check if two colors are equal.
Color Fade(Color color, float alpha);                            // Get color with alpha applied, alpha goes from 0.0f to 1.0f
int ToInt(Color color);                                          // Get hexadecimal value for a Color
Vector4 Normalize(Color color);                                  // Get Color normalized as float [0..1]
Color FromNormalized(Vector4 normalized);                        // Get Color from normalized values [0..1]
Vector3 ToHSV(Color color);                                      // Get HSV values for a Color, hue [0..360], saturation/value [0..1]
Color FromHSV(float hue, float saturation, float value);         // Get a Color from HSV values, hue [0..360], saturation/value [0..1]
Color Tint(Color color, Color tint);                             // Get color multiplied with another color
Color Brightness(Color color, float factor);                     // Get color with brightness correction, brightness factor goes from -1.0f to 1.0f
Color Contrast(Color color, float contrast);                     // Get color with contrast correction, contrast values between -1.0f and 1.0f
Color Alpha(Color color, float alpha);                           // Get color with alpha applied, alpha goes from 0.0f to 1.0f
Color AlphaBlend(Color dst, Color src, Color tint);              // Get src alpha-blended into dst color with tint
Color FromHex(int hexValue);                                     // Get Color structure from hexadecimal value
Color GetPixelColor(nint srcPtr, int format);                    // Get Color from a source pixel pointer of certain format
void SetPixelColor(nint dstPtr, Color color, int format);        // Set color formatted into destination pixel pointer
int GetPixelDataSize(int width, int height, int format);         // Get pixel data size in bytes for certain format
```

## Font
```cs
Font GetDefault();                                                                // Get the default Font
Font Load(string fileName);                                                       // Load font from file into GPU memory (VRAM)
Font LoadEx(string fileName, int fontSize, ReadOnlySpan<int> codepoints);         // Load font from file with extended parameters, use NULL for codepoints and 0 for codepointCount to load the default character set
Font LoadFromImage(Image image, Color key, int firstChar);                        // Load font from Image (XNA style)
Font LoadFromMemory(string fileType, ReadOnlySpan<byte> fileData, int fontSize, ReadOnlySpan<int> codepoints);   // Load font from memory buffer, fileType refers to extension: i.e. '.ttf'
ReadOnlySpan<GlyphInfo> LoadData(ReadOnlySpan<byte> fileData, int fontSize, ReadOnlySpan<int> codepoints, int type);   // Load font data for further use
Image GenImageAtlas(ReadOnlySpan<GlyphInfo> glyphs, ReadOnlySpan<Rectangle> glyphRecs, int fontSize, int padding, int packMethod);   // Generate image font atlas using chars info
void UnloadData(ReadOnlySpan<GlyphInfo> glyphs, int glyphCount);       // Unload font chars info data (RAM)
bool IsReady();                                                          // Check if a font is ready
void Unload();                                                         // Unload font from GPU memory (VRAM)
bool ExportAsCode(string fileName);                                    // Export font as code file, returns true on success
int GetGlyphIndex(int codepoint);                                       // Get glyph index position in font for a codepoint (unicode character), fallback to '?' if not found
GlyphInfo GetGlyphInfo(int codepoint);                                  // Get glyph font info data for a codepoint (unicode character), fallback to '?' if not found
Rectangle GetGlyphAtlasRec(int codepoint);                              // Get glyph rectangle in font atlas for a codepoint (unicode character), fallback to '?' if not found
```

## TextManager
```cs
string LoadUTF8(ReadOnlySpan<int> codepoints);                   // Load UTF-8 text encoded from codepoints array
void UnloadUTF8(string text);                                   // Unload UTF-8 text encoded from codepoints array
ReadOnlySpan<int> LoadCodepoints(string text, out int count);                // Load all codepoints from a UTF-8 text string, codepoints count returned by parameter
void UnloadCodepoints(ReadOnlySpan<int> codepoints);                         // Unload codepoints data from memory
int GetCodepointCount(string text);                             // Get total number of codepoints in a UTF-8 encoded string
int GetCodepoint(string text, out int codepointSize);           // Get next codepoint in a UTF-8 encoded string, 0x3f('?') is returned on failure
int GetCodepointNext(string text, out int codepointSize);       // Get next codepoint in a UTF-8 encoded string, 0x3f('?') is returned on failure
int GetCodepointPrevious(string text, out int codepointSize);   // Get previous codepoint in a UTF-8 encoded string, 0x3f('?') is returned on failure
string CodepointToUTF8(int codepoint, out int utf8Size);        // Encode one codepoint into UTF-8 byte array (array length returned as parameter)

void SetTextLineSpacing(int spacing);                              // Set vertical line spacing when drawing with line-breaks
int MeasureText(string text, int fontSize);                        // Measure string width for default font
Vector2 MeasureTextEx(string text, float fontSize, float spacing); // Measure string size for Font
int TextCopy(string dst, string src);                              // Copy one string to another, returns bytes copied
bool TextIsEqual(string text1, string text2);                      // Check if two text string are equal
int TextLength(string text);                                       // Get text length, checks for '\0' ending
string TextFormat(string text);                                    // Text formatting with variables (sprintf() style)
string TextSubtext(string text, int position, int length);         // Get a piece of a text string
string TextReplace(string text, string replace, string by);        // Replace text string (WARNING: memory must be freed!)
string TextInsert(string text, string insert, int position);       // Insert text in a position (WARNING: memory must be freed!)
string TextJoin(string[] textList, string delimiter);              // Join text strings with delimiter
string[] TextSplit(string text, string delimiter);                 // Split text into multiple strings
void TextAppend(string text, string append, out int position);     // Append text at specific position and move cursor!
int TextFindIndex(string text, string find);                       // Find first text occurrence within a string
string TextToUpper(string text);                                   // Get upper case version of provided string
string TextToLower(string text);                                   // Get lower case version of provided string
string TextToPascal(string text);                                  // Get Pascal case notation version of provided string
int TextToInteger(string text);                                    // Get integer value from text (negative values not supported)
```

## Mesh
```cs
Mesh GenPoly(int sides, float radius);                                            // Generate polygonal mesh
Mesh GenPlane(float width, float length, int resX, int resZ);                     // Generate plane mesh (with subdivisions)
Mesh GenCube(float width, float height, float length);                            // Generate cuboid mesh
Mesh GenSphere(float radius, int rings, int slices);                              // Generate sphere mesh (standard sphere)
Mesh GenHemiSphere(float radius, int rings, int slices);                          // Generate half-sphere mesh (no bottom cap)
Mesh GenCylinder(float radius, float height, int slices);                         // Generate cylinder mesh
Mesh GenCone(float radius, float height, int slices);                             // Generate cone/pyramid mesh
Mesh GenTorus(float radius, float size, int radSeg, int sides);                   // Generate torus mesh
Mesh GenKnot(float radius, float size, int radSeg, int sides);                    // Generate trefoil knot mesh
Mesh GenHeightmap(Image heightmap, Vector3 size);                                 // Generate heightmap mesh from image data
Mesh GenCubicmap(Image cubicmap, Vector3 cubeSize);                               // Generate cubes-based map mesh from image data

void Upload(bool dynamic);                                                        // Upload mesh vertex data in GPU and provide VAO/VBO ids
void UpdateBuffer(int index, nint data, int dataSize, int offset);                // Update mesh vertex data in GPU for a specific buffer index
void Unload();                                                                    // Unload mesh data from CPU and GPU
bool Export(string fileName);                                                     // Export mesh data to file, returns true on success
BoundingBox GetBoundingBox();                                                     // Compute mesh bounding box limits
void GenTangents();                                                               // Compute mesh tangents
```

## Model
```cs
Model Load(string fileName);                                          // Load model from files (meshes and materials)
Model LoadFromMesh(Mesh mesh);                                        // Load model from generated mesh (default material)
bool IsReady();                                                       // Check if a model is ready
void Unload();                                                        // Unload model (including meshes) from memory (RAM and/or VRAM)
BoundingBox GetBoundingBox();                                         // Compute model bounding box limits (considers all meshes)
void SetMeshMaterial(int meshId, int materialId);                     // Set material for a mesh
void SetMaterialShader(int materialIndex, Shader shader);                                     // Sets the shader for a specific material in the model.
void SetMaterialTexture(int materialIndex, MaterialMapIndex mapIndex, Texture2D texture);     // Sets the texture of a material map in a model.
void SetMaterialColor(int materialIndex, MaterialMapIndex mapIndex, Color color);             // Sets the color of a material map for a specific model.
void SetMaterialValue(int materialIndex, MaterialMapIndex mapIndex, float value);             // Sets the value of a material map in a model.

bool CheckCollisionSpheres(Vector3 center1, float radius1, Vector3 center2, float radius2);   // Check collision between two spheres
bool CheckCollisionBoxes(BoundingBox box1, BoundingBox box2);                                 // Check collision between two bounding boxes
bool CheckCollisionBoxSphere(BoundingBox box, Vector3 center, float radius);                  // Check collision between box and sphere
RayCollision GetRayCollisionSphere(Ray ray, Vector3 center, float radius);                    // Get collision info between ray and sphere
RayCollision GetRayCollisionBox(Ray ray, BoundingBox box);                                    // Get collision info between ray and box
RayCollision GetRayCollisionMesh(Ray ray, Mesh mesh, Matrix4x4 transform);                    // Get collision info between ray and mesh
RayCollision GetRayCollisionTriangle(Ray ray, Vector3 p1, Vector3 p2, Vector3 p3);            // Get collision info between ray and triangle
RayCollision GetRayCollisionQuad(Ray ray, Vector3 p1, Vector3 p2, Vector3 p3, Vector3 p4);    // Get collision info between ray and quad
```

## ModelAnimation
```cs
ReadOnlySpan<ModelAnimation> Load(string fileName);                               // Load model animations from file
void UnloadAnimations(ReadOnlySpan<ModelAnimation> animations, int animCount);    // Unload animation array data
void Update(Model model, int frame);                                              // Update model animation pose
bool IsValid(Model model);                                                        // Check model animation skeleton match
void Unload();                                                                    // Unload animation data
```

## Material
```cs
ReadOnlySpan<Material> LoadMaterials(string fileName);                          // Load materials from model file
Material LoadDefault();                                                         // Load default material (Supports: DIFFUSE, SPECULAR, NORMAL maps)
bool IsReady();                                                                 // Check if a material is ready
void Unload();                                                                  // Unload material from GPU memory (VRAM)
void SetShader(MaterialMapIndex mapIndex, Shader shader);                       // Set the shader for a material.
void SetTexture(MaterialMapIndex mapIndex, Texture2D texture);                  // Sets the texture for a specific material map.
void SetColor(MaterialMapIndex mapIndex, Color color);                          // Sets the color of a specific material map.
void SetValue(MaterialMapIndex mapIndex, float value);                          // Sets the value of a specific map in a material.
```

## Structs
```cs
struct AudioStream                                    // AudioStream, custom audio stream
struct Music                                          // Music, audio stream, anything longer than ~10 seconds should be streamed
struct Sound                                          // Sound
struct Wave                                           // Wave, audio wave data

struct AutomationEvent                                // Automation event
struct AutomationEventList                            // Automation event list

struct Camera2D                                       // Camera2D, defines position/orientation in 2d space
struct Camera3D                                       // Camera, defines position/orientation in 3d space

struct BoundingBox                                    // BoundingBox
struct Ray                                            // Ray, ray for raycasting
struct RayCollision                                   // RayCollision, ray hit information

struct Font                                           // Font, font texture and GlyphInfo array data
struct GlyphInfo                                      // GlyphInfo, font characters glyphs info

struct BoneInfo                                       // Bone, skeletal animation bone
struct Mesh                                           // Mesh, vertex data and vao/vbo
struct Model                                          // Model, meshes, materials and animation data
struct ModelAnimation                                 // ModelAnimation

struct FilePathList                                   // File path list

struct Image                                          // Image, pixel data stored in CPU memory (RAM)

struct Material                                       // Material, includes shader and maps
struct MaterialMap                                    // MaterialMap

struct Color                                          // Color, 4 components, R8G8B8A8 (32bit)
struct Transform                                      // Transform, vectex transformation data

struct DrawCall                                       // DrawCall
struct RenderBatch                                    // RenderBatch
struct VertexBuffer                                   // VertexBuffer

struct Shader                                         // Shader

struct Texture2D                                      // Texture, tex data stored in GPU memory (VRAM)

struct NPatchInfo                                     // NPatchInfo, n-patch layout info
struct RenderTexture2D                                // RenderTexture, fbo for texture rendering

struct VrDeviceInfo                                   // VrDeviceInfo, Head-Mounted-Display device parameters
struct VrStereoConfig                                 // VrStereoConfig, VR stereo rendering configuration for simulator
```

## Enums
```cs
enum AutomationEventType

enum CameraMode
enum CameraProjection

enum FontType

enum PixelFormat

enum GamepadAxis
enum GamepadButton
enum Gesture
enum MouseButton 
enum KeyboardKey
enum MouseButton
enum MouseCursor

enum TraceLogLevel

enum MaterialMapIndex

enum FramebufferAttachTextureType
enum FramebufferAttachType

enum DrawMode
enum GlVersion
enum MatrixMode

enum ShaderAttributeDataType
enum ShaderLocationIndex
enum ShaderUniformDataType

enum CubemapLayout
enum TextureFilter
enum TextureWrap

enum BlendMode
enum NPatchLayout

enum ConfigFlags
```

## Colors
```cs
Color LightGray = new Color(200, 200, 200, 255);    // Light Gray
Color Gray = new Color(130, 130, 130, 255);         // Gray
Color DarkGray = new Color(80, 80, 80, 255);        // Dark Gray
Color Yellow = new Color(253, 249, 0, 255);         // Yellow
Color Gold = new Color(255, 203, 0, 255);           // Gold
Color Orange = new Color(255, 161, 0, 255);         // Orange
Color Pink = new Color(255, 109, 194, 255);         // Pink
Color Red = new Color(230, 41, 55, 255);            // Red
Color Maroon = new Color(190, 33, 55, 255);         // Maroon
Color Green = new Color(0, 228, 48, 255);           // Green
Color Lime = new Color(0, 158, 47, 255);            // Lime
Color DarkGreen = new Color(0, 117, 44, 255);       // Dark Green
Color SkyBlue = new Color(102, 191, 255, 255);      // Sky Blue
Color Blue = new Color(0, 121, 241, 255);           // Blue
Color DarkBlue = new Color(0, 82, 172, 255);        // Dark Blue
Color Purple = new Color(200, 122, 255, 255);       // Purple
Color Violet = new Color(135, 60, 190, 255);        // Violet
Color DarkPurple = new Color(112, 31, 126, 255);    // Dark Purple
Color Beige = new Color(211, 176, 131, 255);        // Beige
Color Brown = new Color(127, 106, 79, 255);         // Brown
Color DarkBrown = new Color(76, 63, 47, 255);       // Dark Brown

Color White = new Color(255, 255, 255, 255);        // White
Color Black = new Color(0, 0, 0, 255);              // Black
Color Blank = new Color(0, 0, 0, 0);                // Blank (Transparent)
Color Magenta = new Color(255, 0, 255, 255);        // Magenta
Color RayWhite = new Color(245, 245, 245, 255);     // My own White (raylib logo)
```