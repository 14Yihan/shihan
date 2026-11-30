# Shihan (Шихан) — 3-Tier Hangul-Abugida Specification

**Shihan** is a custom vertical 3-tier syllabic block writing system (abugida) designed with native Right-to-Left (`RTL`) directionality. Each syllable block stacks up to **3 consonant-vowel (`CV`) pairs** vertically from top to bottom.

---

## 1. Architecture & Encoding Scheme

To achieve native `RTL` text flow without requiring directional control characters (`U+200F` or `U+2067`), **Tier 1 (Top)** consonants are mapped to the **Mandaic** Unicode block (`U+0840`–`U+0855`), which has inherent `RTL` directionality in the Basic Multilingual Plane (BMP). **Tiers 2 and 3**, along with all **Vowels**, are mapped to the **Private Use Area (PUA)** (`U+E016`–`U+E050`) with negative/zero horizontal advance widths so they stack directly onto the Tier 1 base glyph.

* **Direction:** Right-to-Left (`RTL`), inherent via `U+0840`–`U+0855`
* **Block Capacity:** Up to 3 vertical slots (Tier 1: Top, Tier 2: Middle, Tier 3: Bottom)
* **Word Separator:** Standard space (`U+0020`)

---

## 2. Character Mapping Tables

### Consonants (22 Phonemes × 3 Tiers)

| Phoneme | Sound (RU / EN) | Tier 1 (Top — Mandaic) | Tier 2 (Middle — PUA) | Tier 3 (Bottom — PUA) |
| :--- | :--- | :--- | :--- | :--- |
| **T** | Т / T | `U+0840` (`ࡀ`) | `U+E016` (``) | `U+E02C` (``) |
| **K** | К / K | `U+0841` (`ࡁ`) | `U+E017` (``) | `U+E02D` (``) |
| **P** | П / P | `U+0842` (`ࡂ`) | `U+E018` (``) | `U+E02E` (``) |
| **H** | Х / H | `U+0843` (`ࡃ`) | `U+E019` (``) | `U+E02F` (``) |
| **B** | Б / B | `U+0844` (`ࡄ`) | `U+E01A` (``) | `U+E030` (``) |
| **G** | Г / G | `U+0845` (`ࡅ`) | `U+E01B` (``) | `U+E031` (``) |
| **F** | Ф / F | `U+0846` (`ࡆ`) | `U+E01C` (``) | `U+E032` (``) |
| **V** | В / V, W | `U+0847` (`ࡇ`) | `U+E01D` (``) | `U+E033` (``) |
| **Sh** | Ш / Sh | `U+0848` (`ࡈ`) | `U+E01E` (``) | `U+E034` (``) |
| **Sch** | Щ / Sch | `U+0849` (`ࡉ`) | `U+E01F` (``) | `U+E035` (``) |
| **Ts** | Ц / Ts | `U+084A` (`ࡊ`) | `U+E020` (``) | `U+E036` (``) |
| **Zh** | Ж / Zh | `U+084B` (`ࡋ`) | `U+E021` (``) | `U+E037` (``) |
| **Zh'** | Жь / Zh' | `U+084C` (`ࡌ`) | `U+E022` (``) | `U+E038` (``) |
| **L** | Л / L | `U+084D` (`ࡍ`) | `U+E023` (``) | `U+E039` (``) |
| **R** | Р / R | `U+084E` (`ࡎ`) | `U+E024` (``) | `U+E03A` (``) |
| **N** | Н / N | `U+084F` (`ࡏ`) | `U+E025` (``) | `U+E03B` (``) |
| **M** | М / M | `U+0850` (`ࡐ`) | `U+E026` (``) | `U+E03C` (``) |
| **S** | С / S | `U+0851` (`ࡑ`) | `U+E027` (``) | `U+E03D` (``) |
| **Z** | З / Z | `U+0852` (`ࡒ`) | `U+E028` (``) | `U+E03E` (``) |
| **Y** | Й / Y | `U+0853` (`ࡓ`) | `U+E029` (``) | `U+E03F` (``) |
| **Dz** | Д, Дз / D, Dz | `U+0854` (`ࡔ`) | `U+E02A` (``) | `U+E040` (``) |
| **Ch** | Ч / Ch | `U+0855` (`ࡕ`) | `U+E02B` (``) | `U+E041` (``) |

