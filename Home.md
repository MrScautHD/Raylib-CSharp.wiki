

Cheatsheet
==========

## Window
```cs 
    void Init(int width, int height, string title);           // Initialize window and OpenGL context
    void Close();                                             // Close window and unload OpenGL context
    bool ShouldClose();                                       // Check if application should close (KEY_ESCAPE pressed or windows close icon clicked)
    bool IsReady();                                           // Check if window has been initialized successfully
    bool IsFullscreen();                                      // Check if window is currently fullscreen
    bool IsHidden();                                          // Check if window is currently hidden (only PLATFORM_DESKTOP)
    bool IsMinimized();                                       // Check if window is currently minimized (only PLATFORM_DESKTOP)
    bool IsMaximized();                                       // Check if window is currently maximized (only PLATFORM_DESKTOP)
    bool IsFocused();                                         // Check if window is currently focused (only PLATFORM_DESKTOP)
    bool IsResized();                                         // Check if window has been resized last frame
    bool IsState(ConfigFlag flag);                            // Check if one specific window flag is enabled
    void SetState(ConfigFlag flags);                          // Set window configuration state using flags (only PLATFORM_DESKTOP)
    void ClearState(ConfigFlag flags);                        // Clear window configuration state flags
    void ToggleFullscreen();                                  // Toggle window state: fullscreen/windowed (only PLATFORM_DESKTOP)
    void ToggleBorderless();                                  // Toggle window state: borderless windowed (only PLATFORM_DESKTOP)
    void Maximize();                                          // Set window state: maximized, if resizable (only PLATFORM_DESKTOP)
    void Minimize();                                          // Set window state: minimized, if resizable (only PLATFORM_DESKTOP)
    void Restore();                                           // Set window state: not minimized/maximized (only PLATFORM_DESKTOP)
    void SetIcon(Image image);                                // Set icon for window (single image, RGBA 32bit, only PLATFORM_DESKTOP)
    void SetIcons(Image* images, int count);                  // Set icon for window (multiple images, RGBA 32bit, only PLATFORM_DESKTOP)
    void SetTitle(string title);                              // Set title for window (only PLATFORM_DESKTOP and PLATFORM_WEB)
    void SetPosition(int x, int y);                           // Set window position on screen (only PLATFORM_DESKTOP)
    void SetMonitor(int monitor);                             // Set monitor for the current window
    void SetMinSize(int width, int height);                   // Set window minimum dimensions (for FLAG_WINDOW_RESIZABLE)
    void SetMaxSize(int width, int height);                   // Set window maximum dimensions (for FLAG_WINDOW_RESIZABLE)
    void SetSize(int width, int height);                      // Set window dimensions
    void SetOpacity(float opacity);                           // Set window opacity [0.0f..1.0f] (only PLATFORM_DESKTOP)
    void SetFocused();                                        // Set window focused (only PLATFORM_DESKTOP)
    void* GetHandle();                                        // Get native window handle
    int GetScreenWidth();                                     // Get current screen width
    int GetScreenHeight();                                    // Get current screen height
    int GetRenderWidth();                                     // Get current render width (it considers HiDPI)
    int GetRenderHeight();                                    // Get current render height (it considers HiDPI)
    int GetMonitorCount();                                    // Get number of connected monitors
    int GetCurrentMonitor();                                  // Get current connected monitor
    Vector2 GetMonitorPosition(int monitor);                  // Get specified monitor position
    int GetMonitorWidth(int monitor);                         // Get specified monitor width (current video mode used by monitor)
    int GetMonitorHeight(int monitor);                        // Get specified monitor height (current video mode used by monitor)
    int GetMonitorPhysicalWidth(int monitor);                 // Get specified monitor physical width in millimetres
    int GetMonitorPhysicalHeight(int monitor);                // Get specified monitor physical height in millimetres
    int GetMonitorRefreshRate(int monitor);                   // Get specified monitor refresh rate
    Vector2 GetWindowPosition();                              // Get window position XY on monitor
    Vector2 GetWindowScaleDPI();                              // Get window scale DPI factor
    string GetMonitorName(int monitor);                       // Get the human-readable, UTF-8 encoded name of the specified monitor
    void SetClipboardText(string text);                       // Set clipboard text content
    string GetClipboardText();                                // Get clipboard text content
    void EnableEventWaiting();                                // Enable waiting for events on EndDrawing(), no automatic event polling
    void DisableEventWaiting();                               // Disable waiting for events on EndDrawing(), automatic events polling
```

