# Overview

The Group 17 GUI module provides a complete, SDL2-based rendering and interaction system for the game. It is organized into six classes that together form a layered architecture:

- **GameView**: SDL window and renderer lifecycle management
- **ImageManager**: Texture loading, caching, and drawing
- **ImageGrid**: Tile-map grid backed by image names
- **Text**: Styled UTF-8 text rendering via SDL_ttf
- **Menu**: Navigable option list with keyboard and callback support
- **ErrorManager**: Error reporting (GUI popup + terminal)

The Game class (core module) orchestrates all of these components, wiring them together through a state machine that drives the main loop.

---

# Game

Game is the top-level orchestrator. It owns a GameView, both Menu instances, two Text objects, an ImageManager, two ImageGrid tile maps, and the world objects (OverWorld, DungeonWorld (acting as temporary placeholders for the real World classes)).

### Constructor

```cpp
Game(const std::string& title = "Slay the Dungeon",
     int width = 800, int height = 600);
```

### Public Methods

| Method Signature | Description |
|---|---|
| `bool Initialize()` | Initialize SDL via GameView, load all textures, build worlds, set up menus. Returns false on any failure. |
| `void Run()` | Enter the main game loop. Blocks until the game reaches QUIT state or the window is closed. |
| `void Quit()` | Signal the loop to stop on the next iteration. |
| `std::shared_ptr<GameView> GetGameView() const` | Return the shared GameView for external SDL operations. |
| `GameState GetState() const` | Return the current state machine state. |

### GameState Enum

```cpp
enum class GameState {
    MAIN_MENU,
    OVERWORLD,  // Flat grass world
    DUNGEON,    // BSP-generated dungeon
    PAUSED,     // Overlay over previous state
    SETTINGS,   // Placeholder
    QUIT
};
```

### State Transitions

Transitions are triggered by menu callbacks or keyboard events. The rules are:

- Main Menu → Overworld: select "New Game"
- Any gameplay state → Paused: press ESC
- Paused → previous state: select "Resume"
- Paused → Main Menu: select "Quit to Main Menu"
- Main Menu → QUIT: select "Quit"

### Render Pipeline (per frame)

The loop follows a fixed pattern each tick:

```cpp
HandleEvents();        // SDL event polling → input dispatch
Update<State>();       // Logic update (agents, camera)
mGameView->Clear();    // Clear back buffer
Render<State>();       // Draw world / menus / HUD
mGameView->Present();  // Swap buffers
```

Rendering layers in the Overworld (lowest to highest):

- Layer 0: Tile background (`ImageGrid::DrawViewport`)
- Layer 1: Items/objects on ground (reserved)
- Layer 2: Agent sprites (`ImageManager::DrawImage` per agent)
- Layer 3: Player sprite
- Layer 4: HUD / UI overlay (reserved)

---

# GameView

GameView encapsulates the SDL window and its associated renderer. It is the first object initialized by Game and the last to be shut down. All other rendering operations ultimately target the SDL_Renderer that GameView owns.

### Constructor

```cpp
GameView(const std::string& title = "Slay the Dungeon",
         int width = 800,
         int height = 600);
```

| Parameter | Type | Description |
|---|---|---|
| `title` | `const std::string&` | Window title bar text |
| `width` | `int` | Initial window width in pixels (default 800) |
| `height` | `int` | Initial window height in pixels (default 600) |

### Public Methods

| Method Signature | Description |
|---|---|
| `bool Initialize()` | Create the SDL window and hardware-accelerated renderer. Must be called before any other method. Returns false on failure, printing the SDL error to stderr. |
| `void Clear()` | Set the draw color to the default background (RGB 30,30,30) and clear the back buffer. Call at the start of each frame. |
| `void Present()` | Swap back and front buffers, displaying the rendered frame. Call at the end of each frame. |
| `void Shutdown()` | Destroy the renderer and window, then call SDL_Quit(). Safe to call multiple times. |
| `bool IsReady() const` | Return true if both the window and renderer are non-null and ready for use. |
| `SDL_Window* GetWindow() const` | Return the raw SDL_Window pointer. Required by `ErrorManager::SetWindow()`. |
| `SDL_Renderer* GetRenderer() const` | Return the raw SDL_Renderer pointer. Pass this to ImageManager, Text, and Menu. |
| `int GetWidth() const` | Return the window width in pixels. |
| `int GetHeight() const` | Return the window height in pixels. |

