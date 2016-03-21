### What is the Art.Suite?

A collection of tools with two main goals:

1. One platform for Cloud-Enabled Apps across Web, Mobile-Web and 'native' Apps.
2. Maximize developer productivity.

Sub goals include:

* designer-oriented
* minimize code (measured in tokens)
* maximum extensibility at all levels
* built on standards (CoffeeScript/Javascript and HTMLCanvas)

### The Art.Suite

The Suite consists of many packages that work together.

Primary packages:

* [Art.Engine](https://github.com/Imikimi-LLC/art-engine/wiki) - UI framework: drawing, layout, animation and events
* [Art.React](https://github.com/Imikimi-LLC/art-react/wiki) - React-style app development
* [Art.Flux](https://github.com/Imikimi-LLC/art-flux/wiki) - Shared and Remote data management

Support packages:

* [Neptune-Namespaces](https://github.com/Imikimi-LLC/neptune-namespaces) - Reduce code size with automatic namespaces generated from directory structures
* [Art.Foundation](https://github.com/Imikimi-LLC/art-foundation) - standard lib for javascript/coffeescript
* [Art.Atomic](https://github.com/Imikimi-LLC/art-atomic) - Atomic classes: Point, Rectangle, Color, etc...
* [Art.Canvas](https://github.com/Imikimi-LLC/art-canvas) - HTMLCanvas and WebGL abstractions
* [Art.Text](https://github.com/Imikimi-LLC/art-text) - HTMLCanvas based Text layout
* [Art.Events](https://github.com/Imikimi-LLC/art-events) - Art.Engine's event system foundation
* [Art.Engine.Remote](https://github.com/Imikimi-LLC/art-engine-remote/wiki) - support for running ArtReact and ArtFlux in a webworker

### Where to Start

Though you can write apps in the ArtEngine directly, the preferred method is to use ArtReact and ArtFlux. To get started, follow the instructions for the ArtReact Boiler Plate app: 

* https://github.com/Imikimi-LLC/art-react-boiler_plate

Since the documentation is far from complete at this time, we recommend learning directly from the code. All the Art* libraries are well tested. Running and examining their tests is the most definitive documentation. 

A more example-based way to learn about the Art-Apps is to look at the ArtEngine and ArtReact demos:

* https://github.com/Imikimi-LLC/art-engine-demos
* https://github.com/Imikimi-LLC/art-react-demos
* https://github.com/Imikimi-LLC/art-suite-tutorial
