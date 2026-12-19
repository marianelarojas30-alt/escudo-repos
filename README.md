# escudo-repos

![escudo-repos — attack → blocked, methods private](docs/demo.gif)

**Methods kept private. Results shown. Attacked by my own red team.**  
📊 **[Robustness & Cybersecurity Evidence →](EVIDENCE.md)** — Flags and **corrects** planted agent-instructions in a copy — never edits your originals. 18/18 tests, 10 red-team cases. Built to EU AI Act Art. 15 / Annex IV and mapped to OWASP, NIST, MITRE ATLAS, ISO/IEC. Every number measured.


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

## Use it — the mechanism is protected

The engine ships **encrypted** and runs only when the file is intact. If it is edited or opened
with a debugger, it does not run the real engine — so **how it works cannot be read or copied**.

Honest limit: the download is free, so the file itself can be copied like any file; what is
protected is the *mechanism* (how it works), not the bytes. No software that runs on someone
else's machine is 100% reverse-proof given unlimited effort. No server required.

## License

PolyForm Noncommercial 1.0.0. Commercial use requires a paid license. Copyright 2026 Marianela Bourgault.
