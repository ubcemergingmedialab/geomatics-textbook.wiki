The OER Geomatics project involves the creation of React-Three-Fiber visualizations to support a few chapters in the UBC Geomatics Textbook. Here is some information to assist with building and deploying these visualizations alongside the textbook.

## Directory structure

The OER Geomatics project source code is located in the OER Geomatics repository (currently private to the EML organization), in the `/src` directory. Within `/src`, each visualization is a separate directory.

* `/src/`
    * `emspectrum`: Source code for EM Spectrum visualization.
    * `geodesy`: Source code for Geodesy visualization.
    * `lidar`: Source code for LiDAR visualization.

Each visualization directory (e.g. `src/geodesy`) is structured as follows:
* `/src/geodesy/`
    * `build`: Automatically created by the `yarn build` or `npm run build` command. This folder is not tracked by version control. The contents of the `build` folder comprise the final build.
    * `node_modules`: Holds the dependencies of the project. It is automatically created when you run the command `yarn install` or `npm install`. This folder is not tracked by version control.
    * `public`: Contains the public objects and assets, such as images and `index.html`, used in the visualization.
    * `src`: Contains the JavaScript source code of the visualization.

## Building and deploying visualizations to GitHub Pages

The visualization builds are located in the `docs/viz` folder in the UBC Geomatics Textbook repository. Each visualization is then served from its own folder inside `docs/viz`.

1. In the terminal, navigate to the root directory of the visualization you wish to build (e.g. `src/geodesy`)

2. Open `package.json` and verify that the `homepage` variable matches the intended destination after deployment. For example, for the geodesy visualization, it may look like: `https://ubc-geomatics-textbook.github.io/geomatics-textbook/viz/geodesy-viz`

3. Run the command `yarn build` (or `npm run build`) and wait for it to complete. This builds the visualization and places the build files in the `build` folder. Here is what the output should look like:
<img src="https://user-images.githubusercontent.com/44929104/166590798-663ade8e-cd10-4411-ab82-9c5b8af43c2a.png" width="750">

4. Copy the contents of the `build` folder generated above into `docs/viz/<viz-name>` in the UBC Geomatics Textbook repository. For example, for the geodesy visualization, copy the contents of the `build` folder into `docs/viz/geodesy-viz`. Here is what the folder should now look like:
<img src="https://user-images.githubusercontent.com/44929104/166590867-ebe09d8d-87b2-4d23-980f-631014113745.png" width="400">

5. Commit and push the changes to `docs/viz/<viz-name>`. Once the changes are merged into the main branch, they should appear on GitHub Pages.

## Locations of hard-coded paths

**/ In progress – subject to change! /**

Geodesy visualization (`src/geodesy/`)
* Line 28, `src/App.js/`: Has a link back to the textbook chapter the geodesy visualization is associated with.
<img src="https://user-images.githubusercontent.com/44929104/166591089-97161494-e551-493a-998f-33ba4dcaa6f6.png" width="900">
