
For now the project runs entirely in the browser.

### Language: 

StoCAS is written in [Typescript](http://www.typescriptlang.org/) version [0.9.1](https://github.com/DavidLeoni/StoCAS/wiki/docs/TypeScript-Language-Specification-0.9.1.pdf), a typed superset of Javascript. It implements [EcmaScript 6 features](http://kangax.github.io/es5-compat-table/es6/) plus it adds a type system, the only thing that ES6 notably lacks. The Typescript compiler compiles to regular Javascript. The compiler is written in Javascript and runs natively on Node.js. I forgot to mention Typescript is promoted by Microsoft - they truly got something right this time.

### Graphics and Physics 

Stovis uses [Turbulenz 0.27.0](https://turbulenz.com/), a game engine written entirely in Typescript.

Previosuly we used [D3.js](d3js.org), a javascript infoviz library based on SVG. D3 is quite low level and if you want to display networks you even have to draw the arrows with svg logo style language. After asking ourselves if D3 was really offering us some help we thought we needed interactive visualization of massive datasets, physics based layouts and some graphics eye candy, maybe even in 3d. In other words, we needed a game engine such as Turbulenz ;-)

Physics in Turbulenz is implemented as a rewrite of [Box2d](http://box2d.org/) and [Bullet](http://bulletphysics.org/wordpress/) libraries in Typescript language. The rewrite was made in such a way to consider the peculiarities of the browser environment.