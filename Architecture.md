For now the project runs entirely in the browser. 

[Language](Architecture#language)

[Graphics and physics](Architecture#graphics-and-physics)

[Development environment](Architecture#development-environment)

[Project structure](Architecture#project-structure)

### Language

StoCAS is written in [Typescript](http://www.typescriptlang.org/) version [1.0.1](https://github.com/DavidLeoni/StoCAS/wiki/docs/TypeScript-Language-Specification-1.0.pdf), a typed superset of Javascript. Typescript implements [EcmaScript 6 features](http://kangax.github.io/es5-compat-table/es6/) plus  adds a type system, the only thing that ES6 notably lacks. The typesystem is powerful enough to fully model complex libraries such as JQuery. The Typescript compiler runs natively on Node.js and compiles to readable Javascript. We forgot to mention Typescript is promoted by Microsoft - they truly got something right this time.

### Graphics and Physics 

Our graphics library Stovis uses [Turbulenz 0.27.0](https://turbulenz.com/), a game engine written entirely in Typescript.

Previosuly we used [D3.js](d3js.org), a javascript infoviz library based on SVG. D3 is quite low level and if you want to display networks you even have to draw the arrows with svg logo style language. We thought we needed interactive visualization of massive datasets, physics based layouts and some graphics eye candy, maybe even in 3d. In other words, we needed a game engine such as Turbulenz ;-)

Physics in Turbulenz was written from scratch both for 2D physics and 3d physics to consider the peculiarities of the browser environment. 3d physics emulates API of Bullet library, although it is not a rewrite of Bullet. More info can be found in this [intern report interview](http://news.turbulenz.com/post/36211497845/intern-report-2d-and-3d-javascript-physics-added-to).

### Development environment

We develop in Eclipse Kepler 4.3.2 in the [nodeclipse.org](nodeclipse.org) flavor with the [Palantir Typescript 1.0.1 extension](https://github.com/palantir/eclipse-typescript) for Typescript. Server is run with Node.js, with the [http-server 0.6.1](https://www.npmjs.org/package/http-server) module, although in the future we might write our own module for the server. For setup instructions, have a look at [[Dev Setup]] page.

### Project Structure

Dealing with modules in Javascript is not exactly pleasant, the fact we use Typescript doesn't simplify things, either. So for now we keep things simple and don't use any build system nor package things into Javascript CommonJS/RequireJS modules. We limit ourselves to Ecmascript 6 modules offered by Typescript and manually update third party libraries. Js files are singularly loaded from webpages. 

There is only one Eclipse project, subdivided in several libraries each staying in its own folder. Output for all libraries goes to _/js_ directory in the root folder. Folder structure may seem weird, but we have to take into account the limits of Palantir Typescript plugin for Eclipse which (so far) doesn't handle multiple projects, not to mention bugs that can severely limit setting up the desired configurations.

