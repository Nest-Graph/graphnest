# graphnest

> A lightweight JavaScript library for creating, modifying, and analyzing directed and undirected graphs — with a clean core API and built-in graph algorithms.

---

## 🚀 Features

- Directed & undirected graph support
- Node and edge metadata
- Clean, predictable API
- Built-in graph algorithms
- Works in Node.js and browser
- Lightweight and extensible

---

## 📦 Installation

### npm

```bash
npm install graphnest
```

### Bower

```bash
bower install graphnest
```

### Browser Usage

```html
<script src="http://PATH/TO/graphnest.min.js"></script>
<script>
var g = new graphnest.Graph();
// build your graph here
</script>
```

---

## 🧱 Build From Source

Requires npm.

```bash
make dist
```

Build output:

```arduino
dist/
  graphnest.js
  graphnest.min.js
```

---

## ⚡ Quick Start Example

```javascript
var Graph = require("graphnest").Graph;

// Create a fresh directed graph instance
var g = new Graph();

// Register node "a" with no associated value
g.setNode("a");

// Verify node presence
g.hasNode("a");
// => true

// Register node "b" with a string value
g.setNode("b", "b's value");

// Retrieve stored value for node "b"
g.node("b");
// => "b's value"

// Register node "c" with an object payload
g.setNode("c", { k: 123 });

// Return all node ids currently in the graph
g.nodes();
// => `[ 'a', 'b', 'c' ]`

// Create a directed edge from a → b without metadata
g.setEdge("a", "b");

// Create a directed edge from c → d with metadata.
// Node "d" is auto-created if missing.
g.setEdge("c", "d", { k: 456 });

// Return every edge in the graph
g.edges();
// => `[ { v: 'a', w: 'b' },
//       { v: 'c', w: 'd' } ]`.

// Get edges that originate from node "a"
g.outEdges("a");
// => `[ { v: 'a', w: 'b' } ]`

// Get all edges connected to node "d"
g.nodeEdges("d");
// => `[ { v: 'c', w: 'd' } ]`
```

---

## 🧪 Development

Install dependencies:

```bash
npm install
```

Build distributables:

```bash
make dist
```

Run tests (if configured):

```bash
make test
```

## 🐞 Issues & Bug Reports

Report bugs or request features here:
https://github.com/Nest-Graph/graphnest/issues

Please include:
- library version
- runtime (Node/browser)
- minimal reproduction
- expected vs actual behavior

## 🤝 Contributing

Pull requests are welcome.

Suggested workflow:

1. Fork the repository
2. Create a feature branch
3. Add or update tests
4. Run build and tests
5. Submit a pull request

## 📄 License

MIT License — see the LICENSE file for details.