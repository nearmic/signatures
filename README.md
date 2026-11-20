# NearMic signatures

Recorder signatures for the [NearMic](https://nearmic.github.io/signatures/) Android app, served by GitHub Pages:

- `signatures.json`: the current signature set (schema: `core/signatures/SCHEMA.md` in the app repository)
- `signatures.json.sig`: Ed25519 signature of the exact bytes of `signatures.json`, Base64

The app accepts a set only if the signature is valid for a key built into the app and its `setVersion` is
newer than the set it already has. Editing these files without re-signing makes the app ignore them.

## Publishing a new set
1. Edit `signatures.json`, increase `setVersion`.
2. Sign offline, from the app repository: `./gradlew :tools:signer:run --args="sign <private-key-file> <path>/signatures.json"`
3. Commit both files and push. Apps pick the set up within a day.
