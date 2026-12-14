# escudo-repos

Scans a folder of downloaded repositories for agent-instruction injection, invisible
characters and high-risk instructions (remote access, credential theft, `curl | bash`,
data exfiltration), and can write corrected copies to a separate output folder. It never
edits the originals. It is triage, not a verdict — what it flags you still have to look at.
Node.js only, no dependencies, fails closed on bad input.

## Run (download and use)

```bash
# scan a folder of downloaded repos
node bin/escudo-repos.cjs <folder>

# also write corrected copies to an output folder (must be OUTSIDE the scanned folder)
node bin/escudo-repos.cjs <folder> --corregir <output-folder>
```

## Use it, but you can't copy how it works

This download is an armored build: the real engine ships encrypted and runs only when intact;
editing it or opening it with a debugger does not run the real engine; and it binds to its
install, so a copied folder stops working and you must download a fresh copy here. Honest
limit: nothing on someone else's machine is 100% reverse-proof — this stops casual copying and
automated analysis, with no server needed.

## License

See `LICENSE`.
