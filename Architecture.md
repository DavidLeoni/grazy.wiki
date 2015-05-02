For now the project runs entirely in the browser.

### Language

Grazy is written in [Typescript](http://www.typescriptlang.org/) version [1.5.0beta](http://www.typescriptlang.org/Content/TypeScript%20Language%20Specification.pdf), a typed superset of Javascript. Typescript implements [EcmaScript 6 features](http://kangax.github.io/es5-compat-table/es6/) plus  adds a type system, the only thing that ES6 notably lacks. The typesystem is powerful enough to fully model complex libraries such as JQuery. The Typescript compiler runs natively on Node.js and compiles to readable Javascript. We forgot to mention Typescript is promoted by Microsoft - they truly got something right this time.

### Graphics and Physics

GrazyViz uses [Turbulenz 0.27.0](https://turbulenz.com/), a game engine written entirely in Typescript. We picked it because it was used to make AAA games <a href="https://ga.me/games/polycraft" target="_blank"> like Polycraft </a> and, differently from most competitors, it has <a href="http://docs.turbulenz.com/" target="_blank">copius API documentation </a>

Physics in Turbulenz was written from scratch both for 2D physics and 3d physics to consider the peculiarities of the browser environment. 3d physics emulates API of Bullet library, although it is not a rewrite of Bullet. More info can be found in this [intern report interview](http://news.turbulenz.com/post/36211497845/intern-report-2d-and-3d-javascript-physics-added-to).

Previosuly we used [D3.js](d3js.org), a javascript infoviz library based on SVG. D3 is quite low level and if you want to display networks you even have to draw the arrows with svg logo style language. We thought we needed interactive visualization of massive datasets, physics based layouts and some graphics eye candy, maybe even in 3d. In other words, we needed a game engine such as Turbulenz ;-)


### Development environment

We develop in <a href="https://atom.io/packages/atom-typescript" target="_blank">Atom Typescript</a> and build with <a href="https://github.com/TypeStrong/grunt-ts">GruntTS</a>
Previously we tried developing in Eclipse with the couple of TS plugins available.

