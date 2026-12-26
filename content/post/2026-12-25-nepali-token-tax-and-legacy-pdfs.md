---
title: "Why official Nepali PDFs cost 5× more to run through an LLM"
date: 2026-12-25T11:45:00-08:00
draft: false
TocOpen: true
categories:
- ai
- nlp
tags:
- nepali
- tokenizers
- akshar
- rust
- python
---

*How an independent, pure-Rust Nepali PDF converter turned into a 17-tokenizer benchmark — and the four Devanagari bugs it caught along the way.*

> **Disclaimer:** An early draft of this post was generated with AI assistance from my benchmark results and records. I edited it from there.

If you open a Nepali government PDF — a law, a Supreme Court ruling, a Nepal Gazette (*Rajpatra*) notice — and copy a sentence out of it, you don't get Nepali. You get this:

```text
g]kfn ;/sf/sf] lg0f{o cg';f/ ldlt @)*!÷)$÷!% b]lv of] lgodfjnL nfu' x'g]5 .
```

Decades of official Nepali documents use legacy ASCII-mapped TrueType fonts (*Preeti*, *Kantipur*, *Fontasy Himali TT*, *PCS NEPALI*) or [Unicode Private Use Area (PUA)](https://www.unicode.org/versions/Unicode16.0.0/core-spec/chapter-23/#G19498) codepoints (`U+F0xx`) instead of standard [Unicode Devanagari](https://www.unicode.org/versions/Unicode16.0.0/core-spec/chapter-12/#G12302). Those font files draw Devanagari shapes inside ordinary ASCII slots: a human with the font installed reads *नेपाल*, while copy-paste and every LLM tokenizer see the meaningless ASCII string `g]kfn`.

I call those **garbage tokens** — tokens that carry none of the actual Nepali letters or meaning because they were encoded from font-hacked ASCII noise (for example, `g]kfn` splits into meaningless Latin/punctuation tokens like `g`, `]`, `k`, `f`, `n`). Every tokenizer in this benchmark burns **4.4–5.4 garbage tokens per word** on that line.

And even after you recover clean Unicode (*"नेपाल सरकारको निर्णय अनुसार..."*), tokenizers still disagree by **5.03×** from best to worst (**5.34×** vs. an English reference) — while several widely used models silently corrupt Devanagari characters when encoding and decoding back.

## Terms used in this post (quick CS primer)

If you have a CS degree, you already know UTF-8, ASCII, and Python wheels. These are the few domain-specific terms used below:

| Term | Plain-English meaning |
| :--- | :--- |
| **`t/lw`** | *Tokens per lexical word* — average subword pieces per real word (ignoring standalone punctuation like the Nepali period `।`). Lower is denser. |
| **Garbage token** | A token emitted from legacy font-hacked ASCII text (`g]kfn` instead of `नेपाल`) that only looks like Nepali with that font installed. |
| **Pages / 8k** | Estimated Nepali pages fitting inside an 8,192-token context window (assuming 350 lexical words per page). Higher is better. |
| **Matra & halant (`\p{M}`)** | Unicode *combining marks* that attach to Devanagari consonants — vowel signs (`ा`, `ि`, `े`, `ु`) and the joiner/virama (`्`) that forms half-consonants and conjuncts. |
| **ZWJ (`U+200D`)** | Invisible [*Zero Width Joiner*](https://www.unicode.org/faq/indic.html). In Nepali, it tells the renderer to draw the curved *eyelash-ra* form (as in `पुर्‍याउने`) instead of placing `र` above the next letter. |
| **Byte-fallback & `\uFFFD`** | When a character isn't in a tokenizer's vocabulary, [SentencePiece](https://github.com/google/sentencepiece)/BPE falls back to raw UTF-8 byte tokens like `<0xE0>`. Decoding one byte token alone yields the Unicode [replacement character](https://www.unicode.org/glossary/#replacement_character) (`\uFFFD`). |
| **Round-trip edits** | Differences between the original text and `decode(encode(text))`. Clean tokenizers score `0`. |
| **PyO3 & `abi3-py311`** | [PyO3](https://pyo3.rs/) lets Python call compiled Rust functions directly in-process. `abi3-py311` means a single prebuilt wheel runs on Python 3.11, 3.12, 3.13+ without recompiling. |

## Short version: what should you pick?

If you just want the takeaway from benchmarking **17 tokenizers** on the same Nepali legal corpus (or want to submit yours — just add one entry to [`tokenizers.json`](https://github.com/prasincs/nepali-tokenizer-bench/blob/main/tokenizers.json) and open a PR):

| Goal | Best pick | Nepali cost (`÷o200k EN`) | Pages / 8k | Notes |
| :--- | :--- | ---: | ---: | :--- |
| **Best overall compression** | [`HimalayaAI BPE-128k`](https://huggingface.co/himalaya-ai/nepali-tokenizer-bpe-128k-5b) | **1.06×** (`1.40 t/lw`) | **16.7** | Missing 6 rare chars (`ऐ`, `ऊ`, `ऋ`, `ः`, `॥`, ZWJ) |
| **Best drop-in open LLM** | [`Gemma 4 (262k)`](https://huggingface.co/unsloth/gemma-4-E2B-it) / [`Gemma 3 (262k)`](https://huggingface.co/unsloth/gemma-3-1b-it) | **1.64×** (`2.13 t/lw`) | **11.0** | Identical Nepali tokenization, 0 round-trip edits |
| **Best API / fastest CPU** | `OpenAI o200k_base` (GPT-4o / o3) | **1.81×** (`2.28 t/lw`) | **10.3** | ~3× cheaper than GPT-4's `cl100k_base`, 45.3 MB/s |
| **Smallest Indic vocab** | [`Sarvam-1 (68k Indic)`](https://huggingface.co/sarvamai/sarvam-1) | **1.97×** (`2.43 t/lw`) | **9.6** | Under a third the vocab size of Gemma |
| **Best Qwen without resizing** | [`Qwen3.5-0.8B (248k)`](https://huggingface.co/Qwen/Qwen3.5-0.8B) | **2.56×** (`3.30 t/lw`) | **7.1** | Cuts Qwen3 / Qwen2.5's cost nearly in half |
| **Avoid for long Nepali text** | [`Qwen3`](https://huggingface.co/Qwen/Qwen3-1.7B), [`Qwen2.5`](https://huggingface.co/Qwen/Qwen2.5-0.5B), `cl100k_base` | **4.96×–5.34×** | **3.4–3.6** | 69%–78% of tokens split mid-character or mid-syllable |

## Where `akshar` came from

This benchmark grew out of [**akshar**](https://github.com/prasincs/akshar), an independent open-source project I built (`MIT OR Apache-2.0`, zero cloud calls, no vendor backing) to convert legacy Nepali PDFs and archival images into clean Unicode Devanagari locally.

The core engine is **100% pure Rust**: PDF extraction, legacy TTF font auto-detection and transcoding, a Devanagari error taxonomy (`classify_akshara_errors`), and a `varnavinyas`-powered Nepali grammar check. Because it compiles to both native code and WebAssembly, the same library runs as a standalone desktop/CLI binary and as a zero-backend app in the browser at [nextdoorhacker.com/akshar/](https://nextdoorhacker.com/akshar/).

You don't need to write Rust — or even install a Rust compiler — to use it. I publish prebuilt **`abi3-py311` Python wheels** (Linux `x86_64`/`aarch64` and macOS `arm64`, with PDF support included) on every GitHub Release. Python calls the Rust library **directly in-process via PyO3** — no HTTP server, no subprocess overhead, and works straight inside Google Colab:

```bash
curl -fsSL https://github.com/prasincs/akshar/releases/download/v0.82.0/pip-links.html -o /tmp/akshar-links.html
pip install --only-binary=:all: --find-links /tmp/akshar-links.html "akshar-native==0.82.0" "akshar-sdk==0.82.0"
```

```python
from akshar_sdk import direct

raw = "g]kfn ;/sf/sf] lg0f{o cg';f/ ldlt @)*!÷)$÷!% b]lv of] lgodfjnL nfu' x'g]5 ."
print(direct.detect_font(raw))          # {'font': 'preeti', 'tier': ...}
print(direct.transcode_mixed(raw))      # नेपाल सरकारको निर्णय अनुसार मिति २०८१/०४/१५ देखि यो नियमावली लागु हुनेछ ।
print(direct.classify_akshara_errors("नेपाल सरकार", "नपाल सरकार"))
```

That gives Python users Rust-level speed in a few lines: in this benchmark (`akshar v0.82.0`), auto-detecting and transcoding all 18 legacy clauses takes **`0.57 ms` total** (`~0.031 ms` per clause), Romanized Nepali IME runs at **`57.9 MB/s`**, Unicode confidence linting scans the entire 779 KB corpus in **`1.90 ms` (`411 MB/s`)**, and `varnavinyas` grammar checking runs at **`68.4 MB/s`**.

## How the benchmark works

To keep the comparison reproducible and open to other Nepali or Indic NLP labs, I extracted it into [`nepali-tokenizer-bench`](https://github.com/prasincs/nepali-tokenizer-bench). I didn't run inference on any LLM or call hosted APIs like OpenAI or TogetherAI — I only downloaded each model's tokenizer files (`tokenizer.json`, `tokenizer_config.json`, or SentencePiece `.model`, a few MB each, pinned by 40-char commit SHA) and ran them **locally on CPU** across:

- **355 grounded synthetic Nepali legal QA docs** from [`chhatramani/nepal-legal-qa-benchmark_v1`](https://huggingface.co/datasets/chhatramani/nepal-legal-qa-benchmark_v1) (CC-BY-4.0, generated from 9 Nepali statutes, Markdown-stripped, 43,739 lexical words / 779 KB),
- **214 unique parallel Nepali↔English pairs** (16 literal legal clauses + 198 deduplicated [`Helsinki-NLP/opus-100`](https://huggingface.co/datasets/Helsinki-NLP/opus-100) `en-ne` test pairs, 2,788 English reference tokens),
- **18 multi-font legacy TTF legal clauses** (*Preeti*, *Fontasy Himali TT*, *PCS NEPALI*, and *PUA `U+F0xx`*) with independent `expected_unicode` ground truth,
- code-mixed Nepali + English legal citations (`Writ No. 079-WO-1024`, `CAR >= 8.50%`, BS dates), and Romanized Nepali.

## A 5× cost spread — measured fairly

[![Nepali token cost and normalized context density across 17 tokenizers](/assets/images/nepali-tokenizer/nepali_token_tax.svg)](/assets/images/nepali-tokenizer/nepali_token_tax.svg)

Comparing a tokenizer's Nepali count against *its own* English count can be misleading: a Nepali-only tokenizer like `NepBERTa` looks "~0.50× better than English" by token totals (`0.55×` by per-word ratio) only because it shreds English into 3.99 tokens per word.

Chart 1 fixes that by dividing every tokenizer's parallel Nepali token count by a **single fixed English reference** (`OpenAI o200k_base` = 2,788 tokens across the 214 parallel pairs). Lower is strictly fewer Nepali tokens.

A few surprises stood out:

- **`Gemma 4 (262k)` and `Gemma 3 (262k)` are identical for Nepali** — both score **`2.13 t/lw`** (`1.64×`, 11.0 pages/8k, 8.0% matra splits, 100% exact round-trip). Vocab size shifted by one token (`262,144` vs `262,145`).
- **`Qwen3.5-0.8B` (248k)** cuts `Qwen3` and `Qwen2.5`'s Nepali cost nearly in half (`6.44 → 3.30 t/lw`) with no embedding resize. (I also spot-checked [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B)'s `tokenizer-compat/tokenizer.json` — it keeps the exact same `248,077`-token vocabulary and Nepali splits as `Qwen3.5`.) On the 214 parallel pairs, it even beats [`sidskarki/qwen3-nepali-tokenizer`](https://huggingface.co/sidskarki/qwen3-nepali-tokenizer) (`2.79×`) because `sidskarki`'s added Nepali tokens lack `Ġ` leading-space prefixes.
- **`HimalayaAI` [`BPE-128k`](https://huggingface.co/himalaya-ai/nepali-tokenizer-bpe-128k-5b) / [`100k`](https://huggingface.co/himalaya-ai/nepali-tokenizer-bpe-100k-5b) / [`64k`](https://huggingface.co/himalaya-ai/nepali-tokenizer-bpe-64k-5b)** reach **`1.40–1.47 t/lw`** (`1.06×–1.15×` parity with English, **16.0–16.7 pages/8k**) at **23.6–25.2 MB/s** — 4.6× denser than Qwen3/2.5.

## What a Nepali word actually looks like split into tokens

Before the full chart, here are the **exact emitted tokens** for three real Nepali words — *नेपाल* (Nepal), *ऐन* (Act/Statute), and *पुर्‍याउने* (delivering, with mandatory `U+200D` ZWJ):

[![Exact token splits for नेपाल, ऐन, and पुर्‍याउने across tokenizers](/assets/images/nepali-tokenizer/token_split_example.svg)](/assets/images/nepali-tokenizer/token_split_example.svg)

## Up to 78% split tokens — and four real bugs

[![Devanagari pre-tokenization fragmentation and per-document CPU throughput](/assets/images/nepali-tokenizer/akshara_split_and_speed.svg)](/assets/images/nepali-tokenizer/akshara_split_and_speed.svg)

Devanagari builds each syllable (*akshara*) from a base consonant plus combining vowel marks (*matras* like `ा`, `ि`, `े`, `ु`) and *halant* (`्`), with each codepoint taking **3 UTF-8 bytes**. Checking every emitted token across all 355 docs uncovered four real issues:

1. **Mid-character and matra splitting (`cl100k_base` 78.0%, `Qwen3/2.5` 69.4%, [`Llama 3.2`](https://huggingface.co/unsloth/Llama-3.2-1B-Instruct) 54.2%).** On `cl100k_base` and `Qwen3/2.5`, 57%–66% of emitted Nepali tokens aren't valid standalone UTF-8 characters (decoding individually to `\uFFFD`). On `Llama 3.2`, 52.9% start with a stranded matra or halant because its `\p{L}+` pre-tokenizer excludes `\p{M}` combining marks — gluing each matra onto the *next* consonant (`नेपाल` → `'न'`, `'ेप'`, `'ाल'`).
2. **Missing codepoints in the #1 winner (`HimalayaAI BPE-128k/100k/64k`, 2.1–2.2% byte-fallback).** Six valid Devanagari/Nepali characters — **`ऐ` (`U+0910`), `ऊ` (`U+090A`), `ऋ` (`U+090B`), `ः` (`U+0903`), `॥` (`U+0965`), and `U+200D` (ZWJ)** — are missing from the SentencePiece vocab, likely from `character_coverage < 1.0`. Every legal **`ऐन`** (*Act/Statute*) explodes into 5 tokens: `['▁', '<0xE0>', '<0xA4>', '<0x90>', 'न']`.
3. **[`NepBERTa`](https://huggingface.co/NepBERTa/NepBERTa) strips Devanagari vowel matras (`41,628` edits, 83.47% Devanagari preservation).** Its `vocab.txt` actually contains 27k+ matra-intact tokens (including `नेपाल`), **but the Hugging Face repo omits `tokenizer_config.json`**. Default `AutoTokenizer.from_pretrained("NepBERTa/NepBERTa")` falls back to `BertTokenizer(do_lower_case=True, strip_accents=None)` (which follows `do_lower_case=True`) and strips combining marks:
   ```text
   IN : नेपाल सरकारको निर्णय अनुसार मिति २०८१/०४/१५ देखि यो नियमावली लागु हुनेछ ।
   OUT: नपाल सरकारको निरणय अनसार मिति २०८१ ०४ १५ दखि यो नियमावली लाग हनछ ।
   ```
   Passing `strip_accents=False` avoids it.
4. **[`XLM-RoBERTa-base`](https://huggingface.co/xlm-roberta-base) breaks Nepali eyelash-ra verbs (65 `whitespace_split` edits, 99.97% Dev+ZWJ preservation, 85% exact round-trip).** Its SentencePiece normalizer turns `U+200D` (ZWJ in standard Nepali verbs like `पुर्‍याउने`) into an ASCII space (`पुर् याउने`).

*(By contrast, [`IndicBERTv2`](https://huggingface.co/ai4bharat/IndicBERTv2-MLM-only) preserves 100.0% of Devanagari characters with **0 matra/halant edits** — its `41,307` flagged edits come from raw WordPiece `##` prefixes and `/` spacing left on decoded subwords because its `tokenizer.json` has `"decoder": null`.)*

### Round-trip error breakdown (`classify_akshara_errors`, 355 docs)

14 of the 17 tokenizers score **`0` round-trip edits** (including `Llama 3.2`, `Qwen3`, and `cl100k_base` — their fragmentation happens *inside* the token sequence, not on `decode(encode(x))`). The taxonomy separates real data loss from cosmetic decoder quirks on the 3 that don't:

| Tokenizer | Total edits | Dev+ZWJ pres. | Main categories | What it means |
| :--- | ---: | ---: | :--- | :--- |
| **[`NepBERTa`](https://huggingface.co/NepBERTa/NepBERTa)** | **41,628** | **83.47%** | `matra_order`: 17,155 · `conjunct_halant`: 13,337 · `reph_r`: 7,474 · `nukta_bindu`: 2,043 | **Real data loss** (96.1% combining-mark deletions from omitted `tokenizer_config.json`; pass `strip_accents=False`). |
| **[`IndicBERTv2`](https://huggingface.co/ai4bharat/IndicBERTv2-MLM-only)** | **41,307** | **100.0%** | `latin_mistranscode`: 26,560 · `whitespace_split`: 14,607 · `punctuation_other`: 140 | **Cosmetic decoder quirk** (`"decoder": null` leaves raw `##` prefixes; 0 Devanagari edits). |
| **[`XLM-RoBERTa-base`](https://huggingface.co/xlm-roberta-base)** | **65** | **99.97%** | `whitespace_split`: 65 | **ZWJ → space** (splits Nepali eyelash-ra verbs like `पुर्‍याउने` into `पुर् याउने`). |

## Why legacy PDFs need a pre-tokenizer first

[![Legacy TTF Nepali token counts before and after akshar preprocessing](/assets/images/nepali-tokenizer/akshar_before_after.svg)](/assets/images/nepali-tokenizer/akshar_before_after.svg)

Across the 18 multi-font legacy legal clauses scored against independent `expected_unicode` ground truth:

- **`akshar v0.82.0`** auto-detected **18/18 (100.0%)** fonts correctly and cut **`1,027` raw akshara edits (dominant: `latin_mistranscode`, 770) → `0` edits**.
- Adding independent ground truth paid off immediately: on `v0.81.0`, it caught two clauses where standalone Preeti `5` (the letter `छ`, as in the common ending `छ ।`) stayed ASCII `5` in `transcode_mixed`. Fixing that in [`akshar` PR #85](https://github.com/prasincs/akshar/pull/85) (`v0.82.0`) dropped post-`akshar` edits from `2 → 0`.
- Why does `5` mean `छ` instead of *five* (`५`)? In the Preeti keyboard layout (see `akshar`'s [mapping table](https://github.com/prasincs/akshar/blob/main/crates/akshar-transcode/src/map.json)), **Nepali digits live on the Shift row** (`! @ # $ % ...` → `१ २ ३ ४ ५ ...`), while unshifted number keys encode Nepali consonants and conjuncts:

[![Preeti number-row keyboard mapping showing why unshifted 5 renders as छ and Shift+5 (%) renders as ५](/assets/images/nepali-tokenizer/preeti_number_row.svg)](/assets/images/nepali-tokenizer/preeti_number_row.svg)

Other legacy Nepali fonts have conflicting layouts too, which is why font auto-detection matters (and why `akshar`'s `5 → छ` rule explicitly skips digit-as-digit fonts):

| Font family | Number-row quirk | Other notable quirks |
| :--- | :--- | :--- |
| **Preeti / Kantipur / Sagarmatha / Kanchan** | Unshifted `1–0` are letters (`5` = `छ`, `0` = `ण`, `8` = `ड`); digits `१–०` live on `Shift` (`!–)`). | Uses extended Latin-1 slots (`´`, `«`, `å`, `¿`, `÷`) for conjuncts and date slashes (`@)*!÷)$÷!%` → `२०८१/०४/१५`). |
| **Fontasy Himali TT** *(incl. ARAP 11)* | **Digits-as-digits:** `(1)` → `(१)`, `(2)` → `(२)`. | Uses `*` for `ड`, `=` for `.`, and `^` for `ट` (`*f= /fd` → `डा. राम`, `/fi^«` → `राष्ट्र`). |
| **PCS NEPALI** | **Digits-as-digits:** `(1)` → `(१)`. | Maps `्र`/`ण` onto punctuation slots (`k<df)f lg)f{o` → `प्रमाण निर्णय`). |
| **PUA-shifted PDFs (`U+F0xx`)** | Underlying font layout shifted by **`+0xF000`**. | Copy-pasting produces invisible Private Use Area codepoints (`\uf067\uf05d\uf06b\uf066\uf06e` → `g]kfn` → `नेपाल`). |
- For **HimalayaAI BPE-128k**, running `akshar` first cuts **5.09 garbage ASCII tokens/word → 1.35 canonical Nepali tokens/word (−73.4%)**.
- Look at the right side of the chart too: on `Qwen3`, `Qwen2.5`, and `cl100k_base`, the "after `akshar`" bar is actually *taller* (`4.74 → 6.57`) — because 1-byte ASCII gibberish looks artificially cheaper than 3-byte UTF-8 Devanagari to a byte-level BPE (Byte-Pair Encoding) tokenizer that splits unfamiliar UTF-8 sequences into individual bytes.

## Run it yourself (zero Rust)

All you need is [`uv`](https://docs.astral.sh/uv/) and Python 3.11+ (Linux `x86_64`/`aarch64` or macOS `arm64`):

```bash
git clone https://github.com/prasincs/nepali-tokenizer-bench.git
cd nepali-tokenizer-bench
curl -fsSL https://github.com/prasincs/akshar/releases/download/v0.82.0/pip-links.html -o /tmp/akshar-links.html
uv run --find-links /tmp/akshar-links.html --with "akshar-native==0.82.0" --with "akshar-sdk==0.82.0" bench.py
```

Building a Nepali, Devanagari, or Indic tokenizer? Add one entry to `tokenizers.json` and open a PR — full leaderboard, machine-readable JSON, and Colab notebook are in [`nepali-tokenizer-bench`](https://github.com/prasincs/nepali-tokenizer-bench), powered by [`akshar`](https://github.com/prasincs/akshar).
