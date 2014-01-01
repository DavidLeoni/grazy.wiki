User interface is handled by _Stovis_ module.

### Toolkit

Stovis uses [Turbulenz](https://turbulenz.com/), a game engine entirely written in Typescript, a typed superset of Javascript promoted by Microsoft. The compiler is open source.

Previosuly we used [D3.js](d3js.org), a javascript infoviz library based on SVG. D3 is quite low level and if you want to display networks you even have to draw the arrows with svg logo style language. After asking ourselves if D3 was really offering us some help we thought we needed interactive visualization of massive datasets, physics based layouts and some graphics eye candy, maybe even in 3d. In other words, we needed a game engine such as Turbulenz ;-)

