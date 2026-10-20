# MaterialXView UDIM binding repro

Assets for the explicit-material-binding fix on `codex/fix-viewer-udim-bindings`.

- `before.png`: both squares incorrectly receive the UDIM material.
- `after.png`: the left square remains tiled and the right keeps its explicit green material.
- `udim-two-squares.zip`: standalone two-square glTF/MaterialX repro with three CC0 MDL SDK example textures.

These are actual 640x320 MaterialXView captures from the same Linux/Mesa llvmpipe
environment, using the unmodified `d07921060b8f44cd2eac963b08c608d7fdb9fec6`
baseline and the explicit-binding fix. The tiled square's pixels are unchanged;
the plain square changes from the tiled image to uniform green. Both captures exit
successfully. Asset attribution is included inside the repro ZIP.
