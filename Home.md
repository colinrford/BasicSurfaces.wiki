BasicSurfaces serves as a proof-of-concept of using Apple's Metal to render 3D scenes inside a SwiftUI [`View`](https://developer.apple.com/documentation/swiftui/view). This allows for, among other things:
* use of, and interaction with, Metal render pipelines inside [XCode Previews](https://developer.apple.com/documentation/swiftui/previews-in-xcode), and
* coordination between SwiftUI elements – such as `Buttons`, `Gestures`, other – and Metal render pipelines.

This is made possible by the use of [MetalUI](https://github.com/0xLet/MetalUI), which, in short, uses a [`UIViewRepresentable`](https://developer.apple.com/documentation/swiftui/uiviewrepresentable) ([`NSViewRepresentable`](https://developer.apple.com/documentation/swiftui/nsviewrepresentable) for macOS) – itself a `View` – to wrap an [`MTKView`](https://developer.apple.com/documentation/metalkit/mtkview); in other words, [MetalKit](https://developer.apple.com/documentation/metalkit) is integrated with SwiftUI via MetalUI's [`MetalView`](https://github.com/0xLet/MetalUI/blob/main/Sources/MetalUI/SwiftUI/MetalView.swift), a `UIViewRepresentable`. MetalUI's [`MetalPresenting`](https://github.com/0xLet/MetalUI/blob/main/Sources/MetalUI/MTKView/MetalPresenting.swift) protocol inherits from `MTKView` while [`MetalRendering`](https://github.com/0xLet/MetalUI/blob/main/Sources/MetalUI/MTKViewDelegate/MetalRendering.swift) protocol inherits from [`MTKViewDelegate`](https://developer.apple.com/documentation/metalkit/mtkviewdelegate).

One could use MetalUI for 2D graphics (or possibly something else), but SwiftUI already has good 2D support (see e.g. [Shapes](https://developer.apple.com/documentation/swiftui/shapes), [Drawing and Graphics](https://developer.apple.com/documentation/swiftui/drawing-and-graphics)). Also, for VisionOS, Apple provides 3D options (see Shapes, Drawing and graphics). As can be seen in the second constructor in [Sphere.swift](https://github.com/colinrford/BasicSurfaces/blob/master/BasicSurfaces/BasicSurface/Sphere.swift), MetalKit alone is sufficient for setting up compute passes (calling `kernel` shaders). So, at least to me, the most appealing application of MetalUI is 3D graphics. Hence BasicSurfaces. 


## Useful links
* [Metal Shading Language Specification](https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf)
* [Metal Best Practices Guide](https://developer.apple.com/library/archive/documentation/3DDrawing/Conceptual/MTLBestPracticesGuide/index.html#//apple_ref/doc/uid/TP40016642), this link may or may not work, but said link was found from the MSL Spec
* [Metal by Example](https://metalbyexample.com)

(wiki is wip, will be extended soon)