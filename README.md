# House planner

A to-scale house planner that runs entirely in the browser.

Site: https://rw588.github.io/house-planner/

- **Planner:** arrange furniture in 2D or 3D, with a 1.8m tall person for scale, open up walls, add stud walls, and design a kitchen with live checks on gaps and worktop.
- **Sunlight:** see which rooms get direct sun before work, after work and at weekends, by date and through the year.
- **Compare plans:** upload floor plan pictures and view them at the same scale, with price, area and sunlight side by side.

There are two houses, switched at the top of the page:

- **First house:** https://rw588.github.io/house-planner/
- **Saxon Way:** https://rw588.github.io/house-planner/?house=saxon-way, as it is now and with the garage turned into living space.

Layouts and uploaded pictures are saved only in the visitor's own browser. Nothing is sent to a server.

## Running it

Open `index.html` in a browser. There is no build step. The 3D view loads three.js from jsDelivr, so it needs an internet connection.

## Limits

Room sizes are traced from an estate agent's plan, so allow 5 to 10cm of error. Notes on load-bearing walls are guesses from that plan: have a structural engineer check before any wall is touched. Sunlight assumes clear skies.
