# Getting Started
## Installation
```
npm install spencermountain/compromise
npm install elbuagnin/compromise.playerpiano
```

## Register plugin and call the method
#### Example
```
import http from "http";
import { readFile } from "fs";
import nlp from "compromise";
import playerpiano from 'compromise.playerpiano';

function test() {
  readFile("./sample.txt", "utf8", (err, data) => {
    if (err) {
      throw new Error(err);
    }

    nlp.plugin(playerpiano);
    const doc = nlp(data);
    doc.sequence();

    doc.debug();
  });
}

function requestListener(req, res) {
  res.writeHead(200);
  test();
  res.end("Player Piano Test::");
}

const server = http.createServer(requestListener);
server.listen(8080);
```
* ```nlp.plugin(playerpiano);``` - registers 'playerpiano' as method of compromise
* ```const doc = nlp(data);``` - creates an instance of the compromise object, doc.
* ```doc.sequence();``` - runs the sequence on doc, matching, modifying, & tagging
