The server provides the following commands through the `workspace/executeCommand` request:

## texlab.cleanAuxiliary

Removes the auxiliary files produced by compiling the specified LaTeX document.
At the moment, this command simply calls `latexmk -c` with the currently configured output directory.

**Parameters**

- `document`: `TextDocumentIdentifier` (_Required_)

## texlab.cleanArtifacts

Removes the auxiliary files and the artifacts produced by compiling the specified LaTeX document.
At the moment, this command simply calls `latexmk -C` with the currently configured output directory.

**Parameters**

- `document`: `TextDocumentIdentifier` (_Required_)

## texlab.changeEnvironment

Upon receiving a `newName` through the `params`, changes the name of the inner-most environment that contains the specified position.
 
**Parameters**

- `params`: `ChangeEnvironmentParams` (_Required_)

**Types**

```ts
interface ChangeEnvironmentParams {
    textDocument: TextDocumentIdentifier;
    position: Position;
    newName: string;
}
```

## texlab.findEnvironments

Returns a list of all environments that contain the specified position.
 
**Parameters**

- `params`: `TextDocumentPositionParams` (_Required_)

**Returns**

`EnvironmentLocation[]`

**Types**

```ts
interface EnvironmentLocation {
    name: {
        text: string;
        range: Range;
    };
    fullRange: Range;
}
```

## texlab.showDependencyGraph

Returns a description of the dependency graph in DOT format.

**Parameters**

None

**Returns**

`string` (A description of the graph in [`DOT`](https://graphviz.org/doc/info/lang.html) format)

## texlab.cancelBuild

Cancels all currently active build requests (including builds triggered by `texlab.build.onSave`)

**Parameters**

None