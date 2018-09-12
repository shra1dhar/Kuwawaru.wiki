## **Docs - Roadmap**
### Decentralised Network
* All nodes are independent of each other. Transaction in one node isn't affecting the other one in any manner.
* In package.json we have added different nodes under the script section.
* Consider `nodemon` as _process.argv[0]_, `--watch dev -e js dev/networkNode.js` as _process.argv[1]_ and rest ports like `3001` as _process.argv[2]_.
* In **networkNode.js** port has been changed to `port = process.argv[2];`
* To make each node aware of the url it's hosted on, we will add snippet of `http://localhost:3001` (similarly for other ports too) in package.json.