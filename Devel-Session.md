## Brief explanation

The visualization that we have available in the 
[pATLAS website](www.patlas.site) constitutes a pre-computed matrix using the 
force-directed graph constructed with 
[Vivagraphjs](https://www.npmjs.com/package/vivagraphjs) library. Therefore, 
what we do is to make a developer session locally (in our pc) so that we can 
then export a final json file that can be loaded by the application when in 
production.

### Setting devel session

In order to do so, there exists a variable in 
[pATLASglobal.js](https://github.com/tiagofilipe12/pATLAS/blob/master/patlas/db_manager/db_app/static/js/pATLASGlobals.js) 
file called `devel` which is by default set to `false`, meaning that developer 
session won't be enable for production, but it can actively be changed 
(to `true`) in this file in order to allow to read the json file outputted 
by [MASHix.py](https://github.com/tiagofilipe12/pATLAS/blob/master/patlas/MASHix.py) 
into a `results` folder, called `import_to_vivagraph.json` into the pATLAS 
matrix.


### Updating the view
In order to import a new `import_to_vivagraph.json` make sure to replace the 
current one in the folder with the 
[json](https://github.com/tiagofilipe12/pATLAS/tree/master/patlas/db_manager/db_app/static/json) 
files that are served by pATLAS 
[views](https://github.com/tiagofilipe12/pATLAS/blob/master/patlas/db_manager/db_app/views.py). 
In this particular case we are referring to the `/test` route. Then, if `devel` 
is set to `true` the `init` function in 
[visualization_functions.js](https://github.com/tiagofilipe12/pATLAS/blob/master/patlas/db_manager/db_app/static/js/visualization_functions.js) 
will fetch the json and construct the force-directed graph and pre-compute 500 
iterations. 

### Editing the final graph
After these iterations of the force-directed graph, developers can play around 
with the graph in two distinct ways:

1. Clicking in the Play/Pause button at the bottom of the webpage, allowing the 
graph to render as the developer wants.
2. By enabling the Shift drag mode, through the "pencil" icon button in the 
bottom of the webpage. Then select the desired nodes to drag using `Shift` 
key + `left mouse` click and drag. After, without release the `Shift` key but 
releasing the `left mouse` button, press `x` and use mouse to drag multiple 
nodes at a time to a desired location. Once the result is satisfactory, you can 
release `Shift` and `x` keys.
3. Drag single nodes using the default vivagraph drag functionalities.

### Saving the final result
There is still one missing piece in order to be able to serve this final 
visualization to the end-user - save the current visualization into a file. 
In this file the position of all nodes will be saved, avoiding the need to 
pre-compute the graph each time the page is loaded for the user (this greatly 
increases the loading speed of the page and allows users to have a pre-arranged 
default graph).
To save the current visualization press (while in devel session) `Shift` + 
`Ctrl` + `Space`. This will take a while but it will write a file named 
`filtered.json`, which may them be served similarly to 
`import_to_vivagraph.json` but in a different view - `/fullDS` (available 
[here](https://github.com/tiagofilipe12/pATLAS/blob/master/patlas/db_manager/db_app/views.py)). 
Then, **don't forget** to set `devel` to `false` in order to render the 
precomputed session to the end-user (ready for production mode).