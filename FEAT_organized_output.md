# Organized Output for pii-cloak script

Make the `pii-cloak' script's "exhaust" obvious, reproducible, and easy to diff/clean up—without bloating the project.

## Goals

- Group by input, strategy, and run so nothing gets overwritten.
- Keep artifact names predictable and greppable.
- Capture what/when/how in a single manifest.json so people don’t have to reverse-engineer context.

## Ultra-simple directory layout

One folder per input PDF. 



```
<outdir>/
└── <input_base>/                 # e.g., email/
    ├── unmasked.md               # always the plain markdown
    ├── masked.redact.md          # present if you ran --strategy=redact or if no --strategy is passed since redact is the default mode
    ├── cloakmap.redact.json      # present if you ran --strategy=redact or if no --strategy is passed since redact is the default mode
    ├── masked.replace.md         # present if you ran --strategy=replace
    ├── cloakmap.replace.json     # present if you ran --strategy=replace
    └── manifest.json             # tiny, optional, points to the files above

```

### Why this works

- Zero guesswork: "everything for email.pdf is under outdir/email/."
- Low ceremony: only 3–5 files, human-readable names, strategy baked into filename.

## Minimal code changes

Replace your path builder with this (keeps your script single-file and tiny).


```python
#!/usr/bin/env python
from pathlib import Path
from typing import Tuple, Dict

def build_output_paths(outdir: Path, infile: Path, strategy: str
                       ) -> Tuple[Path, Path, Path, Path]:
    """Return (base_dir, unmasked_md, masked_md, cloakmap_json).
    
    base_dir: <outdir>/<input_base>/
    Filenames:
      - unmasked.md
      - masked.<strategy>.md
      - cloakmap.<strategy>.json
    """
    base_dir = outdir / infile.stem
    base_dir.mkdir(parents=True, exist_ok=True)

    unmasked_md = base_dir / "unmasked.md"
    masked_md = base_dir / f"masked.{strategy}.md"
    cloakmap_json = base_dir / f"cloakmap.{strategy}.json"
    manifest_json = base_dir / "manifest.json"
    return base_dir, unmasked_md, masked_md, cloakmap_json
```

Use it inside `process_pdf`:

```python
base_dir, unmasked_path, masked_path, cloakmap_path = build_output_paths(
    Path(outdir), Path(infile), strategy
)
```

Keep your existing write_text / write_json calls.

## Tiny manifest (optional but helpful)

Stick to the bare minimum; overwrite it each run:

```python
def write_manifest(path: Path, *, infile: Path, strategy: str,
                   unmasked: Path, masked: Path, cloakmap: Path,
                   entities_found: int, entities_masked: int, version: str) -> None:
    """Write a minimal manifest that points to the latest outputs."""
    payload: Dict[str, object] = {
        "tool": "pii-cloak",
        "version": version,
        "input_pdf": str(infile),
        "strategy": strategy,
        "counts": {"entities_found": entities_found, "entities_masked": entities_masked},
        "artifacts": {
            "unmasked_md": str(unmasked.name),
            "masked_md": str(masked.name),
            "cloakmap_json": str(cloakmap.name),
        },
    }
    path.write_text(json.dumps(payload, indent=2), encoding="utf-8")

```

Call it at the end of process_pdf:

```python
write_manifest(
    base_dir / "manifest.json",
    infile=infile_path,
    strategy=strategy,
    unmasked=unmasked_path,
    masked=masked_path,
    cloakmap=cloakmap_path,
    entities_found=mask_result.entities_found,
    entities_masked=mask_result.entities_masked,
    version=__version__,
)

```