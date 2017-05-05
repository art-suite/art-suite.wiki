# ArtSuite: [ZEN](http://www.essenceandartifact.com/2016/02/yagni-and-building-in-house-frameworks.html) Apps for Web and Mobile

If your website has a login, has any dynamically generated web pages, or otherwise has a non-trivial amount of code, you are writing an app, not a collection of documents. HTML is an [flying-submarine](https://en.wikipedia.org/wiki/Flying_submarine). I.e, it's trying to do two things at the same time which are fundamentally different: be a document format and an app framework. It is impossible to do both those things well at the same time, and HTML proves the point. Further, HTML is biased towards documents over apps.

Enter Art.Suite, a web framework written from the ground up for apps, without HTML.

### What is the Art.Suite?

A collection of tools with two main goals:

1. One platform for Cloud-Enabled Apps across Web, Mobile-Web and 'native' Apps.
2. Maximize developer productivity.

Sub goals include:

* designer-oriented
* minimize code (measured in tokens)
* maximum extensibility at all levels
* built on ubiquitous standards (Javascript and HTMLCanvas)

### Live Demos

* [Art Suite Demos](http://imikimi.github.io/art-suite-demos/) ([source](https://github.com/imikimi/art-suite-demos))
* [Art Suite Tutorial](http://imikimi.github.io/art-suite-tutorial/step04) ([source](https://github.com/imikimi/art-suite-tutorial))

### The Art.Suite

The Suite consists of many packages that work together.

Primary packages:

* [Art.Engine](https://github.com/Imikimi-LLC/art-engine/wiki) - UI framework: drawing, layout, animation and events
* [Art.React](https://github.com/Imikimi-LLC/art-react/wiki) - React-style app development
* [Art.Flux](https://github.com/Imikimi-LLC/art-flux/wiki) - Shared and Remote data management
* [Art.Ery](https://github.com/imikimi/art-ery) - Backend-agnostic framework for developing the Cloud-half of your app

Support packages:

* [Neptune-Namespaces](https://github.com/Imikimi-LLC/neptune-namespaces) - Reduce code size with automatic namespaces generated from directory structures
* [Art.Foundation](https://github.com/Imikimi-LLC/art-foundation) - standard lib for javascript/coffeescript
* [Art.Atomic](https://github.com/Imikimi-LLC/art-atomic) - Atomic classes: Point, Rectangle, Color, etc...
* [Art.Canvas](https://github.com/Imikimi-LLC/art-canvas) - HTMLCanvas and WebGL abstractions
* [Art.Text](https://github.com/Imikimi-LLC/art-text) - HTMLCanvas based Text layout
* [Art.Events](https://github.com/Imikimi-LLC/art-events) - Art.Engine's event system foundation
* [Art.Engine.Remote](https://github.com/Imikimi-LLC/art-engine-remote/wiki) - support for running ArtReact and ArtFlux in a webworker

### Documentation

The ArtSuite doc is on github in README files and wikis of the repositories above. Since the documentation is far from complete at this time, we recommend learning directly from the code. All the Art* libraries are well tested. Running and examining their tests is the most definitive documentation. 

### Get Started

A more example-based way to learn about the Art-Apps is to look at the ArtEngine and ArtReact demos:

* https://github.com/imikimi/art-suite-demos
* https://github.com/imikimi/art-suite-tutorial

We recommend writing apps using ArtReact & ArtFlux, but you can write apps directly using the ArtEngine:

* https://github.com/imikimi/art-engine-demos

### Write Your App

To get started writing your own app, follow the instructions for the ArtReact Boiler Plate app: 

* https://github.com/imikimi/art-suite-boilerplate