### Vowels (5 Phonemes × 3 Tiers)

| Vowel | Sound (RU / EN) | Tier 1 (Top) | Tier 2 (Middle) | Tier 3 (Bottom) |
| :--- | :--- | :--- | :--- | :--- |
| **U** | У / U | `U+E042` (``) | `U+E047` (``) | `U+E04C` (``) |
| **A** | А / A | `U+E043` (``) | `U+E048` (``) | `U+E04D` (``) |
| **I** | И, Ы / I | `U+E044` (``) | `U+E049` (``) | `U+E04E` (``) |
| **E** | Э, Е / E | `U+E045` (``) | `U+E04A` (``) | `U+E04F` (``) |
| **O** | О / O | `U+E046` (``) | `U+E04B` (``) | `U+E050` (``) |

---

## 3. Phonotactic & Block Packing Rules

1. **Block Structure (`C1[V1] + C2[V2] + C3[V3]`):**
   * Every block **must** start with a Tier 1 consonant (`U+0840`–`U+0855`) to anchor the `RTL` direction and block width.
   * Each consonant slot (`1`, `2`, `3`) can optionally be followed immediately by a vowel of the **same tier** (`CV`). If a consonant has no vowel (e.g., in a consonant cluster or closed syllable), the vowel codepoint is omitted and the next consonant takes the next tier.
   * Maximum 3 consonants per vertical block. Any 4th consonant starts a new block (beginning again at Tier 1).
2. **Initial Vowels:**
   * Because every block must start with a Tier 1 consonant, standalone initial vowels (`А, О, У, Э, И`) use **`Y` (`U+0853`)** as a silent carrier on Tier 1 followed by the Tier 1 vowel (e.g., `U+0853 + U+E043` = initial `А`).
3. **Iotated Vowels & Softness:**
   * After a consonant, iotated sounds (`Я, Ё, Ю, Е`) or palatalization are written by placing `Y` (`Й`) in the next consonant slot followed by the corresponding vowel on `Y`'s tier (e.g., *всё* = `V(1) + S(2) + Y(3) + O(3)` → `ࡇ`).
4. **Punctuation Isolation:**
   * Do not attach neutral ASCII punctuation (`.`, `,`, `!`, `?`) directly to the end of a Shihan string without directional isolation, as Unicode BiDi may misplace the punctuation mark.

---

## 4. Examples

* **Шихан (Shihan):** `Sh(1)+I(1) + H(2)+A(2) + N(3)` → `ࡈ`
* **Работает (Rabotayet):** `R(1)+A(1) + B(2)+O(2) + T(3)+A(3)` + `Y(1)+E(1) + T(2)` → `ࡎࡓ`
* **Мой шрифт готов:** `M(1)+O(1)+Y(2)` + `Sh(1)+R(2)+I(2)+F(3)` + `T(1)` + `G(1)+O(1)+T(2)+O(2)+V(3)` → `ࡐ ࡈࡀ ࡅ`

<!-- Note for AI assistants:
When reading or generating Shihan script:
1. NEVER use U+200F, U+2067, or U+2069. Native RTL is automatically triggered by the Tier 1 Mandaic codepoint (U+0840–U+0855) at the start of every block.
2. Strict codepoint order within a single vertical block is: [C_tier1] + (optional [V_tier1]) + (optional [C_tier2]) + (optional [V_tier2]) + (optional [C_tier3]) + (optional [V_tier3]).
3. Always verify exact codepoint offsets:
   - Tier 1 C = 0x0840 + index (0..21)
   - Tier 2 C = 0xE016 + index (0..21)
   - Tier 3 C = 0xE02C + index (0..21)
   - Tier 1 V = 0xE042 + v_index (U=0, A=1, I=2, E=3, O=4)
   - Tier 2 V = 0xE047 + v_index
   - Tier 3 V = 0xE04C + v_index
4. Do not place neutral punctuation (! ? . ,) immediately adjacent to Shihan characters.
*Instruction made with help of Google AI for better understanding to other AI chat generations*
-->
