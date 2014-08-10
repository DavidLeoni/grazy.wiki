This setup worked for us, hopefully can also work for you. We list here exactly all the program versions we used so to minimize versioning problems. Also, as a general rule, we kept the dev environment minimal to avoid conflicts and bugs.

### Development environment

1. Go to [nodeclipse installation instructions](http://www.nodeclipse.org/updates/), and follow _Prerequisites_ points 1,2 and 3.
2. Install typescript:

    ```
    npm install -g typescript
    ```

    We use Typescript 1.0.1  

3. Install [Eclipse Kepler Standard 4.3.2](https://www.eclipse.org/downloads/packages/eclipse-standard-432/keplersr2)
4. Add to Eclipse the nodeclipse update site, following [option B of the nodeclipse installation instructions] 
(http://www.nodeclipse.org/updates/#update-site). You will be asked what to install, make sure to install the _Palantir Typescript_ plugin for Typescript support. We also tried _TypeEcs 1.5_, the other available plugin for TypeScript support but it had performance issues and other bugs. 

    Personally I also installed the following packages so to have a minimally working environment:

    [[img/eclipse-installed-sw.png|width=500px |align=center]]

    todo find HTML handling package

5. Install _http-server_ module globally in Node: 

    ```
    npm install -g http-server
    ```

### Cloning and running

Clone t-he repository:

```
git clone https://github.com/DavidLeoni/stocas.git

```

Time to see if something is working! 


```
cd stocas 

http-server -p 8000
```

Now open the browser (we only support latest Chrome and Firefox) and go to one of the following pages:

stodev test layouts:

[http://localhost:8000/stodev/home.html](http://localhost:8000/stodev/home.html)

stolang tests:

[http://localhost:8000/stodev/stolang-tests.html](http://localhost:8000/stodev/stolang-tests.html)

Admittely , it was not worth the effort, but we must start from somewhere...