---

# ImageManager

ImageManager provides a named texture cache. Images are loaded once from disk, converted to GPU textures, and stored by a string key. Rendering operations look up textures by name and blit them to the active renderer.

### Constructor

```cpp
explicit ImageManager(SDL_Renderer* renderer);
```

| Parameter | Type | Description |
|---|---|---|
| `renderer` | `SDL_Renderer*` | Must be a valid, initialized renderer (e.g. from `GameView::GetRenderer()`). |

### Public Methods

| Method Signature | Description |
|---|---|
| `std::expected<void, std::string> LoadImage(const std::string& name, const std::string& file_path)` | Load an image file and cache it under name. Returns an error string on failure. Duplicate names are rejected. |
| `bool HasImage(const std::string& name) const` | Return true if a texture with that name is already loaded. |
| `SDL_Texture* GetTexture(const std::string& name) const` | Return the raw texture pointer, or nullptr if not found. Do not destroy the returned pointer. |
| `bool DrawImage(name, x, y)` | Draw at (x,y) using the texture's native dimensions. Returns false if name is not found. |
| `bool DrawImage(name, x, y, w, h)` | Draw at (x,y) scaled to (w,h) pixels. This overload is used by ImageGrid. |

---

# ImageGrid

ImageGrid represents a 2D tile map as a flat vector of image-name strings. Each cell stores the key of a texture registered with ImageManager. Drawing is fully delegated to ImageManager, keeping the grid free of SDL dependencies.

### Constructor

```cpp
ImageGrid(size_t width, size_t height,
          size_t tile_width, size_t tile_height);
```

| Parameter | Type | Description |
|---|---|---|
| `width` | `size_t` | Number of tiles horizontally |
| `height` | `size_t` | Number of tiles vertically |
| `tile_width` | `size_t` | Pixel width of each tile (must be > 0) |
| `tile_height` | `size_t` | Pixel height of each tile (must be > 0) |

### Public Methods

| Method Signature | Description |
|---|---|
| `const std::string& GetCell(x, y) const` | Return the image name at cell (x,y). Asserts bounds are valid. |
| `void SetCell(x, y, image_name)` | Set the image name at cell (x,y). |
| `void Fill(const std::string& image_name)` | Fill every cell with the same image name. |
| `void Clear()` | Clear all cells to empty strings (tiles will not be drawn). |
| `void Resize(new_width, new_height)` | Resize the grid, preserving the overlapping region. |
| `bool IsValid(x, y) const` | Return true if (x,y) is within bounds. |
| `void Draw(const ImageManager&) const` | Draw all non-empty tiles in full (pixel-space) coordinates. |
| `void DrawViewport(const ImageManager&, cam_x, cam_y, viewport_w, viewport_h) const` | Draw only the tiles visible in the given tile-coordinate camera window. cam_x / cam_y are in tile units. |
| `size_t GetWidth() const` | Number of columns in the grid. |
| `size_t GetHeight() const` | Number of rows in the grid. |
| `size_t GetTileWidth() const` | Pixel width of a single tile. |
| `size_t GetTileHeight() const` | Pixel height of a single tile. |

---

# Text

Text renders a UTF-8 string to an SDL renderer using SDL_ttf. Each Text object holds a font handle, style flags, color, and content. TTF_Init() is called once globally on first construction.

### Constructor

```cpp
explicit Text(SDL_Renderer* renderer = nullptr);
```

### Public Methods

