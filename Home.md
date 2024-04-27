

Cheatsheet
==========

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
    void SetIcons(Image* images, int count);              // Set icon for window (multiple images, RGBA 32bit, only PLATFORM_DESKTOP)
    void SetTitle(string title);                          // Set title for window (only PLATFORM_DESKTOP and PLATFORM_WEB)
    void SetPosition(int x, int y);                       // Set window position on screen (only PLATFORM_DESKTOP)
    void SetMonitor(int monitor);                         // Set monitor for the current window
    void SetMinSize(int width, int height);               // Set window minimum dimensions (for FLAG_WINDOW_RESIZABLE)
    void SetMaxSize(int width, int height);               // Set window maximum dimensions (for FLAG_WINDOW_RESIZABLE)
    void SetSize(int width, int height);                  // Set window dimensions
    void SetOpacity(float opacity);                       // Set window opacity [0.0f..1.0f] (only PLATFORM_DESKTOP)
    void SetFocused();                                    // Set window focused (only PLATFORM_DESKTOP)
    void* GetHandle();                                    // Get native window handle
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
    Vector2 GetWindowPosition();                          // Get window position XY on monitor
    Vector2 GetWindowScaleDPI();                          // Get window scale DPI factor
    string GetMonitorName(int monitor);                   // Get the human-readable, UTF-8 encoded name of the specified monitor
    void SetClipboardText(string text);                   // Set clipboard text content
    string GetClipboardText();                            // Get clipboard text content
    void EnableEventWaiting();                            // Enable waiting for events on EndDrawing(), no automatic event polling
    void DisableEventWaiting();                           // Disable waiting for events on EndDrawing(), automatic events polling
```

## Cursor
```cs
    void Show();                                         // Shows cursor
    void Hide();                                         // Hides cursor
    bool IsHidden();                                     // Check if cursor is not visible
    void Enable();                                       // Enables cursor (unlock cursor)
    void Disable();                                      // Disables cursor (lock cursor)
    bool IsOnScreen();                                   // Check if cursor is on the screen
```