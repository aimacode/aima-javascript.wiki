## Structure

The repository has the following structure for each algorithm:

- There is a directory for each chapter
- Each algorithm will have a `algorithm.js` where the main logic is to be implemented.
- Each algorithm will also have a `c_algorithm.js` which will have the javascript visualization.
- The `index.html` will include both the scripts.
- The `c_algorithm.js` will use AJAX to load `algorithm.js` into `index.html` as plain text for side-by-side reference of the reader.  
- The `index.html` will also include `main.js` which contains minified version of global scripts like jQuery, angular etc
- See the [`index.html`](https://github.com/aimacode/aima-javascript/blob/master/2-Intelligent-Agents/index.html) of [chapter 2](http://ghost---shadow.github.io/aima-javascript/2-Intelligent-Agents/) for reference.

However, there will also be visualizations that do not fit into that structure:

- There may be concepts without pseudocode in the book.
- There may be multiple concepts for an algorithm.
- There may be concepts that do not correspond to a single algorithm.

# Contribution

Put the name of the chapter you want to contribute in the [Division of work](https://github.com/aimacode/aima-javascript/issues/27) thread. Please squash all commits into a single commit. Also see [CONTRIBUTION.md](CONTRIBUTION.md) for know the working status.
