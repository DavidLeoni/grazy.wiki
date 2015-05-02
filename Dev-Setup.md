We list here exactly all the program versions we used so to minimize versioning problems. Also, as a general rule, we kept the dev environment minimal to avoid conflicts and bugs.

### Development environment

#### TODO THIS PART NEEDS REVIEWING


- install atom-typescript
- install Firefox and Firebug
- Install `http-server` module globally in Node:

    ```
    npm install -g http-server
    ```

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

To populate node_modules folder with dependencies indicated in [package.json](../blob/master/package.json) file:

```
npm install
```

Compile to `js` folder according to [tsconfig.json](../blob/master/tsconfig.json) file:

```
tsc
```

compile to `js` folder & watch:
```
grunt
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


GrazyDev layouts:

[http://localhost:8000/mods/grazydev/webapp/home.html](http://localhost:8000/mods/grazydev/webapp/home.html)

Gralang tests:

[http://localhost:8000/mods/grazydev/webapp/gralang-tests.html](http://localhost:8000/mods/grazydev/webapp/gralang-tests.html)

Admittely , it was not worth the effort, but we must start from somewhere...

#### Documenting
Documentation for developers is on the wiki. Usually we download wiki repo and then work on it locally with <a href="pad.haroopress.com/
" target="_blank">Haroopad</a>

Documentation for user stays in the repository in the <a href="../blob/master/docs" target="_blank"> docs </a> folder.
