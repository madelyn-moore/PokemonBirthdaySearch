# Pokémon Birthday Search

SWE 330 / SWE 535 · Madelyn Moore, Shayan Shoukat, Conner Rhodes

A web page that matches a birthday to pairs of Pokémon whose Pokédex numbers add up to it, built to compare
two search architectures:

- **Baseline: dynamic query-time search.** Calculates the matching pairs again on every request.
- **Precomputed lookup index.** Calculates all pairs once at startup and keeps them in memory, so a search is one lookup.

The project measures how the two approaches trade off response time, memory and startup cost, and code size and
complexity. It runs entirely in the browser: no backend server, no build step, no dependencies to install.

## How it works

1. The date is turned into a number: `month × 100 + day` (10/20 becomes 1020).
2. A match is a pair of two different Pokémon whose Pokédex numbers sum to that number.
   Pairs are unordered, and every matching pair is found.
3. The page shows 5 matches at random, or "No matches found" if there are none.
4. Under the matches, two boxes show the average time each search method took.

Example: 10/20 gives 1020, which matches #1 Bulbasaur + #1019 Hydrapple (1 + 1019 = 1020).

## Quick start

1. Download or clone this repository and keep all the files together in one folder.
2. Open `index.html` in a browser (double-click it).
3. Pick a birthday and click "Find matches".

The first time a page loads, it needs an internet connection to get the Pokémon list and the sprite images from
PokéAPI. The list is then saved in the browser, so later loads do not download it again.

## Requirements

- A current browser. Chrome or Edge is recommended, because only they report JavaScript heap memory.
- Internet access on the first load (see above).
- Node.js 18 or newer, only to run the automated tests.

Nothing needs to be installed with npm or pip, and there is no build step.

## Project structure

```
PokemonBirthdaySearch/
├── index.html            the web app (open this to use it)
├── search.js             the two search methods, the index builder and the timing helper
├── data.js               downloads the Pokémon list from PokéAPI and caches it in localStorage
├── benchmark.html        the test page (open this to run the evaluation)
├── benchmark.js          the code that runs the evaluation
├── test/correctness.js   automated correctness tests (run with Node)
└── README.md
```

| File | Role |
|---|---|
| `search.js` | `dynamicSearch` (baseline), `buildIndex` and `indexSearch` (precomputed index), `averageMs` (timing). Every page and test loads this one file, so all of them run exactly the same search code. |
| `data.js` | `loadPokemon` reads the saved list from `localStorage`, or downloads it from PokéAPI the first time. |
| `index.html` | The user interface: date input, five random matches with sprites, and the two timing boxes. |
| `benchmark.html`, `benchmark.js` | Runs the speed, throughput, startup, memory and correctness measurements. |

## Reproducing the evaluation

### Q1 Speed and Q2 Memory (benchmark page)

1. Close other tabs and programs, and plug in the laptop.
2. Open `benchmark.html` and wait until it says the Pokémon are loaded.
3. Click "Run benchmark". The page freezes for several seconds while it runs.
4. Read the Q1 and Q2 tables. Record the numbers along with the device, browser name and browser version.
5. Run it at least 5 times per computer, using the same browser each time, and compare the runs.

| Metric | How it is measured |
|---|---|
| Average response time | Average time per search for each of the 366 dates in a leap year (1,000 runs per date for the index, 5 for the dynamic search, changeable on the page), then the mean and median across dates |
| Requests per second | Batches of 100, 250, 500, 1,000 and 2,000 searches run back to back, reported as requests per second |
| Startup time | Time to build the index (first build). The baseline has nothing to build. |
| Memory | JS heap size before and after building the index (Chrome and Edge only), and the number of pairs the index stores |
| Correctness | For every date, both methods must return identical pairs. The page reports the number of mismatches (should be 0). |

### Q3 Code size and complexity

Compare the source of the two approaches in `search.js`:

- Baseline: `dynamicSearch`
- Precomputed index: `buildIndex` and `indexSearch`

Count lines of code without blank lines or comments, and cyclomatic complexity as 1 plus the number of decision
points (`if`, `for`, `while`, `case`, `catch`, `&&`, `||`, `?:`) in each function.

### Automated correctness tests

```
node test/correctness.js
```

This checks all 366 dates (including 2/29) on the full 1,025-Pokémon list, with no internet needed:

- both methods return identical pairs;
- every pair sums to the date, is unordered, and never repeats a Pokémon;
- there are no duplicate pairs;
- the number of matches agrees with an independent calculation;
- a date with no possible pair returns an empty list from both methods.

The last line should read `ALL TESTS PASSED`.

## Known limitations

- Browsers run JavaScript on one thread, so "concurrent" requests are simulated as a batch handled one after another,
  not as real simultaneous users.
- The browser clock is coarse, so each search is timed over many runs and averaged. Very fast searches are close to
  the timer's resolution.
- Chrome rounds `performance.memory` values and garbage collection makes them jump. For more precise numbers, start
  Chrome with `--enable-precise-memory-info` or take heap snapshots in the DevTools Memory tab.
- The index and the dynamic search use different run counts per date, because the dynamic search is much slower.
- Results depend on the device, browser and what else is running, so compare the two methods on the same machine.
- The first load needs PokéAPI to be available. If the download fails, the page shows an error and you need to refresh.
- There is no authentication or security layer. The app is meant to run locally for testing.

## Credits

Pokémon data and sprites come from [PokéAPI](https://pokeapi.co). Pokémon names and artwork belong to
Nintendo / Game Freak / The Pokémon Company. This is a non-commercial school project.
