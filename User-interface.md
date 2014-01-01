User interface is handled by _Stovis_ module.

### Toolkit

Stovis uses [Turbulenz](https://turbulenz.com/), a game engine entirely written in [Typescript](http://www.typescriptlang.org/), a typed superset of Javascript. It implements [EcmaScript 6 features](http://kangax.github.io/es5-compat-table/es6/) plus it adds a type system, the only thing that ES6 notably lacks. 
 The Typescript compiler compiles to regular Javascript, it is written in Javascript and runs natively on Node.js. I forgot to mention Typescript is promoted by Microsoft - they truly got something right this time.

Previosuly we used [D3.js](d3js.org), a javascript infoviz library based on SVG. D3 is quite low level and if you want to display networks you even have to draw the arrows with svg logo style language. After asking ourselves if D3 was really offering us some help we thought we needed interactive visualization of massive datasets, physics based layouts and some graphics eye candy, maybe even in 3d. In other words, we needed a game engine such as Turbulenz ;-)

