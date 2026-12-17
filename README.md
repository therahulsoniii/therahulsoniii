# Rahul Soni

I build Android apps and web tools with Kotlin, Python and React. Two of my projects start with everyday campus problems. How do I find my vehicle in a crowded lot? What happens to the shortest walk when a path closes?

## Selected projects

| Project | What I built | Tools |
| --- | --- | --- |
| [LPU Campus Route Planner](https://github.com/therahulsoniii/lpu-campus-route-planner) | A walking route planner that checks whether a closure affects the current route before searching again. | Python, Dijkstra’s algorithm |
| [ParkPin](https://github.com/therahulsoniii/parkpin) | An Android app that saves a parking spot with a lot, pole label and photo. | Kotlin, Jetpack Compose, Room |
| [LMPC Scan](https://github.com/therahulsoniii/lmpcscan) | A web prototype for reviewing package labels and generating inspection reports. | React, FastAPI, SQLite |

## When can a route be reused?

Closing a path can remove options, but it can’t create a shorter walk. If the current shortest walk is still open, the planner can keep it.

On a sample network of 10 landmarks and 14 paths, the planner needed a fresh search in **186 of 1,260** single-closure scenarios. The [benchmark](https://github.com/therahulsoniii/lpu-campus-route-planner/blob/main/benchmark.py) checks every result against a full search.

[Portfolio source](https://github.com/therahulsoniii/My_Portfolio) · [Android label scanner](https://github.com/therahulsoniii/prodscanner) · [WeBlock focus timer](https://github.com/therahulsoniii/webblocker)
