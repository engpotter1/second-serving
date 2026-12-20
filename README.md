# Second Serving — surplus food dispatch engine

Second Serving routes a city's surplus food before it spoils. You set tonight's network (donor kitchens, receiving shelters, volunteer driver hours) and it assigns each kitchen's surplus to shelters that can actually take it, under three hard constraints: the cold-chain window, the driver's hours, and the shelter's fridge space. One greedy pass does the matching, and every assignment on the page is a real decision made by the scoring function it shows you, so you can read why a load went where it went. It runs entirely in the browser with no server, and reports the meals rescued, food left behind, and the CO2e avoided.

Built for SLAY HACKS, December 2026.

Live: https://engpotter1.github.io/second-serving/

`index.html` is the whole application, a single self-contained file.
