For now the project runs entirely in the browser. Some configuration of mime types in the web server is needed to properly serve some files. 

### Language

StoCAS is written in [Typescript](http://www.typescriptlang.org/) version [0.9.1](https://github.com/DavidLeoni/StoCAS/wiki/docs/TypeScript-Language-Specification-0.9.1.pdf), a typed superset of Javascript. It implements [EcmaScript 6 features](http://kangax.github.io/es5-compat-table/es6/) plus it adds a type system, the only thing that ES6 notably lacks. The Typescript compiler compiles to regular Javascript. The compiler is written in Javascript and runs natively on Node.js. I forgot to mention Typescript is promoted by Microsoft - they truly got something right this time.

### Graphics and Physics 

Stovis uses [Turbulenz 0.27.0](https://turbulenz.com/), a game engine written entirely in Typescript.

Previosuly we used [D3.js](d3js.org), a javascript infoviz library based on SVG. D3 is quite low level and if you want to display networks you even have to draw the arrows with svg logo style language. We thought we needed interactive visualization of massive datasets, physics based layouts and some graphics eye candy, maybe even in 3d. In other words, we needed a game engine such as Turbulenz ;-)

Physics in Turbulenz was written from scratch both for 2D physics and 3d physics to consider the peculiarities of the browser environment. 3d physics emulates API of Bullet library, although it is not a rewrite of Bullet. More info can be found in this [intern report interview](http://news.turbulenz.com/post/36211497845/intern-report-2d-and-3d-javascript-physics-added-to).

### Development environment

Since we want a smooth development experience we develop in Visual Studio Web Express with Typescript plugin, as right now seems to be the most stable IDE for Typescript. An [Eclipse plugin for Typescript](https://github.com/palantir/eclipse-typescript) is being developed, though. Sooner or later we will switch to it. Currently project structure is a bit of a Frankestein because we're experimenting with various build systems.