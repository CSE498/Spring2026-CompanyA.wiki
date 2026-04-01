# Group18 WebUI Module APIs

*Last updated: Apr 1, 2026*

At present, in the absence of a clearly defined interface, we have only implemented the simplest version, referencing the example `TrashInterface.hpp`.

Below are some implementations intended to give teams responsible for integrating their modules a basic understanding, so they can further refine and improve upon this foundation.

## WebInterface

[`[source/Interfaces/WebUI/interface/WebInterface.hpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/WebInterface.hpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/WebInterface.hpp)

[`[source/Interfaces/WebUI/interface/WebInterface.cpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/WebInterface.cpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/WebInterface.cpp)

https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/WebInterface.hpp#L19-L22

It inherits from our modified [`[InterfaceBase.hpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/core/InterfaceBase.hpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/core/InterfaceBase.hpp) (to be introduced below). It assembles all components in the WebUI and uses our temporary implementation [`[MockWorld.hpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/MockWorld.hpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/MockWorld.hpp) (also to be introduced below) to run an interface in the browser that presents an effect similar to the initial demo.

## InterfaceBase

[`[source/core/InterfaceBase.hpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/core/InterfaceBase.hpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/core/InterfaceBase.hpp)

When implementing the WebInterface, we made minor incremental modifications to InterfaceBase:

```c++
protected:
    bool mPaused{false};
public:
	virtual void RenderFrame() {};
    virtual bool IsPaused() const { return mPaused; }
```

## MockWorld

[`[source/Interfaces/WebUI/interface/MockWorld.hpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/MockWorld.hpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/interface/MockWorld.hpp)

This implementation is based on the example [`[MazeWorld.hpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Worlds/MazeWorld.hpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Worlds/MazeWorld.hpp), but it directly inherits from [`[WorldBase.hpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/core/WorldBase.hpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/core/WorldBase.hpp). It achieves a similar effect and is intended only for temporary demonstration.

We are not using this to define functional requirements for the World module; rather, it serves to illustrate that, as a compatibility layer, it can provide additional flexibility for interface adaptation.

## WebCanvasDemo

[`[source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.cpp](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.cpp)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.cpp)

[`[source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.html](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.html)`](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/source/Interfaces/WebUI/WebCanvas/WebCanvasDemo.html)

This demo has been updated in this PR. We decided to render all game content within a single `<canvas id="c"></canvas>`, rather than using the DOM.

As shown earlier in the [[design document](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/docs/ClassSpecs/Interfaces/WebUI/README.md#21-overall-architecture-of-the-web-interface-module-draft)](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/docs/ClassSpecs/Interfaces/WebUI/README.md#21-overall-architecture-of-the-web-interface-module-draft), the main interaction flow among the modules in the WebUI is as follows:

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

Therefore, you can quickly review WebCanvas, or [[follow the instructions in the documentation to compile the standalone WebCanvasDemo](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/docs/ClassSpecs/Interfaces/WebUI/WebCanvas.md#343-stand-alone-demo--test)](https://github.com/CSE498/Spring2026-CompanyA/blob/97def4d195985421590a1f0da88cfce0e2c9b9ac/docs/ClassSpecs/Interfaces/WebUI/WebCanvas.md#343-stand-alone-demo--test), to see how polygons, lines, images, and text can be drawn on the main game canvas. This should help you quickly understand the capability boundaries of the WebUI and facilitate the development of higher-level abstractions later on.