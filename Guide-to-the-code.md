Trademapper is a pure client side web app - the browser downloads the HTML, CSS and javascript files and runs them all in the browser.  If you load a CSV file into trademapper then it is processed, filtered, aggregated and displayed by javascript in the browser and the data never leaves the browser.

The Javascript App
------------------

The javascript is loaded using [RequireJS](http://requirejs.org/) - the [index.html](https://github.com/trademapper/trademapper-js/blob/master/trademapper/index.html) file loads require.js and tells it to use [main.js](https://github.com/trademapper/trademapper-js/blob/master/trademapper/js/main.js) which then requires/loads the other files.

The app heavily uses [d3.js](http://d3js.org/) and the files are in js/d3/

### The trademapper.*.js files

bit about each trademapper js

### spiralTree.js

### map js files

The following js files basically just contain map-related data as JSON

### Data

See the page about using TradeMapper.

Other code
----------

### Pre Processing Map Data

Reusing the code
----------------

Code originally written for TradeMapper is [licensed under the GPLv3](https://github.com/trademapper/trademapper-js/blob/master/LICENSE).

To find the origin and licenses of code not originally written for trademapper, see the [project COPYING file](https://github.com/trademapper/trademapper-js/blob/master/COPYING.md) - this file also records which files are redistributed by trademapper and which are written for TradeMapper.