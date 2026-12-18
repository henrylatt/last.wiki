# Classical Search

## The Starting Point

I started with SEM-FASTGym's quadratic line search, which changes focus and the two stigmators and uses Tenengrad to score each image. It gave me a baseline I could run before training a model.

## Reusing Scores

My first change was to keep scores for every setting the search had already measured. If it needed the score again, it could read it from memory. If it needed to move back to that setting, it had to pay for another scan.

At a 25-scan cap on fold 0, the version that cached only the search center stopped exactly at the expert setting 8.82% of the time. With the full history, that rose to 17.42%. A cached hill search did better at cap 50 but spent more scans, so I kept the quadratic search with full history as **Classical**. [Frozen Results](https://github.com/henrylatt/last/blob/a28160b4ff3a438a5fb5e73c58d7adc08a33665d/src/last/assets/results.json)

## Reserving a Return Scan

At cap 25, Classical acquired the expert setting in 1,441 of 4,288 runs and stopped there in 772. I added a rule that could send the controller back to its best acquired setting when it wanted to stop with budget left, or when it had one scan left and still wanted to move. The rule ranks frames by `steer_lmin_s2`, the benchmark feature that measures contrast in the weaker gradient direction.

## What the Reserve Changed

**Classical + Reserve** reached 28.61% exact stops at 18.61 mean scans, up from 18.13 for Classical. It reached the expert setting on 1,375 paths and stopped there every time. Reserving that last scan also intercepted 66 acquisitions that would have been the original search's first visit to the expert setting. The rule improved stopping while changing where the search could go.

Next I trained a [learned search policy](Learning-to-search) to see if it could find the expert setting more often within the same budget.