## Cursor
```cs
    void Show();                                             // Shows cursor
    void Hide();                                             // Hides cursor
    bool IsHidden();                                         // Check if cursor is not visible
    void Enable();                                           // Enables cursor (unlock cursor)
    void Disable();                                          // Disables cursor (lock cursor)
    bool IsOnScreen();                                       // Check if cursor is on the screen
```

## Input
```cs
    bool IsKeyPressed(KeyboardKey key);                       // Check if a key has been pressed once
    bool IsKeyPressedRepeat(KeyboardKey key);                 // Check if a key has been pressed again (Only PLATFORM_DESKTOP)
    bool IsKeyDown(KeyboardKey key);                          // Check if a key is being pressed
    bool IsKeyReleased(KeyboardKey key);                      // Check if a key has been released once
    bool IsKeyUp(KeyboardKey key);                            // Check if a key is NOT being pressed
    KeyboardKey GetKeyPressed();                              // Get key pressed (keycode), call it multiple times for keys queued, returns 0 when the queue is empty
    int GetCharPressed();                                     // Get char pressed (unicode), call it multiple times for chars queued, returns 0 when the queue is empty
    void SetExitKey(KeyboardKey key);                         // Set a custom key to exit program (default is ESC)
    bool IsGamepadAvailable(int gamepad);                     // Check if a gamepad is available
    string GetGamepadName(int gamepad);                       // Get gamepad internal name id
    bool IsGamepadButtonPressed(int gamepad, GamepadButton button);    // Check if a gamepad button has been pressed once
    bool IsGamepadButtonDown(int gamepad, GamepadButton button);       // Check if a gamepad button is being pressed
    bool IsGamepadButtonReleased(int gamepad, GamepadButton button);   // Check if a gamepad button has been released once
    bool IsGamepadButtonUp(int gamepad, GamepadButton button);         // Check if a gamepad button is NOT being pressed
    int GetGamepadButtonPressed();                            // Get the last gamepad button pressed
    int GetGamepadAxisCount(int gamepad);                     // Get gamepad axis count for a gamepad
    float GetGamepadAxisMovement(int gamepad, int axis);      // Get axis movement value for a gamepad axis
    int SetGamepadMappings(string mappings);                  // Set internal gamepad mappings (SDL_GameControllerDB)
    bool IsMouseButtonPressed(MouseButton button);            // Check if a mouse button has been pressed once
    bool IsMouseButtonDown(MouseButton button);               // Check if a mouse button is being pressed
    bool IsMouseButtonReleased(MouseButton button);           // Check if a mouse button has been released once
    bool IsMouseButtonUp(MouseButton button);                 // Check if a mouse button is NOT being pressed
    int GetMouseX();                                          // Get mouse position X
    int GetMouseY();                                          // Get mouse position Y
    Vector2 GetMousePosition();                               // Get mouse position XY
    Vector2 GetMouseDelta();                                  // Get mouse delta between frames
    void SetMousePosition(int x, int y);                      // Set mouse position XY
    void SetMouseOffset(int offsetX, int offsetY);            // Set mouse offset
    void SetMouseScale(float scaleX, float scaleY);           // Set mouse scaling
    float GetMouseWheelMove();                                // Get mouse wheel movement for X or Y, whichever is larger
    Vector2 GetMouseWheelMoveV();                             // Get mouse wheel movement for both X and Y
    void SetMouseCursor(MouseCursor cursor);                  // Set mouse cursor
    int GetTouchX();                                          // Get touch position X for touch point 0 (relative to screen size)
    int GetTouchY();                                          // Get touch position Y for touch point 0 (relative to screen size)
    Vector2 GetTouchPosition(int index);                      // Get touch position XY for a touch point index (relative to screen size)
    int GetTouchPointId(int index);                           // Get touch point identifier for given index
    int GetTouchPointCount();                                 // Get number of touch points
    void PollInputEvents();                                   // Register all input events
```