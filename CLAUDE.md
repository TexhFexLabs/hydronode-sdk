# hydronode-sdk

Small clients for Python, MicroPython, Node, Go and shell. `PROTOCOL.md` describes the wire protocol.

```bash
python3 tools/generate_vectors.py    # writes vectors/, CI fails if the result differs from the commit
python3 python/test_hydronode.py
node --test node/test.mjs
(cd go && go vet ./... && go test ./...)
bash shell/test.sh
```

- `vectors/signature-vectors.json` is the reference for the device signature. Backend, Arduino library and CLI hold copies.
  Change the generator here first, then replace the copies. A changed vector means devices in the field stop working
  unless the backend accepts both.
- One file per language, no dependencies. Users copy the file into their project.
- Keep all languages at the same behaviour, the Python file must also run on MicroPython.
- Commits are short, GPG-signed and without an AI trailer. Pull requests, merges and tags only when the maintainer asks.
