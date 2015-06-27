We list here exactly all the program versions we used so to minimize versioning problems. Also, as a general rule, we kept the dev environment minimal to avoid conflicts and bugs.

### Development environment

#### TODO THIS PART NEEDS REVIEWING

- install <a href="https://nodejs.org/download/" target="_blank">node.js</a> version >= 0.12.4

- Install `http-server` module globally in Node:

```
npm install -g http-server
```


- install <a href="https://github.com/DefinitelyTyped/tsd" target="_blank">tsd</a> 0.6.x:

```
npm install tsd@next -g
```

- install Firefox and <a href="http://getfirebug.com/" target="_blank">Firebug</a>

### Cloning and running

Clone the repository:

```
git clone https://github.com/DavidLeoni/grazy.git

```

Time to see if something is working!

```
cd grazy
```

Some magic command that might actually compile something:

To populate `node_modules` folder with dependencies indicated in [package.json](../blob/master/package.json) file:

```
npm install
```

Compile to `js` folder according to [tsconfig.json](../blob/master/tsconfig.json) file:

```
tsc
```


Run the webserver:
```
http-server -p 8000
```


####TODO THIS PART DOESN'T WORK ANYMORE

```
cd grazy

http-server -p 8000
```

Now open the browser (we only support latest Chrome and Firefox) and go to one of the following pages:


Gralang tests:

[http://localhost:8000/mods/grazydev/webapp/gralang-test.html](http://localhost:8000/mods/grazydev/webapp/gralang-test.html)

Admittely , it was not worth the effort, but we must start from somewhere...

### IDE setup


Install <a href="https://www.visualstudio.com/en-us/products/code-vs.aspx" target="_blank">Visual Studio Code (VSC)</a>. Don't worry, even if it is from Microsoft it works in Windows, Linux and Mac, it's free and even fast! We tried several other TypeScript editors (Palantir, TypEcs, Atom-Typescript, CATS...) but they're always buggy and out of sync with latest typescript. VSC is not perfect but surely it's a thin wrapper over the compiler, and doesn't bring in tons of useless and potentially buggy dependencies.


To compile in VSC:

Fire VSC and do `File->Open Folder`

`Ctrl-Shift-B` builds `.ts` files, but currently for some bug sometimes fails. If you don't see any output, try to click View->Output) If build in the editor doesn't work just compile by running `tsc` in the command prompt.

### Documenting
Documentation for developers is on the wiki. Usually we download wiki repo and then work on it locally with <a href="pad.haroopress.com/" target="_blank">Haroopad</a>

Documentation for user stays in the repository in the <a href="../blob/master/docs" target="_blank"> docs </a> folder.

