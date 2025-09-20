Below are three high-leverage simplifications to remove repetition, shorten branches, and make the `pii-cloak` script easier to read and understand. 

## 1 Drop `--output-format` (or infer from filename)
Impact: deletes an argument, two validations, and a branch; makes the CLI clearer since only Markdown is supported.

- Update the usage to remove --output-format.
- If you want future-proofing without the switch, accept an optional --outbase (or just rely on --outdir + stem) and always write .md and .json.

```python
"""
Usage:
    pii-cloak mask --infile=<path> --outdir=<dir> [--strategy=<strategy>]
"""
```

Remove this check:

```python
if output_format.lower() != 'markdown':
    raise ValueError("Unsupported output format ...")
```

And simplify the call site accordingly.

If you prefer to infer instead of delete, accept --out=<path> and derive the format from the extension; otherwise default to markdown.

## 2 Extract policy construction into one small function with a template map
Impact: removes the long block of repeated with_entity_strategy(...) calls and concentrates strategy logic in one place.

```python
def build_policy(strategy: str) -> MaskingPolicy:
    """Return a MaskingPolicy for 'redact' or 'replace'."""
    if strategy == "replace":
        return MaskingPolicy(
            default_strategy=Strategy(
                kind=StrategyKind.SURROGATE,
                parameters={"seed": "testcloak-consistent"},
            ),
            seed="testcloak-consistent",
        )

    # 'redact' default + entity overrides
    tmpl = Strategy(kind=StrategyKind.TEMPLATE, parameters={"template": "[REDACTED]"})
    policy = MaskingPolicy(default_strategy=tmpl)

    entity_templates = {
        "EMAIL_ADDRESS": "[EMAIL]",
        "PERSON": "[NAME]",
        "DATE_TIME": "[DATE]",
        "PHONE_NUMBER": "[PHONE]",
        "LOCATION": "[LOCATION]",
        "CREDIT_CARD": "[CARD-****]",
    }
    for label, token in entity_templates.items():
        policy = policy.with_entity_strategy(
            label,
            Strategy(kind=StrategyKind.TEMPLATE, parameters={"template": token}),
        )
    return policy

```



Then in process_pdf:

```python
policy = build_policy(strategy)
cloak_engine = CloakEngine(default_policy=policy)


```

## 3 Centralize export + file writing (1 render function, 1 paths function, 2 tiny writers)

Impact: removes the nested hasattr(...) checks and duplicated file-naming logic; shortens process_pdf to a linear, readable flow.

```python
def render_markdown(doc, *, title: str, entities_found: int, entities_masked: int) -> str:
    """Return markdown for a Docling-like document, with graceful fallback."""
    if hasattr(doc, "export_to_markdown"):
        md = doc.export_to_markdown()
        if md:
            return md

    # Fallback: simple stitched markdown
    parts = [f"# {title}", "", f"**Entities Found:** {entities_found}", f"**Entities Masked:** {entities_masked}", ""]
    if getattr(doc, "texts", None):
        for t in doc.texts:
            txt = getattr(t, "text", "")
            if txt:
                parts.append(txt)
                parts.append("")
    if getattr(doc, "tables", None):
        for tbl in doc.tables:
            if hasattr(tbl, "to_markdown"):
                parts.append(tbl.to_markdown())
                parts.append("")
    return "\n".join(parts).strip() + "\n"


def make_paths(base: str, outdir: Path, strategy: str):
    """Return (unmasked_md, masked_md, cloakmap_json) paths with strategy suffixing."""
    suffix = ".replace" if strategy == "replace" else ""
    return (
        outdir / f"{base}.unmasked.md",
        outdir / f"{base}.masked{suffix}.md",
        outdir / f"{base}.cloakmap{suffix}.json",
    )


def write_text(path: Path, content: str) -> None:
    """Write UTF-8 text to a file."""
    path.write_text(content, encoding="utf-8")


def write_json(path: Path, payload: dict) -> None:
    """Write pretty JSON to a file."""
    path.write_text(json.dumps(payload, indent=2, default=str), encoding="utf-8")

```

Then process_pdf becomes straight-line and DRY:

```python
policy = build_policy(strategy)
cloak_engine = CloakEngine(default_policy=policy)
mask_result = cloak_engine.mask_document(docling_doc)

unmasked_md = render_markdown(
    docling_doc,
    title="Unmasked Document",
    entities_found=mask_result.entities_found,
    entities_masked=mask_result.entities_masked,
)
masked_md = render_markdown(
    mask_result.document,
    title=f"Masked Document (Strategy: {strategy})",
    entities_found=mask_result.entities_found,
    entities_masked=mask_result.entities_masked,
)

unmasked_path, masked_path, cloakmap_path = make_paths(base_name, outdir_path, strategy)
write_text(unmasked_path, unmasked_md)
write_text(masked_path, masked_md)

cloakmap_obj = mask_result.cloakmap
cloakmap_dict = (
    cloakmap_obj.to_dict() if hasattr(cloakmap_obj, "to_dict")
    else vars(cloakmap_obj) if hasattr(cloakmap_obj, "__dict__")
    else {"entities_found": mask_result.entities_found, "entities_masked": mask_result.entities_masked}
)
write_json(cloakmap_path, cloakmap_dict)

```

### Bonus micro-tweaks (optional, tiny wins)

- Use sys.exit(main()) at the bottom (conventional).
- Use a tiny log(step: str) helper for the ✓ lines if you want to keep the friendly output while trimming repeated print(...).
- Let exceptions bubble to main() and print exactly once (you already do this; keep it).
