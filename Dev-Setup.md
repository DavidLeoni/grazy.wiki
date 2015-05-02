We list here exactly all the program versions we used so to minimize versioning problems. Also, as a general rule, we kept the dev environment minimal to avoid conflicts and bugs.

### Development environment

Todo 

- Install _http-server_ module globally in Node:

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

Some magic command that might acutally compile something:
```
npm install
```

Compile to `js` folder (will use the [tsconfig.json](../../blob/master/tsconfig.json) file:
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

Now open the browser (we only support latest Chrome and Firefox) and go to [http://localhost:8000/mods/grazydev/home.html](http://localhost:8000/mods/grazydev/home.html), some uninteresting test page should appear. Admittely , it was not worth the effort, but we must start from somewhere...

