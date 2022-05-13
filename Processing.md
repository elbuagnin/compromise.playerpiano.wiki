# Custom Processing
## Files & Directories
#### Player Piano Worker
```compromise.playerpiano/workers/processor.js```
#### Calling Module Data File Path
```project-home/sequencing-data/doc-processors```
## Purpose
The processor files allow the calling module to create custom processing files to be called directly by the sequence instructions. This way, the calling module can process the document with resources beyond that available in Compromise or Player Piano.
## Example
### Calling Instruction in sequence.json
```
"Expand Contractions": {
    "order": "1",
    "action": "process",
    "parseBy": "process",
    "scope": "document",
    "source": "payload",
    "payload": { "process": "expand-contractions" }
  },
```
### File from Payload: expand-contractions.js
```
export default function processor(doc) {
  doc.contractions().expand();
}
```
## File Name and Exported Function
* The name of the file can be anything and needs to be designated in the "payload."
* The exported function has to be named processor should take the document object as an argument:
```export default function processor(doc)```
