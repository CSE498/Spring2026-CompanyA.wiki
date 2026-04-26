# Group18 WebUI Module APIs

*Last updated: Apr 26, 2026*

**Due to the need for rapid iterative development within limited time, we ultimately decided not to unify the APIs between the two GUI modules. Instead, each interface module directly adapt with the World module, which in turn connects to the Agents. Our core integration logic is located at `/source/Interfaces/WebUI/interface/WebInterface.hpp`.**

Please refer to `source/Interfaces/WebUI/README.md` for how to build the compiled artifacts.

## WebUI Overall Structure

This section is intended to present the overall structural design of the module.

<details>
<summary>Click to expand</summary>

As shown earlier in the [design document](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/docs/ClassSpecs/Interfaces/WebUI/README.md#21-overall-architecture-of-the-web-interface-module-draft), the main interaction flow among the modules in the WebUI is as follows:

```mermaid
graph TB
    subgraph web["GUI Module (Web)"]

      subgraph Manager["Manager"]
        WebLayout["WebLayout"]
        WebCanvas["WebCanvas"]
      end

      subgraph Items["Items"]
        WebButton["WebButton"]
        WebTextbox["WebTextbox"]
        WebImage["WebImage"]
      end
      
      api["GUI Interface (TBD, Unified between Local & Web)"]

      WebLayout --> WebCanvas
      WebLayout --> WebButton
      WebLayout --> WebTextbox
      WebLayout --> WebImage

      WebCanvas --> WebImage
      WebCanvas --> WebButton
      WebCanvas --> WebTextbox
      
      Manager <--> api
    end

    subgraph Logic["Logic / Core"]
      World["World Module"]
      Agent["Agent Module"]
      
      World <--> Agent
    end

    Logic <--> api
```

In our implementation, elements such as images and text are rendered either in the DOM (via WebLayout) or on the Canvas (via WebCanvas). However, we have now decided that WebLayout will only manage peripheral UI components, such as the top menu bar, while the game viewport will interface directly with WebCanvas.

Therefore, you can quickly review WebCanvas, or [follow the instructions in the documentation to compile the standalone WebCanvasDemo](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/docs/ClassSpecs/Interfaces/WebUI/WebCanvas.md#343-stand-alone-demo--test), to see how polygons, lines, images, and text can be drawn on the main game canvas. This should help you quickly understand the capability boundaries of the WebUI and facilitate the development of higher-level abstractions later on.

</details>

## WebErrorManager

[`/source/Interfaces/WebUI/WebErrorManager/WebErrorManager.hpp`](https://github.com/CSE498/Spring2026-CompanyA/blob/4d9e56f3336b55f23b1208311026f18cf2722633/source/Interfaces/WebUI/WebErrorManager/WebErrorManager.hpp) is intended to provide more unified management of error reporting in the browser, aiming to standardize the use of native browser console logs, alert dialogs, C++ exceptions, C++ assertions, and similar mechanisms. The header documentation in this file explains the details more thoroughly.

That said, since the work is nearing completion, a full migration will not be proactively carried out unless there are existing error-handling approaches that clearly affect program behavior (such as spam-like repeated errors or error handling that terminates the program).

## WebUtils

[`/source/Interfaces/WebUI/WebUtils.hpp`](https://github.com/CSE498/Spring2026-CompanyA/blob/598c58fc0a1d5edff0dc2e8925aa69664c3bc9fc/source/Interfaces/WebUI/WebUtils.hpp) is a newly added file intended to provide C++ code with convenient interfaces for accessing the browser’s DOM, console, and HTML element attributes.

## InputManager

[`/source/Interfaces/WebUI/InputManager.hpp`](https://github.com/CSE498/Spring2026-CompanyA/blob/598c58fc0a1d5edff0dc2e8925aa69664c3bc9fc/source/Interfaces/WebUI/InputManager.hpp) is a header file for an input manager, used to handle keyboard input on web pages and translate key presses into actions in games or web applications.

## WebCanvasDemo

[`/source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.cpp`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.cpp)

[`/source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.html`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.html)

This demo is intended only to illustrate the drawing concepts and functional boundaries; it is not the direct logic for interfacing with external modules.