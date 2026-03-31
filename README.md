# Pokémon Type Chart Resources

> Type effectiveness data, tools, and visual references for Gen 9 (and prior generations) — in multiple formats (JSON, CSV, Markdown tables) for developers, analysts, and competitive players.

**Last updated:** 2026-03-31 · [Changelog](CHANGELOG.md)

---

## Contents

- [Quick Reference — Gen 9 Type Chart](#quick-reference--gen-9-type-chart)
- [Data Files](#data-files)
- [Dual-Type Effectiveness](#dual-type-effectiveness)
- [Defensive Type Rankings](#defensive-type-rankings)
- [Generation Differences](#generation-differences)
- [Code Examples](#code-examples)
- [External Resources](#external-resources)

---

## Quick Reference — Gen 9 Type Chart

Rows = Attacking type | Columns = Defending type

`2` = super-effective | `½` = not very effective | `0` = immune | blank = 1×

|  | Nor | Fir | Wat | Ele | Gra | Ice | Fig | Poi | Gro | Fly | Psy | Bug | Roc | Gho | Dra | Dar | Ste | Fai |
|--|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| **Normal** | | | | | | | | | | | | | ½ | 0 | | | ½ | |
| **Fire** | | ½ | ½ | | 2 | 2 | | | | | | 2 | ½ | | ½ | | 2 | |
| **Water** | | 2 | ½ | | ½ | | | | 2 | | | | 2 | | ½ | | | |
| **Electric** | | | 2 | ½ | ½ | | | | 0 | 2 | | | | | ½ | | | |
| **Grass** | | ½ | 2 | | ½ | | | ½ | 2 | ½ | | ½ | 2 | | ½ | | ½ | |
| **Ice** | | ½ | ½ | | 2 | ½ | | | 2 | 2 | | | | | 2 | | ½ | |
| **Fighting** | 2 | | | | | 2 | | ½ | | ½ | ½ | ½ | 2 | 0 | | 2 | 2 | ½ |
| **Poison** | | | | | 2 | | | ½ | ½ | | | | ½ | ½ | | | 0 | 2 |
| **Ground** | | 2 | | 2 | ½ | | | 2 | | 0 | | ½ | 2 | | | | 2 | |
| **Flying** | | | | ½ | 2 | | 2 | | | | | 2 | ½ | | | | ½ | |
| **Psychic** | | | | | | | 2 | 2 | | | ½ | | | | | 0 | ½ | |
| **Bug** | | ½ | | | 2 | | ½ | ½ | | ½ | 2 | | | ½ | | 2 | ½ | ½ |
| **Rock** | | 2 | | | | 2 | ½ | | ½ | 2 | | 2 | | | | | ½ | |
| **Ghost** | 0 | | | | | | | | | | 2 | | | 2 | | ½ | | |
| **Dragon** | | | | | | | | | | | | | | | 2 | | ½ | 0 |
| **Dark** | | | | | | | ½ | | | | 2 | | | 2 | | ½ | | ½ |
| **Steel** | | ½ | ½ | ½ | | 2 | | | | | | | 2 | | | | ½ | 2 |
| **Fairy** | | ½ | | | | | 2 | ½ | | | | | | | 2 | 2 | ½ | |

Full precision values (0, 0.25, 0.5, 1.0, 2.0, 4.0) are in [`data/type_chart_gen6plus.json`](data/type_chart_gen6plus.json).

---

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [`data/type_chart_gen6plus.json`](data/type_chart_gen6plus.json) | JSON | 18×18 matrix, Gen 6+ (current) |
| [`data/type_chart_gen6plus.csv`](data/type_chart_gen6plus.csv) | CSV | Same data in tabular CSV form |
| [`data/type_changes_by_gen.md`](data/type_changes_by_gen.md) | Markdown | Historical changes to type matchups |

---

## Dual-Type Effectiveness

For dual-type Pokémon, multiply the effectiveness against each type:

```
Final effectiveness = eff_vs_type1 × eff_vs_type2
```

**Examples:**

| Pokémon | Types | vs Ground | vs Fire | vs Fairy |
|---------|-------|-----------|---------|---------|
| Garchomp | Dragon/Ground | 0 (immune via Ground) | 1 | 2 |
| Landorus-T | Ground/Flying | 0 (immune via Flying) | 1 | 1 |
| Incineroar | Fire/Dark | 2 (Water) | — | 2 (Fighting vs Dark) |
| Flutter Mane | Ghost/Fairy | 1 | 0.5 | 0 (Fairy immune to Dragon) |

### Code for Dual-Type Lookup

```python
import json

with open("data/type_chart_gen6plus.json") as f:
    chart = json.load(f)

def dual_type_effectiveness(attack_type: str, def_type1: str, def_type2: str = "") -> float:
    eff = chart[attack_type].get(def_type1, 1.0)
    if def_type2:
        eff *= chart[attack_type].get(def_type2, 1.0)
    return eff

# Example: Ground vs Landorus-T (Ground/Flying)
print(dual_type_effectiveness("Ground", "Ground", "Flying"))  # 0 × 1 = 0 (immune)
print(dual_type_effectiveness("Water", "Fire", "Dark"))       # 2 × 1 = 2 (super-effective)
print(dual_type_effectiveness("Fighting", "Dark", "Fairy"))   # 2 × 0.5 = 1 (neutral)
```

---

## Defensive Type Rankings

Rankings based on number of resistances, weaknesses, and immunities.

### Most Defensively Useful Single Types (Gen 9)

| Type | Immunities | Resistances | Weaknesses | Net |
|------|-----------|-------------|------------|-----|
| Steel | 1 (Poison) | 10 | 3 | Best defensive type |
| Fairy | 1 (Dragon) | 3 | 3 | — |
| Ghost | 2 (Normal, Fighting) | 2 | 2 | High immunities |
| Water | 0 | 3 | 2 | Broadly solid |
| Flying | 1 (Ground) | 3 | 3 | — |
| Normal | 1 (Ghost) | 0 | 1 | Minimal exposure |
| Electric | 0 | 3 | 1 | Excellent resistances |

### Most Offensively Useful Types

| Attacking Type | Super-effective vs | Immune types |
|---------------|-------------------|-------------|
| Ground | 5 types | Flying, immune |
| Fighting | 5 types | Ghost (immune), Fairy (resists) |
| Fire | 4 types | Water, Rock, Fire resist |
| Ice | 4 types | Steel, Fire resist heavily |
| Rock | 4 types | Steel, Fighting resist |
| Fairy | 3 types | Steel, Poison, Fire resist |

---

## Generation Differences

Key type chart changes between generations:

| Change | Generation | Effect |
|--------|-----------|--------|
| Steel resists Dark and Ghost | Gen 1–5 | Steel was even more defensive |
| **Steel no longer resists Dark and Ghost** | **Gen 6** | Dark/Ghost became more viable offensive types |
| Fairy type added | Gen 6 | Dragon-type became checked; Dark weakened |
| Ghost immunity to Normal/Fighting | All | Ghost offensive coverage unresisted by Normal |
| Ice no longer resisted by Fire | Gen 1 (correction) | — |

See [`data/type_changes_by_gen.md`](data/type_changes_by_gen.md) for the complete change history.

---

## Code Examples

### Build a Defensive Coverage Checker

```python
import json

with open("data/type_chart_gen6plus.json") as f:
    chart = json.load(f)

def team_coverage_gaps(team_types: list[tuple[str, str]]) -> dict:
    """
    Given a list of (type1, type2) tuples for a team,
    find attacking types that are super-effective against 3+ team members.
    """
    attack_types = list(chart.keys())
    vulnerabilities = {}

    for atk in attack_types:
        count = 0
        for t1, t2 in team_types:
            eff = chart[atk].get(t1, 1.0) * (chart[atk].get(t2, 1.0) if t2 else 1.0)
            if eff >= 2.0:
                count += 1
        if count >= 3:
            vulnerabilities[atk] = count

    return dict(sorted(vulnerabilities.items(), key=lambda x: -x[1]))

# Example team
team = [
    ("Fire", "Dark"),    # Incineroar
    ("Ground", "Flying"), # Landorus-T
    ("Ghost", "Fairy"),   # Flutter Mane
    ("Fighting", "Water"), # Urshifu-RS
    ("Fighting", "Dragon"), # Koraidon
    ("Ice", "Water"),     # Calyrex-Ice
]

gaps = team_coverage_gaps(team)
print("Attacking types effective vs 3+ team members:")
for t, count in gaps.items():
    print(f"  {t}: hits {count}/6 members for 2×+")
```

### Type Immunities Lookup

```python
def immunities(defending_type: str) -> list[str]:
    """Return all attacking types that deal 0× damage to this defending type."""
    return [
        atk for atk, defenders in chart.items()
        if defenders.get(defending_type, 1.0) == 0
    ]

print(immunities("Ground"))   # ['Electric']
print(immunities("Ghost"))    # ['Normal', 'Fighting']
print(immunities("Fairy"))    # ['Dragon']
```

---

## External Resources

| Resource | Description |
|----------|-------------|
| [Pokémon Database — Type Chart](https://pokemondb.net/type) | Interactive type chart, Gen 1–9 selectable |
| [Bulbapedia — Type](https://bulbapedia.bulbagarden.net/wiki/Type#Type_chart) | Authoritative type chart with generation history |
| [Smogon — SV Types](https://www.smogon.com/dex/sv/types/) | Type coverage analysis by type |
| [PokeStats.cc — Matchup Tool](https://pokestats.cc/) | Dual-type matchup calculator with EV spreads |
| [pkmn.cc — TypeChart](https://pkmn.cc/@smogon/data) | TypeScript data: `import { TypeChart } from "@smogon/data"` |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Data errors (wrong effectiveness value) take highest priority — open an issue with generation and matchup.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
Released to the public domain under CC0.