| Method Signature | Description |
|---|---|
| `void SetContent(const std::string& text)` | Set the string that will be rendered. |
| `const std::string& GetContent() const` | Return the current content string. |
| `void SetColor(Color c)` | Set text color using a `Color{r,g,b,a}` struct. |
| `void SetColor(r, g, b, a = 255)` | Set text color using individual byte components. |
| `const Color& GetColor() const` | Return the current color. |
| `bool SetFont(const std::string& path)` | Load a new font file. Falls back to the default font on failure. |
| `bool SetSize(int point_size)` | Change the font point size. Must be positive. |
| `void SetBold(bool bold)` | Enable or disable bold rendering. |
| `void SetItalic(bool italic)` | Enable or disable italic rendering. |
| `void ResetStyle()` | Reset font, size, color, bold, and italic to defaults. |
| `bool IsValid() const` | Return true if TTF initialized successfully and a font is loaded. |
| `bool Draw(int x, int y)` | Render the current content at (x,y). Returns false on error. |
| `Dimensions GetDimensions() const` | Return {width, height} of the rendered string in pixels. |
| `int GetWidth() const` | Return the pixel width of the current content. |
| `int GetHeight() const` | Return the pixel height of the current content. |

---

# Menu

Menu manages an ordered list of labelled options, each bound to a `std::function<void()>` callback. It handles keyboard navigation and delegates drawing to Text. A MenuStyle struct controls font size, selected/unselected colors, and bold emphasis.

### Constructor

```cpp
Menu(); // Starts empty; mSelectedIndex = std::nullopt
```

### Public Methods

| Method Signature | Description |
|---|---|
| `bool AddOption(label, callback)` | Append a new option. First option auto-selects. Returns false for empty label or null callback. |
| `bool RemoveOption(const std::string& label)` | Remove the first option matching label. Adjusts selected index. Returns false if not found. |
| `void Clear()` | Remove all options and reset selection. |
| `size_t GetOptionCount() const` | Return the total number of options. |
| `bool IsEmpty() const noexcept` | Return true if no options exist. |
| `std::optional<std::string> GetOptionLabel(size_t index) const` | Return the label at index, or nullopt if out of range. |
| `std::optional<size_t> GetSelectedIndex() const` | Return the currently selected index, or nullopt if empty. |
| `bool SelectOption(size_t index)` | Select the option at index. Returns false if out of range. |
| `void SelectNext()` | Move selection down (wraps to 0 at end). |
| `void SelectPrevious()` | Move selection up (wraps to last at start). |
| `bool ActivateSelected() const` | Invoke the callback of the selected option. Returns false if nothing is selected. |
| `void HandleInput(InputCode code)` | Process an abstract InputCode: up, down, or enter. |
| `void HandleSDLInput(const SDL_KeyboardEvent& event)` | Translate SDL key events (arrow keys, Return) to InputCode and delegate. |
| `void DrawMenu(SDL_Renderer* renderer, int x, int y, int width, int height, const MenuStyle& style = MenuStyle{})` | Renders the menu options to the screen at the specified position. |

---

# ErrorManager

ErrorManager provides two complementary error-reporting channels: a GUI SDL message-box popup and colored terminal output. It holds an optional SDL_Window pointer for popup context.

### Constructor

```cpp
ErrorManager() : mColorEnabled(SupportsColor()) {}
```

### Public Methods

| Method Signature | Description |
|---|---|
| `void SetWindow(SDL_Window* win)` | Associate an SDL window for popup dialogs. May be nullptr for terminal-only use. |
| `void GUIError(const std::string& message)` | Show an SDL_ShowSimpleMessageBox error dialog. Blocks until the user clicks OK. |
| `void RaiseTerminalError(const std::string& msg)` | Print a colored error message to stderr. Default color: red. |
| `void RaiseTerminalWarning(const std::string& msg)` | Print a colored warning message to stderr. Default color: yellow. |
| `void SetTerminalErrorColor(ErrorColor color)` | Change the ANSI color used for terminal error output. |