# Contributing

## Reporting Data Errors

Type chart values are factual. If you find an incorrect effectiveness value:
1. Open an Issue: `Data error: [attack type] vs [defend type] Gen X`
2. Include the correct value with source (Bulbapedia preferred)

## Adding Generation Data

Historical type charts (Gen 1–5) are welcome. Create `data/type_chart_genX.json` following the same schema as `data/type_chart_gen6plus.json`.

## Code Examples

New code examples should:
- Use only standard library + pandas/numpy (no heavy ML dependencies)
- Produce correct output verifiable against the JSON data
- Include a one-line docstring

## Do Not Add

- Tier lists or competitive opinions
- Tools that require API keys or accounts
- Resources already covered in awesome-competitive-pokemon
