# Clone the framework and examples

    git clone https://github.com/diatrophy/pxComponents.git

The examples and samples live separately from pxComponents and are maintained in the pxscene repo in the **gh-pages** branch

    git clone https://github.com/johnrobinsn/pxscene.git
    git checkout gh-pages
    cd examples/px-reference/gallery

# Working with pxComponents

## Contents 
    
    README.md
    animate          // all code related to animating pxComponents
    dataProvider     // helper objects for retreiving data from webservices or websockets
    docs             // images for documentation and wiki
    image            // all code related to rendering images
    pxMath.js        // commonly used math functions


## Hosting locally

Install *http-server*

    npm -g install http-server

Host

    cd pxComponents          // Navigate to the pxComponents code base
    http-server -p 8090      // start the local http server

# Working with a sample

All pxComponents samples import pxComponents via a *px.configImport* call. By default they point to the **hosted** framework

    // examples/px-reference/gallery/components1.js

    var remote = "https://diatrophy.github.io/pxComponents/"
    px.configImport({"pxFramework:":remote});

When working locally, it is recommended to modify the **remote** variable to point to a **local** copy of the framework

    var local = "http://localhost:8090/"


# Tips

- use the try-catch statement in javascript when debugging errors - especially in promises.
- use Math.round() when dealing with 2d gfx drawing across components


