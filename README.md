# Blox Fruits Values JSON (December 2026 · 108 Live Assets)

Open, machine-readable dataset and reference formulas for **Blox Fruits** trading economies—covering **108 tracked assets** (Physical Fruits, Permanent Fruits, Gamepasses, 2026 Limited Skins & Relics, and Enchant Scrolls) plus Roblox's in-game **40% Beli price-difference cap** validation rule.

Built for Discord trading bots, Roblox analytics tools, wiki maintainers, and spreadsheet trackers.

- Live Interactive 4v4 Calculator: **[Blox Fruits Trade Calculator (FruitTradeCalc)](https://fruittradecalc.org/)**
- Live 4h Normal & 2h Mirage Dealer Tracker: **[Blox Fruits Stock Tracker](https://fruittradecalc.org/stock)**
- Dedicated Value Databases: **[2026 Limited Skins & Relics](https://fruittradecalc.org/values/limiteds)** · **[Blox Fruits Gamepass Values](https://fruittradecalc.org/values/gamepasses)** · **[Kitsune Value & 90-Day History](https://fruittradecalc.org/values/kitsune)**
- Free Embeddable Calculator & Market Stats: **[2026 Blox Fruits Trading Statistics](https://fruittradecalc.org/trading-stats)**

---

## Verified December 2026 Reference Snapshot

### Top 2026 Limited Skins & Relics
| Slug | Name | Trade Value | ±10% Real Band | Demand | Trend |
| --- | --- | ---: | --- | :---: | --- |
| `rabid-dog-blade` | Rabid Dog Blade | 18,720,000,000 | 16.85B – 20.59B | 10/10 | Overpaid |
| `doghouse-frame-break` | Doghouse (Frame Break) | 10,470,000,000 | 9.42B – 11.52B | 9/10 | Rising |
| `galaxy-empyrean-kitsune` | Galaxy Empyrean Kitsune | 9,600,000,000 | 8.64B – 10.56B | 10/10 | Overpaid |
| `parrot` | Parrot | 7,480,000,000 | 6.73B – 8.23B | 9/10 | Stable |
| `ember-west-dragon` | Ember West Dragon | 7,300,000,000 | 6.57B – 8.03B | 10/10 | Overpaid |
| `dog-blade` | Dog Blade | 1,920,000,000 | 1.73B – 2.11B | 9/10 | Rising |
| `red-lightning` | Red Lightning | 1,920,000,000 | 1.73B – 2.11B | 9/10 | Rising |
| `fiend-yeti` | Fiend Yeti | 1,300,000,000 | 1.17B – 1.43B | 9/10 | Rising |
| `celestial-pain` | Celestial Pain | 1,170,000,000 | 1.05B – 1.29B | 9/10 | Rising |
| `torment-pain` | Torment Pain | 340,000,000 | 306M – 374M | 9/10 | Rising |
| `divine-portal` | Divine Portal | 260,000,000 | 234M – 286M | 9/10 | Overpaid |

### Core Mythical Fruits & Gamepasses
| Slug | Physical Value | Permanent Value | In-Game Beli | Demand |
| --- | ---: | ---: | ---: | :---: |
| `dragon-west` | 2,880,000,000 | 5,200,000,000 | $15,000,000 | 10/10 |
| `dragon-east` | 2,400,000,000 | 5,200,000,000 | $15,000,000 | 9/10 |
| `kitsune` | 480,000,000 | 4,500,000,000 | $8,000,000 | 9/10 |
| `control` | 90,000,000 | 4,500,000,000 | $3,200,000 | 8/10 |
| `tiger` | 80,000,000 | 3,000,000,000 | $5,000,000 | 9/10 |
| `dough` | 30,000,000 | 2,400,000,000 | $2,800,000 | 10/10 |
| `fruit-storage` (+1 Storage) | 270,000,000 | 400 Robux | Cap Exempt | 10/10 |
| `dark-blade` | 850,000,000 | 1,200 Robux | Cap Exempt | 9/10 |
| `fruit-notifier` | 2,640,000,000 | 2,700 Robux | Cap Exempt | 9/10 |

---

## Reference 40% Beli Cap Formula (JavaScript)

```js
export function checkBeliCap(sideA, sideB) {
  const hasExempt = [...sideA, ...sideB].some(
    (item) => item.category === "Gamepass" || item.isPermanent
  );
  if (hasExempt) return { allowed: true, reason: "Exempt via Perm/Gamepass" };

  const sumA = sideA.reduce((acc, i) => acc + (i.beli || 0), 0);
  const sumB = sideB.reduce((acc, i) => acc + (i.beli || 0), 0);
  const hi = Math.max(sumA, sumB);
  const lo = Math.min(sumA, sumB);
  if (hi === 0) return { allowed: true, diffPct: 0 };

  const diffPct = ((hi - lo) / hi) * 100;
  return { allowed: diffPct <= 40, diffPct: Number(diffPct.toFixed(1)) };
}
```

## Machine-Readable Endpoints
- Full LLM/Bot Markdown Snapshot: `https://fruittradecalc.org/llms-full.txt`
- Methodology & ±10% Spread Documentation: [How Values Are Set](https://fruittradecalc.org/how-values-are-set)

> Disclaimer: Independent community dataset maintained for research and player utility. Not affiliated with Roblox Corporation or Gamer Robot Inc.
