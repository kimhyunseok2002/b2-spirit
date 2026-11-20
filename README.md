# B-2 Spirit 1:35 RC

Spec sheet and interactive 3D model of a 1:35 scale radio-controlled B-2 Spirit flying wing with two 64 mm ducted fans buried in the centre body, designed in Fusion 360.

- `index.html`: the page (three.js 0.160.0 from jsDelivr, no build step)
- `model.json`: the airframe and internals, packed from the Fusion STL export
- `flow.json`: modeled airflow streamlines (surface lines, tip vortices, intake → S-duct → fan → nozzle through-flow, exhaust jets). Not CFD.

Serve the folder as a static site (for example on Vercel). Opening `index.html` straight from disk won't load the model, because browsers block `fetch` on `file://`.

The design study has not been printed or flown yet.
