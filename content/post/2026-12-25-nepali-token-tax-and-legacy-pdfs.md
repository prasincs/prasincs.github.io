---
title: "The 5× Nepali token tax, and four real bugs across 17 LLM tokenizers"
date: 2026-12-25T11:45:00-08:00
draft: true
TocOpen: true
categories:
- ai
- nlp
tags:
- nepali
- tokenizers
- akshar
- rust
---

*Benchmarking 17 Nepali, Indic, and frontier multilingual tokenizers on grounded Nepali legal QA and legacy Preeti PDFs — and the four Devanagari bugs that showed up along the way.*

> **Disclaimer:** An early draft of this post was generated with AI assistance from my benchmark results and records. I edited it from there.

While building [akshar](https://github.com/prasincs/akshar) — a pure-Rust PDF and image converter for Nepali legal documents — I kept running into two compounding problems whenever people fine-tune or evaluate LLMs on Nepali law:

1. **Before tokenization starts**, decades of official Nepali PDFs aren't stored in Unicode Devanagari at all. They use legacy ASCII-mapped TrueType fonts (*Preeti*, *Kantipur*, *Fontasy Himali TT*, *Sagarmatha*, *Kanchan*, *PCS NEPALI*) or Private Use Area (`U+F0xx`) codepoints. *"नेपाल सरकारको निर्णय अनुसार..."* sits inside the PDF text layer as:
   ```text
   g]kfn ;/sf/sf] lg0f{o cg';f/ ldlt @)*!÷)$÷!% b]lv of] lgodfjnL nfu' x'g]5 .
   ```
   Every subword tokenizer silently encodes that into **4.4–5.4 garbage Latin and punctuation tokens per word**.
2. **Even on clean Unicode Devanagari**, tokenizers impose very different costs — a **5.03× best-to-worst spread** (`1.40` to `6.89` tokens per lexical word, up to **5.34×** an English reference) — and several widely used tokenizers have silent Devanagari bugs that only show up when you inspect per-token structural splits and round-trip character preservation.

To make these trade-offs reproducible and invite other Nepali and Indic NLP labs to submit their tokenizers, I put together [`nepali-tokenizer-bench`](https://github.com/prasincs/nepali-tokenizer-bench): a standalone, zero-Rust, revision-pinned `uv` benchmark evaluating **17 tokenizers** across **355 grounded synthetic Nepali legal QA docs** (`chhatramani/nepal-legal-qa-benchmark_v1`, CC-BY-4.0, generated from 9 Nepali statutes, Markdown-stripped, 43,739 lexical words / 779 KB), **214 unique parallel Nepali↔English pairs** (16 literal legal clauses + 198 deduplicated `Helsinki-NLP/opus-100` `en-ne` test pairs, 2,788 English tokens), **18 multi-font legacy TTF clauses** (*Preeti*, *Fontasy Himali TT*, *PCS NEPALI*, and *PUA `U+F0xx`*), code-mixed legal citations, and Romanized Nepali.

## A 5× spread — and which open LLMs win without CPT

![Nepali token cost and normalized context density across 17 tokenizers](/assets/images/nepali-tokenizer/nepali_token_tax.svg)

To avoid a common benchmark trap — where a Nepali-only tokenizer like `NepBERTa` looks "~0.50× better than English" by token totals (`0.55×` by per-word ratio) simply because it shatters English into 3.99 tokens/word — Chart 1 normalizes every tokenizer's parallel Nepali token count against a **fixed English reference (`OpenAI o200k_base` = 2,788 tokens across 214 unique parallel pairs)**. Rankings stay strictly monotonic with actual Nepali token count.

- **Worst tier (`4.96×–5.34×` English ref):** `OpenAI cl100k_base` (GPT-4) burns **6.89 tokens per lexical word** (**3.4** normalized pages per 8k tokens), and `Qwen2.5-0.5B` / `Qwen3-1.7B` burn **6.44 t/lw** (**3.6** pages/8k).
- **Mid tier (`2.56×–3.41×`):** `DeepSeek-V3 / R1` (`4.16 t/lw`, `3.41×`, 5.6 pages/8k) and `Llama 3.2` (`3.70 t/lw`, `2.88×`, 6.3 pages/8k) improve moderately. `Qwen3.5-0.8B` (248k vocab) cuts Qwen3/2.5's cost nearly in half to **`3.30 t/lw`** (`2.56×`, 7.1 pages/8k) with zero embedding resize — even ahead of `sidskarki/qwen3-nepali-tokenizer` (`2.79×`) on these 214 parallel pairs because its added Nepali tokens lack `Ġ` leading-space prefixes.
- **Best drop-in open and frontier LLMs (`1.64×–1.97×`):**
  - **`Gemma 4 (262k)` and `Gemma 3 (262k)`** tie at **`2.13 t/lw`** (`1.64×`, **11.0** pages/8k, only **8.0%** matra splits, 100% exact round-trip, 15.3–16.9 MB/s). Gemma 4 keeps the exact same SentencePiece Nepali behavior as Gemma 3 (vocab 262,144 vs 262,145).
  - **`OpenAI o200k_base` (GPT-4o / o3)** cuts GPT-4's cost ~3× to **`2.28 t/lw`** (`1.81×`, 10.3 pages/8k) at **45.3 MB/s**.
  - **`Sarvam-1 (68k Indic)`** reaches **`2.43 t/lw`** (`1.97×`, 9.6 pages/8k, 9.4% splits) in less than a third of Gemma's vocabulary size.
- **Best overall compression (`1.06×–1.22×`):** `HimalayaAI BPE-128k / 100k / 64k` hit **`1.40–1.47 t/lw`** (`1.06×–1.15×` parity with English, **16.0–16.7** normalized pages/8k — 4.6× denser than Qwen3/2.5) at **23.6–25.2 MB/s**, alongside 512-token encoder `IndicBERTv2 (AI4Bharat)` (`1.47 t/lw`, `1.22×`).

## Up to 78% split tokens — and four real Devanagari bugs

![Devanagari pre-tokenization fragmentation and per-document CPU throughput](/assets/images/nepali-tokenizer/akshara_split_and_speed.svg)

Devanagari is an *abugida* where each syllable (*akshara*) combines a base consonant with combining vowel signs (*matras* like `ा`, `ि`, `े`, `ु`) and *halant* (`्`), and each codepoint takes **3 UTF-8 bytes**. Inspecting every emitted token across all 355 docs turned up four distinct failure modes:

1. **Mid-character & matra splitting (`cl100k_base` 78.0%, `Qwen3/2.5` 69.4%, `Llama 3.2` 54.2%):** On `cl100k_base` and `Qwen3/2.5`, 57%–66% of emitted Nepali tokens aren't valid standalone UTF-8 (decoding individually to `\uFFFD`). On `Llama 3.2`, 52.9% start with a stranded matra or halant because its `\p{L}+` pre-tokenizer excludes `\p{M}` combining marks — gluing each matra onto the next consonant (`नेपाल` → `'न'`, `'ेप'`, `'ाल'`).
2. **Missing codepoints in the #1 winner (`HimalayaAI BPE-128k/100k/64k`, 2.1–2.2% byte-fallback):** Six valid Devanagari/Nepali codepoints — **`ऐ` (`U+0910`), `ऊ` (`U+090A`), `ऋ` (`U+090B`), `ः` (`U+0903`), `॥` (`U+0965`), and `U+200D` (ZWJ)** — are missing from the SentencePiece vocab, likely from `character_coverage < 1.0`. Every legal **`ऐन`** (*Act/Statute*) splits into 5 tokens: `['▁', '<0xE0>', '<0xA4>', '<0x90>', 'न']`.
3. **`NepBERTa` strips Devanagari vowel matras (`41,628` edits, 83.47% Devanagari preservation):** Its `vocab.txt` actually holds 27k+ matra-intact tokens (including `नेपाल`), **but the Hugging Face repo omits `tokenizer_config.json`**, so default `AutoTokenizer.from_pretrained("NepBERTa/NepBERTa")` falls back to `BertTokenizer(do_lower_case=True, strip_accents=None)` (which follows `do_lower_case=True`) and strips combining marks:
   ```text
   IN : नेपाल सरकारको निर्णय अनुसार मिति २०८१/०४/१५ देखि यो नियमावली लागु हुनेछ ।
   OUT: नपाल सरकारको निरणय अनसार मिति २०८१ ०४ १५ दखि यो नियमावली लाग हनछ ।
   ```
   Passing `strip_accents=False` works around it.
4. **`XLM-RoBERTa-base` breaks Nepali eyelash-ra verbs (65 `whitespace_split` edits, 99.97% Dev+ZWJ preservation, 85% exact round-trip):** Its SentencePiece normalizer replaces `U+200D` (ZWJ in standard Nepali verbs like `पुर्‍याउने`) with an ASCII space (`पुर् याउने`).

*(For contrast, `IndicBERTv2` has `0.00% <unk>`, `100.0%` Devanagari preservation, and **0 Devanagari matra/halant edits** — `classify_akshara_errors` flags `26,560` `#` `latin_mistranscode` + `14,607` `whitespace_split` edits purely from raw WordPiece `##` prefixes and `/` spacing left on decoded subwords because its `tokenizer.json` has `"decoder": null`.)*

## Why legacy PDFs still need a pre-tokenizer first

![Legacy TTF Nepali token counts before and after akshar preprocessing](/assets/images/nepali-tokenizer/akshar_before_after.svg)

On the 18 multi-font legacy legal clauses (*Preeti*, *Fontasy Himali TT*, *PCS NEPALI*, and *PUA `U+F0xx`*), tested against independent `expected_unicode` ground truth:

- **`akshar v0.82.0`** auto-detected **18/18 (100.0%)** fonts and eliminated **`1,027` raw akshara edits (dominant: `latin_mistranscode`, 770) → `0` edits** (`0.57 ms` across all 18 clauses, `~0.031 ms`/clause, `2.18 MB/s`; Romanized IME `57.89 MB/s`; Unicode confidence lint across all 779 KB in `1.90 ms` / `411.0 MB/s`; `varnavinyas` grammar check on the 16 literal clauses in `0.05 ms` / `68.4 MB/s`).
- One audit catch worth calling out: running the independent ground-truth check on `akshar v0.81.0` caught two clauses where standalone Preeti `5` (which is `छ`, the common sentence ending `छ ।`) stayed ASCII `5` in `transcode_mixed`. Fixing that in `akshar` PR #85 / `v0.82.0` dropped post-`akshar` edits from `2 → 0`.
- For **HimalayaAI BPE-128k**, running `akshar` first cuts **5.09 garbage ASCII tokens/word → 1.35 canonical Nepali tokens/word (−73.4%)**.
- Note the right side of the chart: on `Qwen3`, `Qwen2.5`, and `cl100k_base`, the "after `akshar`" bar is *taller* (`4.74 → 6.57`) because 1-byte ASCII gibberish looks artificially cheaper than 3-byte UTF-8 Devanagari to a byte-splitting BPE.

## Reproduce it locally (zero Rust)

Needs only [`uv`](https://docs.astral.sh/uv/) and Python 3.11+ (Linux `x86_64`/`aarch64` or macOS `arm64`):

```bash
git clone https://github.com/prasincs/nepali-tokenizer-bench.git
cd nepali-tokenizer-bench
curl -fsSL https://github.com/prasincs/akshar/releases/download/v0.82.0/pip-links.html -o /tmp/akshar-links.html
uv run --find-links /tmp/akshar-links.html --with "akshar-native==0.82.0" --with "akshar-sdk==0.82.0" bench.py
```

Building a Nepali, Devanagari, or Indic tokenizer? Add one entry to `tokenizers.json` and open a PR — full leaderboard, JSON output, and Colab notebook are in [`nepali-tokenizer-bench`](https://github.com/prasincs/nepali-tokenizer-bench), powered by [`akshar`](https://github.com/prasincs/akshar).
