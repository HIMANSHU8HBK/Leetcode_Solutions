# AI Engineer Coding Challenges

Merged from [ombharatiya/AI-Engineer-Interview-Questions/12-coding-challenges](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/tree/main/12-coding-challenges).

## Source README

# 🧑‍💻 Coding Challenges

Almost every AI engineer loop now includes an "implement it from scratch" round. Interviewers use these to separate people who have *used* transformers, RAG, and agents from people who *understand* them - you can't fake your way through a causal mask or a numerically stable softmax with API knowledge. Frontier labs and serious AI startups routinely ask for attention, tokenizers, sampling, and KV caches in plain numpy; product-focused teams lean on the RAG, agent-loop, and streaming-parser variants.

## Rules of the game

- **Dependencies:** `numpy` + Python stdlib only. No PyTorch, no transformers, no framework crutches. That's the point.
- **Self-contained:** every file runs standalone with `python3 <file>.py` and finishes with `All tests passed.`
- **Structure:** each file has a `PROBLEM` statement (what you'd be asked, with exact signatures), `INTERVIEW NOTES` (what strong solutions demonstrate, common mistakes, follow-up variations), a clean reference solution, and assert-based tests.

**How to practise:** read only the docstring, close the file, implement it yourself under time pressure (30-45 min is typical), then run the tests and diff against the reference. Being able to *talk while coding* - naming the stability trick, the complexity, the failure mode - is what actually gets scored.

## The challenges

| # | File | Difficulty | Concepts tested | What interviewers look for |
|---|------|------------|-----------------|----------------------------|
| 01 | [01_attention.py](01_attention.py) | Medium | Scaled dot-product attention, multi-head, causal masking | Stable softmax, mask as −inf *before* softmax, √d_k scaling, head split via reshape/transpose not loops |
| 02 | [02_bpe_tokenizer.py](02_bpe_tokenizer.py) | Medium | Byte-level BPE: train, encode, decode | Merge-rank order at encode time, byte-level round-trip on any unicode, deterministic tie-breaking |
| 03 | [03_sampling.py](03_sampling.py) | Easy | Temperature, top-k, top-p, min-p, repetition penalty | Correct order of operations, filtering with −inf then renormalizing, edge cases (T→0, p=1, k=1) |
| 04 | [04_positional_encodings.py](04_positional_encodings.py) | Medium | Sinusoidal PE, RoPE | Why RoPE encodes *relative* position, rotation preserving norms, frequency spectrum intuition |
| 05 | [05_layernorm_and_softmax.py](05_layernorm_and_softmax.py) | Easy | Stable softmax/log-softmax, LayerNorm, RMSNorm | Max-subtraction trick, eps placement, what RMSNorm drops and why it's cheaper |
| 06 | [06_kv_cache.py](06_kv_cache.py) | Medium | Autoregressive decode loop with vs. without KV cache | O(T²)→O(T) per-step attention cost, exact output equivalence, cache memory accounting |
| 07 | [07_mini_gpt_forward.py](07_mini_gpt_forward.py) | Hard | Full GPT block forward pass: embeddings → attention → MLP → logits | Pre-norm residual wiring, correct shapes end-to-end, weight tying, where the FLOPs live |
| 08 | [08_semantic_search_rag.py](08_semantic_search_rag.py) | Medium | Embed, index, cosine retrieval, context assembly (mini-RAG) | Vector normalization, top-k retrieval correctness, token-budgeted context packing |
| 09 | [09_text_chunking.py](09_text_chunking.py) | Easy | Fixed, sliding-window, recursive, sentence chunkers | Overlap handling, boundary preservation, no dropped/duplicated text at edges |
| 10 | [10_agent_loop.py](10_agent_loop.py) | Medium | Tool-calling agent loop with a mock LLM | Clean state machine, tool-result feedback into context, max-iteration and error handling |
| 11 | [11_rate_limiter_and_retry.py](11_rate_limiter_and_retry.py) | Medium | Token bucket, exponential backoff with jitter | Burst vs. sustained rate reasoning, why jitter prevents thundering herd, retry budget caps |
| 12 | [12_eval_metrics.py](12_eval_metrics.py) | Medium | pass@k unbiased estimator, QA F1/EM, judge harness skeleton | Why the naive pass@k estimator is biased, token-level F1 details, judge calibration hooks |
| 13 | [13_streaming_parser.py](13_streaming_parser.py) | Hard | SSE parser, incremental tool-call argument assembly | Handling chunks split mid-event/mid-JSON, buffering discipline, partial-parse recovery |
| 14 | [14_lora_adapter.py](14_lora_adapter.py) | Medium | LoRA forward, merge, and batched multi-adapter serving | Why B is zero-initialised, what alpha/r decouples, why merging costs you hot-swapping |
| 15 | [15_beam_search.py](15_beam_search.py) | Medium | Beam search with length normalisation | Accumulating log-probs instead of multiplying, parking finished beams, what the length penalty buys |
| 16 | [16_semantic_cache.py](16_semantic_cache.py) | Medium | Exact and semantic cache tiers, TTL, LRU, tag invalidation | Threshold as a precision/recall business decision, why cache keys must include prompt and model version |
| 17 | [17_hybrid_search_and_rerank.py](17_hybrid_search_and_rerank.py) | Medium | BM25, reciprocal rank fusion, MMR diversity re-ranking | Where lexical beats dense and vice versa, why RRF fuses ranks rather than scores |
| 18 | [18_constrained_json_decoding.py](18_constrained_json_decoding.py) | Hard | Masking invalid tokens against a schema during decode | Masking before softmax, why constrained decoding shifts the distribution, DFA vs pushdown for nested JSON |
| 19 | [19_speculative_decoding.py](19_speculative_decoding.py) | Hard | Draft-and-verify with the exact rejection-sampling rule | Why it is lossless, why accept-if-argmax-matches is not, why it is a bandwidth win not a FLOPs win |

## Formats these files don't cover yet

Two formats show up in 2025-2026 loops that a build-from-scratch file can't fully rehearse. Practise them on top of the files above.

- **Async fan-out with safe retries.** Reported online assessments ask you to write an async function that calls several APIs at once and to explain how retries avoid repeating an operation. The full version: fan out N LLM calls under a concurrency cap (`asyncio.Semaphore`), a per-call timeout, exponential backoff with jitter on 429s and 5xx only, an idempotency key per logical operation so a retry never repeats a side effect, and cancellation of the remaining calls when a time or token budget runs out. To practise, port [11_rate_limiter_and_retry.py](11_rate_limiter_and_retry.py) to `asyncio` and add those four pieces, with a test that a cancelled batch leaves no orphaned tasks.
- **Find the planted bugs.** Some onsites hand you a working-looking implementation with several bugs and ask you to find and fix each one and write the test that would have caught it. One reported research-engineer round used a transformer with four marked regions, and some AI-enabled rounds use a small multi-file repo with 4-5 sub-questions. To practise, have someone plant bugs in [01_attention.py](01_attention.py) or [07_mini_gpt_forward.py](07_mini_gpt_forward.py) (mask applied after softmax, missing √d_k, wrong transpose axis, residual connection dropped) and remove the tests first: the skill on display is writing the test that catches each one.

## Running

```bash
python3 12-coding-challenges/01_attention.py
# ...
# All tests passed.
```

The only dependency is numpy (`pip install numpy`).

## Challenge 1 - 01_attention.py

Source: [01_attention.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/01_attention.py)

```python
"""Challenge 01 - Attention from scratch (Medium).

PROBLEM
-------
Using only numpy, implement:

1. softmax(x: np.ndarray, axis: int = -1) -> np.ndarray
   Numerically stable softmax along `axis`.

2. causal_mask(t: int) -> np.ndarray
   Boolean (t, t) mask where entry [i, j] is True iff position i may attend
   to position j (i.e. j <= i).

3. scaled_dot_product_attention(q, k, v, mask=None) -> (output, weights)
   q: (..., T_q, d_k), k: (..., T_k, d_k), v: (..., T_k, d_v).
   mask: optional bool array broadcastable to (..., T_q, T_k); True = keep,
   False = block. Returns output (..., T_q, d_v) and weights (..., T_q, T_k)
   whose rows sum to 1.

4. multi_head_attention(x, w_q, w_k, w_v, w_o, n_heads, causal=True) -> np.ndarray
   x: (T, d_model); each weight: (d_model, d_model); d_model % n_heads == 0.
   Split heads, attend per head, concatenate, project. Returns (T, d_model).

Constraint: no Python loops over sequence positions or heads - use
reshape/transpose/broadcasting.

INTERVIEW NOTES
---------------
A strong solution: subtracts the row max before exp; scales scores by
1/sqrt(d_k) BEFORE softmax; applies the mask as -inf on the scores (masking
weights after softmax leaves rows that don't sum to 1); splits heads with a
(T, H, d_h) -> (H, T, d_h) transpose.

Common mistakes: scaling by d_k instead of sqrt(d_k); using np.triu when you
mean np.tril; a wrong transpose when splitting heads (shapes check out,
values are silently wrong); forgetting the output projection w_o.

Follow-up variations: why sqrt(d_k)? (dot-product variance grows with d_k,
saturating softmax and killing gradients); grouped-query / multi-query
attention (each group of query heads shares one K/V head, shrinking the KV
cache by n_heads / n_kv_heads); multi-head latent attention (DeepSeek-V2/V3
caches a low-rank latent instead of full K/V); FlashAttention (tiling +
online softmax so the (T, T) matrix never materialises in HBM);
cross-attention (K/V come from a different sequence than Q).
"""
from __future__ import annotations

import numpy as np


def softmax(x: np.ndarray, axis: int = -1) -> np.ndarray:
    x_max = np.max(x, axis=axis, keepdims=True)
    e = np.exp(x - x_max)
    return e / np.sum(e, axis=axis, keepdims=True)


def causal_mask(t: int) -> np.ndarray:
    return np.tril(np.ones((t, t), dtype=bool))


def scaled_dot_product_attention(
    q: np.ndarray,
    k: np.ndarray,
    v: np.ndarray,
    mask: np.ndarray | None = None,
) -> tuple[np.ndarray, np.ndarray]:
    d_k = q.shape[-1]
    scores = q @ np.swapaxes(k, -1, -2) / np.sqrt(d_k)  # (..., T_q, T_k)
    if mask is not None:
        # -inf, not 0: after softmax the blocked positions get exactly 0 weight
        # and each row still sums to 1.
        scores = np.where(mask, scores, -np.inf)
    weights = softmax(scores, axis=-1)
    return weights @ v, weights


def multi_head_attention(
    x: np.ndarray,
    w_q: np.ndarray,
    w_k: np.ndarray,
    w_v: np.ndarray,
    w_o: np.ndarray,
    n_heads: int,
    causal: bool = True,
) -> np.ndarray:
    t, d_model = x.shape
    assert d_model % n_heads == 0, "d_model must be divisible by n_heads"
    d_head = d_model // n_heads

    def split(m: np.ndarray) -> np.ndarray:
        # (T, d_model) -> (H, T, d_head); transpose, don't reshape directly to
        # (H, T, d_head) - that would interleave positions across heads.
        return m.reshape(t, n_heads, d_head).transpose(1, 0, 2)

    q, k, v = split(x @ w_q), split(x @ w_k), split(x @ w_v)
    mask = causal_mask(t) if causal else None  # broadcasts over the head axis
    out, _ = scaled_dot_product_attention(q, k, v, mask)  # (H, T, d_head)
    out = out.transpose(1, 0, 2).reshape(t, d_model)  # concat heads
    return out @ w_o


if __name__ == "__main__":
    rng = np.random.default_rng(0)

    # --- softmax: stability and correctness ---
    s = softmax(np.array([1e4, 1e4 + 1.0, 1e4 + 2.0]))
    assert np.all(np.isfinite(s)) and np.isclose(s.sum(), 1.0)
    assert np.allclose(s, softmax(np.array([0.0, 1.0, 2.0])))  # shift invariant

    # --- scaled dot-product attention vs hand-computed values ---
    # d_k = 1 so the scale is 1. scores = [[1, 0], [0, 0]].
    q = k = np.array([[1.0], [0.0]])
    v = np.array([[1.0], [2.0]])
    out, w = scaled_dot_product_attention(q, k, v)
    e = np.e
    assert np.allclose(w[0], [e / (e + 1), 1 / (e + 1)])
    assert np.allclose(w[1], [0.5, 0.5])
    assert np.allclose(out, [[(e + 2) / (e + 1)], [1.5]])

    # --- causal masking: zero weight on the future, rows still sum to 1 ---
    t, d = 5, 8
    x = rng.normal(size=(t, d))
    _, w = scaled_dot_product_attention(x, x, x, mask=causal_mask(t))
    assert np.allclose(w.sum(axis=-1), 1.0)
    assert np.all(w[np.triu_indices(t, k=1)] == 0.0)

    # --- batched shapes broadcast correctly ---
    qb = rng.normal(size=(2, 4, 7, 8))  # (batch, heads, T, d_k)
    kb = rng.normal(size=(2, 4, 7, 8))
    vb = rng.normal(size=(2, 4, 7, 16))
    ob, wb = scaled_dot_product_attention(qb, kb, vb, mask=causal_mask(7))
    assert ob.shape == (2, 4, 7, 16) and wb.shape == (2, 4, 7, 7)
    # each (batch, head) slice must equal the unbatched computation
    o12, w12 = scaled_dot_product_attention(qb[1, 2], kb[1, 2], vb[1, 2], causal_mask(7))
    assert np.allclose(ob[1, 2], o12) and np.allclose(wb[1, 2], w12)

    # --- multi-head with 1 head and identity w_o == single-head attention ---
    d_model = 8
    x = rng.normal(size=(6, d_model))
    w_q, w_k, w_v = (rng.normal(size=(d_model, d_model)) for _ in range(3))
    mha_out = multi_head_attention(x, w_q, w_k, w_v, np.eye(d_model), n_heads=1)
    ref, _ = scaled_dot_product_attention(x @ w_q, x @ w_k, x @ w_v, causal_mask(6))
    assert np.allclose(mha_out, ref)

    # --- multi-head: shape, and causality end to end ---
    w_o = rng.normal(size=(d_model, d_model))
    out1 = multi_head_attention(x, w_q, w_k, w_v, w_o, n_heads=4)
    assert out1.shape == (6, d_model)
    x2 = x.copy()
    x2[-1] += 10.0  # perturb only the last token
    out2 = multi_head_attention(x2, w_q, w_k, w_v, w_o, n_heads=4)
    assert np.allclose(out1[:-1], out2[:-1]), "earlier positions saw the future"
    assert not np.allclose(out1[-1], out2[-1])

    # --- multi-head: matches an explicit per-head loop (catches bad splits) ---
    d_h = d_model // 4
    heads = []
    for h in range(4):
        cols = slice(h * d_h, (h + 1) * d_h)
        o_h, _ = scaled_dot_product_attention(
            x @ w_q[:, cols], x @ w_k[:, cols], x @ w_v[:, cols], causal_mask(6)
        )
        heads.append(o_h)
    assert np.allclose(out1, np.concatenate(heads, axis=-1) @ w_o)

    print("All tests passed.")
```

## Challenge 2 - 02_bpe_tokenizer.py

Source: [02_bpe_tokenizer.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/02_bpe_tokenizer.py)

```python
"""Challenge 02 - Byte-level BPE tokenizer: train, encode, decode (Medium).

PROBLEM
-------
Implement a byte-level Byte Pair Encoding tokenizer (stdlib only):

class BPETokenizer:
    def train(self, text: str, vocab_size: int) -> None
        Start from the 256 raw bytes. Repeatedly find the most frequent
        adjacent token pair in the corpus and merge it into a new token,
        until the vocab reaches `vocab_size` (or no pairs remain).
        Break frequency ties deterministically.

    def encode(self, text: str) -> list[int]
        Apply the learned merges to arbitrary text. Merges must be applied
        in the ORDER they were learned (lowest merge rank first), not
        greedily left-to-right.

    def decode(self, ids: list[int]) -> str
        Invert encode. decode(encode(s)) == s for ANY string s, including
        text never seen in training (byte-level means no <unk>).

INTERVIEW NOTES
---------------
A strong solution: works on raw UTF-8 bytes so any unicode round-trips;
applies merges by training rank at encode time (the classic GPT-2 approach:
repeatedly merge the pair with the lowest rank present); keeps train() and
encode() logic consistent so encoding the training text reproduces the
final training state.

Common mistakes: operating on Python chars instead of bytes (then decode
crashes on unseen characters); merging greedily left-to-right at encode
time (produces different tokens than training did); nondeterministic
tie-breaking (dict order) so two training runs disagree; a full rescan of
the corpus per merge (O(n * merges)) that times out on a big corpus - fine
here, but say how you'd fix it (update pair counts only around each merge
site and pick the next merge from a priority queue).

Follow-up variations: why byte-level vs char-level (no OOV, 256-symbol
base alphabet); regex pre-tokenization (GPT-2 and tiktoken encodings split
text into word, number and punctuation chunks first, so merges never cross
those boundaries - why does that help?); special tokens and why they're
inserted outside BPE; how tokenizer choice affects arithmetic and code
(single-digit vs up-to-3-digit number chunks, whitespace runs in code).
"""
from __future__ import annotations


def _pair_counts(ids: list[int]) -> dict[tuple[int, int], int]:
    counts: dict[tuple[int, int], int] = {}
    for pair in zip(ids, ids[1:]):
        counts[pair] = counts.get(pair, 0) + 1
    return counts


def _merge(ids: list[int], pair: tuple[int, int], new_id: int) -> list[int]:
    """Replace every non-overlapping occurrence of `pair` with `new_id`."""
    out: list[int] = []
    i = 0
    while i < len(ids):
        if i + 1 < len(ids) and (ids[i], ids[i + 1]) == pair:
            out.append(new_id)
            i += 2
        else:
            out.append(ids[i])
            i += 1
    return out


class BPETokenizer:
    def __init__(self) -> None:
        self.merges: dict[tuple[int, int], int] = {}  # pair -> new token id
        self.vocab: dict[int, bytes] = {i: bytes([i]) for i in range(256)}

    def train(self, text: str, vocab_size: int) -> None:
        assert vocab_size >= 256, "byte-level BPE needs at least 256 tokens"
        self.merges = {}
        self.vocab = {i: bytes([i]) for i in range(256)}
        ids = list(text.encode("utf-8"))
        while len(self.vocab) < vocab_size:
            counts = _pair_counts(ids)
            if not counts:
                break
            # Highest count wins; ties broken by smallest pair -> deterministic.
            pair = min(counts, key=lambda p: (-counts[p], p))
            new_id = len(self.vocab)
            self.merges[pair] = new_id
            self.vocab[new_id] = self.vocab[pair[0]] + self.vocab[pair[1]]
            ids = _merge(ids, pair, new_id)

    def encode(self, text: str) -> list[int]:
        ids = list(text.encode("utf-8"))
        while len(ids) >= 2:
            # Merge the pair that was learned EARLIEST among pairs present.
            # Token ids double as merge ranks (lower id == learned earlier).
            pairs = set(zip(ids, ids[1:]))
            best = min(pairs, key=lambda p: self.merges.get(p, float("inf")))
            if best not in self.merges:
                break  # nothing left to merge
            ids = _merge(ids, best, self.merges[best])
        return ids

    def decode(self, ids: list[int]) -> str:
        data = b"".join(self.vocab[i] for i in ids)
        # errors="replace": a token sequence sliced mid-codepoint shouldn't crash
        return data.decode("utf-8", errors="replace")


if __name__ == "__main__":
    corpus = (
        "the quick brown fox jumps over the lazy dog. "
        "the quicker brown foxes jump over the lazier dogs. "
        "tokenizers turn text into tokens; the best tokenizers are boring. "
    ) * 20

    tok = BPETokenizer()
    tok.train(corpus, vocab_size=300)

    # --- vocab size and merge bookkeeping ---
    assert len(tok.vocab) == 300
    assert len(tok.merges) == 44  # 300 - 256
    assert all(len(tok.vocab[i]) >= 2 for i in range(256, 300))

    # --- round-trip on training text ---
    assert tok.decode(tok.encode(corpus)) == corpus

    # --- encode == replaying every merge in learned (rank) order ---
    # dicts keep insertion order, so iterating merges walks ranks 0, 1, 2, ...
    for text in (corpus, "the lazier fox quizzed the boring tokenizers"):
        replay = list(text.encode("utf-8"))
        for pair, new_id in tok.merges.items():
            replay = _merge(replay, pair, new_id)
        assert tok.encode(text) == replay, "encode must apply merges by rank"

    # --- round-trip on UNSEEN text, including multibyte unicode ---
    unseen = "Héllo, 世界! Zebras quiz vexed jockeys - 🚀 naïve café №42"
    assert tok.decode(tok.encode(unseen)) == unseen

    # --- compression: trained text uses fewer tokens than raw bytes ---
    n_bytes = len(corpus.encode("utf-8"))
    n_tokens = len(tok.encode(corpus))
    assert n_tokens < 0.6 * n_bytes, f"weak compression: {n_tokens}/{n_bytes}"

    # --- frequent word compresses; encode matches training-time merges ---
    # Note: without pre-tokenization, merges cross word boundaries, so the
    # learned token is " the " (spaces included) - exactly why GPT-2 style
    # tokenizers regex-split into words BEFORE running BPE.
    the_ids = tok.encode(" the ")
    assert len(the_ids) == 1 and tok.vocab[the_ids[0]] == b" the "
    assert tok.decode(the_ids) == " the "

    # --- determinism: retraining gives identical merges ---
    tok2 = BPETokenizer()
    tok2.train(corpus, vocab_size=300)
    assert tok2.merges == tok.merges
    assert tok2.encode(unseen) == tok.encode(unseen)

    # --- edge cases ---
    assert tok.encode("") == []
    assert tok.decode([]) == ""
    single = "\x00"  # raw byte outside any merge
    assert tok.decode(tok.encode(single)) == single

    # --- untrained tokenizer degrades to plain UTF-8 bytes ---
    fresh = BPETokenizer()
    assert fresh.encode("ab") == [97, 98]
    assert fresh.decode([97, 98]) == "ab"

    print("All tests passed.")
```

## Challenge 3 - 03_sampling.py

Source: [03_sampling.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/03_sampling.py)

```python
"""Challenge 03 - Sampling strategies: temperature, top-k, top-p, min-p, repetition penalty (Easy).

PROBLEM
-------
Implement the standard LLM decoding toolbox over a 1-D logits vector
(shape (vocab_size,)), numpy only:

1. apply_temperature(logits, temperature) -> logits / T          (T > 0)
2. apply_repetition_penalty(logits, generated_ids, penalty)
   CTRL-style, with the sign fix used by Hugging Face transformers: for
   every token already generated, divide its logit by `penalty` if
   positive, multiply if negative (penalty > 1 discourages).
3. top_k_filter(logits, k)   -> keep the k highest logits, others -> -inf
4. top_p_filter(logits, p)   -> nucleus: keep the smallest set of tokens
   (by descending probability) whose cumulative probability >= p
5. min_p_filter(logits, min_p) -> keep tokens with prob >= min_p * max_prob
6. sample(logits, *, temperature=1.0, top_k=None, top_p=None, min_p=None,
          repetition_penalty=1.0, generated_ids=(), rng=None) -> int
   Pipeline: penalty -> temperature -> top_k -> top_p -> min_p -> softmax
   -> draw. Filters mark dropped tokens as -inf; softmax renormalizes.

INTERVIEW NOTES
---------------
A strong solution: filters by setting -inf and renormalizing via softmax
(never zeroing probabilities without renormalizing); applies temperature
BEFORE the filters (order changes which tokens survive top-p); always keeps
at least the top token in top-p (p smaller than the max prob must not
produce an empty set).

Common mistakes: dividing probabilities instead of logits by T; top-p on
unsorted cumulative sums; off-by-one at the nucleus boundary (the token that
crosses p is INCLUDED); repetition penalty that multiplies negative logits
by 1/penalty, which *encourages* repeats; forgetting penalty is applied per
unique token, not per occurrence.

Follow-up variations: why min-p adapts better than top-p when the
distribution is flat vs peaked; greedy vs T->0 equivalence; frequency and
presence penalties (additive, per the OpenAI API) vs multiplicative CTRL
penalty; some stacks offer a temperature-last order so truncation sees the
unscaled distribution - what changes?; beam search and why it's rare for
open-ended chat generation; why you should check which sampling knobs a
hosted model actually honours (some reasoning models restrict or ignore
temperature/top_p overrides).
"""
from __future__ import annotations

from collections.abc import Sequence

import numpy as np


def softmax(x: np.ndarray) -> np.ndarray:
    e = np.exp(x - np.max(x))
    return e / e.sum()


def apply_temperature(logits: np.ndarray, temperature: float) -> np.ndarray:
    assert temperature > 0, "T=0 is greedy decoding; handle it as argmax"
    return logits / temperature


def apply_repetition_penalty(
    logits: np.ndarray, generated_ids: Sequence[int], penalty: float
) -> np.ndarray:
    out = logits.astype(float).copy()
    for i in set(generated_ids):  # per unique token, not per occurrence
        out[i] = out[i] / penalty if out[i] > 0 else out[i] * penalty
    return out


def top_k_filter(logits: np.ndarray, k: int) -> np.ndarray:
    assert 1 <= k <= logits.size
    kth = np.sort(logits)[-k]  # value of the k-th largest logit
    return np.where(logits >= kth, logits, -np.inf)


def top_p_filter(logits: np.ndarray, p: float) -> np.ndarray:
    assert 0 < p <= 1
    probs = softmax(logits)
    order = np.argsort(-probs)  # descending
    csum = np.cumsum(probs[order])
    # First index where cumulative mass reaches p; that token is included,
    # so even p < max_prob keeps the top token.
    cutoff = int(np.searchsorted(csum, p))
    keep = order[: cutoff + 1]
    out = np.full(logits.shape, -np.inf)
    out[keep] = logits[keep]
    return out


def min_p_filter(logits: np.ndarray, min_p: float) -> np.ndarray:
    assert 0 < min_p <= 1
    probs = softmax(logits)
    return np.where(probs >= min_p * probs.max(), logits, -np.inf)


def sample(
    logits: np.ndarray,
    *,
    temperature: float = 1.0,
    top_k: int | None = None,
    top_p: float | None = None,
    min_p: float | None = None,
    repetition_penalty: float = 1.0,
    generated_ids: Sequence[int] = (),
    rng: np.random.Generator | None = None,
) -> int:
    rng = rng or np.random.default_rng()
    x = logits.astype(float)
    if repetition_penalty != 1.0:
        x = apply_repetition_penalty(x, generated_ids, repetition_penalty)
    x = apply_temperature(x, temperature)
    if top_k is not None:
        x = top_k_filter(x, top_k)
    if top_p is not None:
        x = top_p_filter(x, top_p)
    if min_p is not None:
        x = min_p_filter(x, min_p)
    return int(rng.choice(x.size, p=softmax(x)))


if __name__ == "__main__":
    rng = np.random.default_rng(0)
    # Logits chosen so softmax(logits) is exactly [0.5, 0.3, 0.15, 0.05].
    probs = np.array([0.5, 0.3, 0.15, 0.05])
    logits = np.log(probs)
    assert np.allclose(softmax(logits), probs)

    # --- temperature: <1 sharpens, >1 flattens ---
    assert softmax(apply_temperature(logits, 0.5)).max() > probs.max()
    assert softmax(apply_temperature(logits, 2.0)).max() < probs.max()
    hot = softmax(apply_temperature(logits, 100.0))
    assert np.allclose(hot, 0.25, atol=1e-2)  # -> uniform

    # --- top-k keeps exactly k tokens, and the right ones ---
    f = top_k_filter(logits, 2)
    assert np.isfinite(f).sum() == 2 and np.all(np.isinf(f[[2, 3]]))
    assert np.isfinite(top_k_filter(logits, 1)).sum() == 1

    # --- top-p: minimal nucleus, crossing token included ---
    f = top_p_filter(logits, 0.75)  # 0.5 < 0.75, 0.5+0.3 >= 0.75 -> keep {0,1}
    assert np.isfinite(f[[0, 1]]).all() and np.isinf(f[[2, 3]]).all()
    f = top_p_filter(logits, 0.3)  # smaller than max prob: still keeps top token
    assert np.isfinite(f).sum() == 1 and np.isfinite(f[0])
    assert np.isfinite(top_p_filter(logits, 1.0)).sum() == 4  # p=1 keeps all
    renorm = softmax(top_p_filter(logits, 0.75))
    assert np.allclose(renorm[[0, 1]], [0.5 / 0.8, 0.3 / 0.8])  # renormalized

    # --- min-p: threshold is relative to the max probability ---
    f = min_p_filter(logits, 0.2)  # cutoff = 0.2 * 0.5 = 0.1 -> keep {0,1,2}
    assert np.isfinite(f[[0, 1, 2]]).all() and np.isinf(f[3])

    # --- repetition penalty: divide positive, multiply negative ---
    pen = apply_repetition_penalty(np.array([2.0, -2.0, 0.5]), [0, 1, 1], 2.0)
    assert np.allclose(pen, [1.0, -4.0, 0.5])
    # penalised-away token loses probability mass
    p_before = softmax(np.array([2.0, -2.0, 0.5]))
    p_after = softmax(pen)
    assert p_after[0] < p_before[0] and p_after[2] > p_before[2]

    # --- sample(): top_k=1 is greedy regardless of randomness ---
    big = rng.normal(size=1000)
    for _ in range(10):
        assert sample(big, top_k=1, rng=rng) == int(np.argmax(big))

    # --- sample(): empirical frequencies track the distribution ---
    draws = np.array([sample(logits, rng=rng) for _ in range(4000)])
    freq0 = float(np.mean(draws == 0))
    assert 0.45 < freq0 < 0.55, f"token 0 frequency {freq0} far from 0.5"
    # filters actually constrain the support
    draws = {sample(logits, top_p=0.75, rng=rng) for _ in range(500)}
    assert draws <= {0, 1}

    # --- sample(): temperature runs BEFORE top-p, so it changes the nucleus ---
    # At T=1, p=0.75 keeps {0, 1}. At T=0.25 probs are ~[0.88, 0.11, ...], so
    # token 0 alone crosses 0.75 and must be the only survivor.
    sharp = softmax(apply_temperature(logits, 0.25))
    assert sharp[0] > 0.75
    draws = {sample(logits, temperature=0.25, top_p=0.75, rng=rng) for _ in range(200)}
    assert draws == {0}, f"temperature must be applied before top-p, got {draws}"

    print("All tests passed.")
```

## Challenge 4 - 04_positional_encodings.py

Source: [04_positional_encodings.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/04_positional_encodings.py)

```python
"""Challenge 04 - Positional encodings: sinusoidal + RoPE (Medium).

PROBLEM
-------
Numpy only:

1. sinusoidal_encoding(n_positions: int, d_model: int) -> np.ndarray
   The "Attention Is All You Need" table, shape (n_positions, d_model):
       PE[pos, 2i]   = sin(pos / 10000^(2i / d_model))
       PE[pos, 2i+1] = cos(pos / 10000^(2i / d_model))
   d_model is even. Build it vectorized (no double loop).

2. apply_rope(x, positions=None, base=10000.0) -> np.ndarray
   Rotary Position Embedding, half-split ("rotate half") convention as used
   by GPT-NeoX and the Hugging Face Llama port (Meta's reference Llama code
   rotates interleaved pairs instead, so converted checkpoints permute the
   Q/K weights). x has shape (..., T, d) with d even; dimension pair
   (j, j + d/2) is rotated by angle pos * theta_j, theta_j = base^(-2j/d).
   `positions` is an optional (T,) int array (defaults to 0..T-1) - needed
   for KV-cache decode, where the new token's position is not 0.

INTERVIEW NOTES
---------------
A strong solution: knows RoPE rotates Q and K *inside* attention (it is not
added to embeddings like sinusoidal PE); can state the key property - the
rotation makes q_m . k_n depend only on the offset m - n, giving relative
position from an absolute encoding; mentions that rotations preserve norms
so attention logit scale is unchanged; accepts explicit positions (cache-
aware) rather than assuming 0..T-1.

Common mistakes: mixing the interleaved (original paper, pairs (2i, 2i+1))
and half-split (pairs (i, i + d/2)) conventions - both are valid but
incompatible, a classic source of broken checkpoint conversions; wrong
frequency exponent (theta_j must span 1 down to ~1/base across dims);
adding RoPE to V (it belongs on Q and K only).

Follow-up variations: why low dims rotate fast and high dims slow
(multi-scale positional resolution); context extension - position
interpolation, NTK-aware / YaRN scaling of theta, and raising the base
(many long-context models ship base 500000 or higher); ALiBi as a
bias-based alternative; decoupled RoPE in multi-head latent attention
(DeepSeek-V2/V3) and interleaving no-position (NoPE) layers with RoPE
layers; why learned absolute embeddings fail to extrapolate.
"""
from __future__ import annotations

import numpy as np


def sinusoidal_encoding(n_positions: int, d_model: int) -> np.ndarray:
    assert d_model % 2 == 0
    pos = np.arange(n_positions)[:, None]            # (T, 1)
    i = np.arange(d_model // 2)[None, :]             # (1, d/2)
    angles = pos / (10000.0 ** (2 * i / d_model))    # (T, d/2)
    pe = np.empty((n_positions, d_model))
    pe[:, 0::2] = np.sin(angles)
    pe[:, 1::2] = np.cos(angles)
    return pe


def apply_rope(
    x: np.ndarray,
    positions: np.ndarray | None = None,
    base: float = 10000.0,
) -> np.ndarray:
    t, d = x.shape[-2], x.shape[-1]
    assert d % 2 == 0
    if positions is None:
        positions = np.arange(t)
    theta = base ** (-np.arange(0, d, 2) / d)        # (d/2,) frequencies
    angles = positions[:, None] * theta[None, :]     # (T, d/2)
    cos, sin = np.cos(angles), np.sin(angles)
    x1, x2 = x[..., : d // 2], x[..., d // 2:]
    # 2-D rotation of each (x1_j, x2_j) pair by its angle
    return np.concatenate([x1 * cos - x2 * sin, x1 * sin + x2 * cos], axis=-1)


if __name__ == "__main__":
    rng = np.random.default_rng(0)

    # --- sinusoidal: hand-computed values, d_model=4 ---
    # theta for dim pairs: [1, 1/100] since 10000^(2*1/4) = 100.
    pe = sinusoidal_encoding(8, 4)
    assert pe.shape == (8, 4)
    assert np.allclose(pe[0], [0.0, 1.0, 0.0, 1.0])          # pos 0: sin=0, cos=1
    assert np.allclose(pe[1], [np.sin(1), np.cos(1), np.sin(0.01), np.cos(0.01)])
    assert np.allclose(pe[5, 2], np.sin(5 / 100.0))

    # --- each (sin, cos) pair lies on the unit circle ---
    pe = sinusoidal_encoding(50, 64)
    assert np.allclose(pe[:, 0::2] ** 2 + pe[:, 1::2] ** 2, 1.0)
    # values bounded (unlike learned embeddings, no growth with position)
    assert np.all(np.abs(pe) <= 1.0)

    # --- RoPE: position 0 is the identity rotation ---
    d = 16
    q = rng.normal(size=(1, d))
    assert np.allclose(apply_rope(q, positions=np.array([0])), q)

    # --- RoPE: hand-computed, pins the half-split pairing (j, j + d/2) ---
    # d=4: theta = [1, 1/100]. e0 at position 1 rotates within pair (0, 2) by
    # 1 rad. The interleaved convention would pair (0, 1) and give
    # [cos 1, sin 1, 0, 0] instead.
    e0 = np.array([[1.0, 0.0, 0.0, 0.0]])
    assert np.allclose(apply_rope(e0, positions=np.array([1])),
                       [[np.cos(1), 0.0, np.sin(1), 0.0]])
    e1 = np.array([[0.0, 1.0, 0.0, 0.0]])  # slow pair (1, 3): angle 2 * 0.01
    assert np.allclose(apply_rope(e1, positions=np.array([2])),
                       [[0.0, np.cos(0.02), 0.0, np.sin(0.02)]])

    # --- RoPE preserves norms (pure rotation) ---
    x = rng.normal(size=(7, d))
    rx = apply_rope(x)
    assert np.allclose(np.linalg.norm(rx, axis=-1), np.linalg.norm(x, axis=-1))

    # --- THE property: q_m . k_n depends only on the offset m - n ---
    qv = rng.normal(size=(1, d))
    kv = rng.normal(size=(1, d))

    def rot_dot(m: int, n: int) -> float:
        qm = apply_rope(qv, positions=np.array([m]))
        kn = apply_rope(kv, positions=np.array([n]))
        return float((qm @ kn.T).item())

    assert np.isclose(rot_dot(3, 7), rot_dot(10, 14), atol=1e-9)     # offset -4
    assert np.isclose(rot_dot(0, 5), rot_dot(100, 105), atol=1e-9)   # offset -5
    assert not np.isclose(rot_dot(3, 7), rot_dot(3, 8), atol=1e-6)   # offset matters

    # --- explicit positions match the default range (KV-cache decode) ---
    full = apply_rope(x)
    last = apply_rope(x[-1:], positions=np.array([6]))
    assert np.allclose(full[-1:], last), "cached decode must pass true position"

    # --- batched input: leading axes broadcast (e.g. heads) ---
    xb = rng.normal(size=(2, 4, 7, d))  # (batch, heads, T, d)
    rb = apply_rope(xb)
    assert rb.shape == xb.shape
    assert np.allclose(rb[1, 2], apply_rope(xb[1, 2]))

    # --- rotation is linear: rope(a+b) == rope(a) + rope(b) ---
    a, b = rng.normal(size=(5, d)), rng.normal(size=(5, d))
    assert np.allclose(apply_rope(a + b), apply_rope(a) + apply_rope(b))

    print("All tests passed.")
```

## Challenge 5 - 05_layernorm_and_softmax.py

Source: [05_layernorm_and_softmax.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/05_layernorm_and_softmax.py)

```python
"""Challenge 05 - Numerically stable softmax, LayerNorm, RMSNorm (Easy).

PROBLEM
-------
Numpy only:

1. softmax(x, axis=-1) -> np.ndarray
   Must not overflow for logits like 1e4 (naive exp(1e4) = inf -> nan).

2. log_softmax(x, axis=-1) -> np.ndarray
   Computed directly, NOT as np.log(softmax(x)) - that underflows to
   log(0) = -inf for strongly negative logits.

3. layer_norm(x, gamma, beta, eps=1e-5) -> np.ndarray
   Normalize over the LAST axis to zero mean / unit variance (biased
   variance, as in PyTorch), then scale and shift:
       y = (x - mean) / sqrt(var + eps) * gamma + beta

4. rms_norm(x, gamma, eps=1e-6) -> np.ndarray
   Llama-style: no mean subtraction, no beta:
       y = x / sqrt(mean(x^2) + eps) * gamma

INTERVIEW NOTES
---------------
A strong solution: subtracts the row max in softmax and explains WHY it is
exact (softmax is shift-invariant: exp(x-c)/sum(exp(x-c)) == softmax(x));
puts eps INSIDE the sqrt; uses the biased variance (ddof=0); knows RMSNorm
drops mean-centring because re-centring empirically adds little while the
mean reduction costs an extra pass - one reason Llama, Mistral, Qwen and
most current open-weight LLMs use it.

Common mistakes: eps outside the sqrt (subtly different, breaks checkpoint
parity); normalizing over the wrong axis (batch instead of features - that's
BatchNorm: outputs then depend on what else is in the batch, and in a causal
LM, statistics over the batch and time axes leak future tokens during
training); log(softmax(x)) instead of a fused log-softmax; forgetting
gamma/beta entirely.

Follow-up variations: pre-norm vs post-norm transformer blocks (pre-norm
keeps a clean residual path and tolerates little or no warmup; post-norm was
the original and is harder to train deep); why a pre-norm stack needs a
final norm before the LM head (the residual stream itself is never
normalized); QK-norm to tame attention logit growth; norms placed after the
sublayer as well as, or instead of, before it in some recent open models;
where float16 overflows first and why norms usually run in float32 even in
mixed-precision training.
"""
from __future__ import annotations

import numpy as np


def softmax(x: np.ndarray, axis: int = -1) -> np.ndarray:
    x_max = np.max(x, axis=axis, keepdims=True)
    e = np.exp(x - x_max)  # largest exponent is exp(0) = 1: cannot overflow
    return e / np.sum(e, axis=axis, keepdims=True)


def log_softmax(x: np.ndarray, axis: int = -1) -> np.ndarray:
    x_max = np.max(x, axis=axis, keepdims=True)
    shifted = x - x_max
    # log-sum-exp trick: logsumexp(x) = max + log(sum(exp(x - max)))
    return shifted - np.log(np.sum(np.exp(shifted), axis=axis, keepdims=True))


def layer_norm(
    x: np.ndarray, gamma: np.ndarray, beta: np.ndarray, eps: float = 1e-5
) -> np.ndarray:
    mean = x.mean(axis=-1, keepdims=True)
    var = x.var(axis=-1, keepdims=True)  # biased (ddof=0), matches PyTorch
    return (x - mean) / np.sqrt(var + eps) * gamma + beta


def rms_norm(x: np.ndarray, gamma: np.ndarray, eps: float = 1e-6) -> np.ndarray:
    rms = np.sqrt(np.mean(x * x, axis=-1, keepdims=True) + eps)
    return x / rms * gamma


if __name__ == "__main__":
    rng = np.random.default_rng(0)

    # --- softmax: stability with huge and tiny logits ---
    s = softmax(np.array([1e4, 1e4 + 1, 1e4 + 2]))
    assert np.all(np.isfinite(s)) and np.isclose(s.sum(), 1.0)
    assert np.allclose(s, softmax(np.array([0.0, 1.0, 2.0])))  # shift-invariant
    s = softmax(np.array([-1e4, -1e4 + 1]))
    assert np.all(np.isfinite(s)) and np.isclose(s.sum(), 1.0)
    # hand-computed: softmax([0, log 3]) = [1/4, 3/4]
    assert np.allclose(softmax(np.array([0.0, np.log(3.0)])), [0.25, 0.75])
    # rows of a matrix normalize independently
    m = rng.normal(size=(4, 10))
    assert np.allclose(softmax(m).sum(axis=-1), 1.0)

    # --- log_softmax: stable where log(softmax) is not ---
    x = np.array([0.0, -2000.0])
    ls = log_softmax(x)
    assert np.all(np.isfinite(ls)) and np.isclose(ls[1], -2000.0, atol=1e-6)
    with np.errstate(divide="ignore"):  # provoke the naive path on purpose
        naive = np.log(softmax(x))
    assert np.isinf(naive[1]), "naive path underflows - that's the point"
    # agrees with log(softmax) in the well-behaved regime
    y = rng.normal(size=(3, 5))
    assert np.allclose(log_softmax(y), np.log(softmax(y)))
    assert np.allclose(np.exp(log_softmax(y)).sum(axis=-1), 1.0)

    # --- layer_norm: statistics and affine parameters ---
    d = 64
    x = rng.normal(loc=5.0, scale=3.0, size=(8, d))
    ones, zeros = np.ones(d), np.zeros(d)
    y = layer_norm(x, ones, zeros)
    assert np.allclose(y.mean(axis=-1), 0.0, atol=1e-7)
    assert np.allclose(y.var(axis=-1), 1.0, atol=1e-3)  # eps makes it ~1
    y2 = layer_norm(x, 2 * ones, 3 * ones)
    assert np.allclose(y2, 2 * y + 3)
    # invariant to per-row shift and positive scale of the input
    assert np.allclose(layer_norm(4.0 * x + 7.0, ones, zeros), y, atol=1e-6)
    # hand-computed: [1, 2, 3] has mean 2 and BIASED var 2/3, so the output is
    # [-sqrt(1.5), 0, sqrt(1.5)]. Unbiased var (1.0) would give [-1, 0, 1].
    ln3 = layer_norm(np.array([1.0, 2.0, 3.0]), np.ones(3), np.zeros(3), eps=0.0)
    assert np.allclose(ln3, [-np.sqrt(1.5), 0.0, np.sqrt(1.5)])

    # --- rms_norm: hand-computed value, scale-invariance, NO shift-invariance ---
    # [2, -2, 2, -2] has mean(x^2) = 4, rms = 2; gamma then scales per feature.
    r4 = rms_norm(np.array([2.0, -2.0, 2.0, -2.0]), np.array([1.0, 2.0, 3.0, 4.0]), eps=0.0)
    assert np.allclose(r4, [1.0, -2.0, 3.0, -4.0])
    g = np.ones(d)
    r = rms_norm(x, g)
    assert np.allclose(np.sqrt(np.mean(r**2, axis=-1)), 1.0, atol=1e-3)
    assert np.allclose(rms_norm(5.0 * x, g), r, atol=1e-6)      # scale-invariant
    assert not np.allclose(rms_norm(x + 10.0, g), r, atol=1e-2)  # shift matters
    # rms_norm == layer_norm when the input is already zero-mean
    xc = x - x.mean(axis=-1, keepdims=True)
    assert np.allclose(rms_norm(xc, g), layer_norm(xc, g, zeros), atol=1e-4)

    print("All tests passed.")
```

## Challenge 6 - 06_kv_cache.py

Source: [06_kv_cache.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/06_kv_cache.py)

```python
"""Challenge 06 - Autoregressive decoding with vs. without a KV cache (Medium).

PROBLEM
-------
Given a toy single-layer causal-attention language model (provided: embedding
matrix, Wq/Wk/Wv/Wo, unembedding matrix), implement greedy decoding two ways
and prove they are equivalent:

1. generate_no_cache(model, prompt_ids, n_new) -> list[int]
   Every step re-runs the FULL forward pass over the whole sequence and takes
   the last position's logits. Per-step attention cost: O(T^2).

2. generate_with_cache(model, prompt_ids, n_new) -> list[int]
   Keep K and V for every processed position. Each step embeds ONE token,
   computes its q/k/v, appends k/v to the cache, and attends the single query
   over all cached keys. Per-step attention cost: O(T). No causal mask is
   needed: the cache only contains the past.

Both must produce byte-identical token sequences and (near-)identical logits.
Instrument the model to count q.k score dot-products as a FLOP proxy and show
the cached path does asymptotically less work.

INTERVIEW NOTES
---------------
A strong solution: explains WHY caching is exact (causal attention means
k/v at past positions never change when a token is appended; only the new
query is needed); attends the new query over ALL cached positions including
itself; notes the memory bill - per token the cache stores
2 * n_layers * n_kv_heads * d_head values (times bytes per value), which is
why long-context decode is memory-bound and why GQA/MQA shrink n_kv_heads
and MLA (DeepSeek-V2/V3) caches a compressed latent instead of full K/V.

Common mistakes: applying a causal mask in the cached path and accidentally
masking valid past positions; recomputing k/v for the whole prefix each step
(cache exists but saves nothing); forgetting positional information - with
RoPE the new token must be rotated by its TRUE absolute position, not 0
(this toy model omits positions to keep the diff focused on caching).

Follow-up variations: prefill vs decode phases (compute-bound vs memory-
bandwidth-bound) and serving them on separate GPU pools (prefill/decode
disaggregation); continuous batching; PagedAttention (vLLM) for cache
fragmentation; prefix caching to reuse a shared system prompt's KV across
requests; cache quantization (fp8 KV); sliding-window attention and
attention sinks as cache-eviction strategies; speculative decoding.
"""
from __future__ import annotations

import numpy as np


def softmax(x: np.ndarray, axis: int = -1) -> np.ndarray:
    e = np.exp(x - np.max(x, axis=axis, keepdims=True))
    return e / np.sum(e, axis=axis, keepdims=True)


class TinyDecoder:
    """One causal self-attention layer + residual + unembedding."""

    def __init__(self, vocab_size: int, d_model: int, seed: int = 0) -> None:
        rng = np.random.default_rng(seed)
        s = 1.0 / np.sqrt(d_model)
        self.emb = rng.normal(0.0, s, (vocab_size, d_model))
        self.w_q = rng.normal(0.0, s, (d_model, d_model))
        self.w_k = rng.normal(0.0, s, (d_model, d_model))
        self.w_v = rng.normal(0.0, s, (d_model, d_model))
        self.w_o = rng.normal(0.0, s, (d_model, d_model))
        self.w_u = rng.normal(0.0, s, (d_model, vocab_size))  # unembedding
        self.d_model = d_model
        self.score_dots = 0  # number of q.k dot products computed (FLOP proxy)

    def forward_full(self, token_ids: list[int]) -> np.ndarray:
        """Recompute everything. Returns logits for every position: (T, V)."""
        x = self.emb[np.asarray(token_ids)]                      # (T, d)
        q, k, v = x @ self.w_q, x @ self.w_k, x @ self.w_v
        t = len(token_ids)
        self.score_dots += t * t
        scores = q @ k.T / np.sqrt(self.d_model)                 # (T, T)
        scores = np.where(np.tril(np.ones((t, t), dtype=bool)), scores, -np.inf)
        h = x + softmax(scores) @ v @ self.w_o                   # residual
        return h @ self.w_u                                      # (T, V)

    def forward_step(
        self, token_id: int, cache: dict[str, list[np.ndarray]]
    ) -> np.ndarray:
        """Process ONE new token using the KV cache. Returns logits: (V,)."""
        x = self.emb[token_id]                                   # (d,)
        q = x @ self.w_q
        cache["k"].append(x @ self.w_k)
        cache["v"].append(x @ self.w_v)
        k = np.stack(cache["k"])                                 # (T_past+1, d)
        v = np.stack(cache["v"])
        self.score_dots += k.shape[0]
        scores = k @ q / np.sqrt(self.d_model)                   # (T_past+1,)
        h = x + softmax(scores) @ v @ self.w_o
        return h @ self.w_u                                      # (V,)


def generate_no_cache(
    model: TinyDecoder, prompt_ids: list[int], n_new: int
) -> list[int]:
    ids = list(prompt_ids)
    for _ in range(n_new):
        logits = model.forward_full(ids)          # O(T^2) attention, every step
        ids.append(int(np.argmax(logits[-1])))
    return ids


def generate_with_cache(
    model: TinyDecoder, prompt_ids: list[int], n_new: int
) -> list[int]:
    ids = list(prompt_ids)
    cache: dict[str, list[np.ndarray]] = {"k": [], "v": []}
    logits = None
    for tok in prompt_ids:                        # prefill (token by token here)
        logits = model.forward_step(tok, cache)
    for _ in range(n_new):                        # decode: O(T) per step
        nxt = int(np.argmax(logits))
        ids.append(nxt)
        logits = model.forward_step(nxt, cache)
    return ids


if __name__ == "__main__":
    vocab, d_model, n_new = 50, 16, 20
    prompt = [1, 7, 42]

    # --- exactness: the two decoding paths agree token for token ---
    m1 = TinyDecoder(vocab, d_model)
    out_full = generate_no_cache(m1, prompt, n_new)
    ops_full = m1.score_dots

    m2 = TinyDecoder(vocab, d_model)  # same seed -> identical weights
    out_cache = generate_with_cache(m2, prompt, n_new)
    ops_cache = m2.score_dots

    assert out_full == out_cache, f"{out_full} != {out_cache}"
    assert len(out_full) == len(prompt) + n_new
    assert len(set(out_full[len(prompt):])) >= 4, \
        "degenerate generation; equivalence test would prove little"

    # --- per-step logits agree numerically, not just argmax ---
    m3 = TinyDecoder(vocab, d_model)
    cache: dict[str, list[np.ndarray]] = {"k": [], "v": []}
    for i, tok in enumerate(out_full):
        step_logits = m3.forward_step(tok, cache)
        full_logits = m3.forward_full(out_full[: i + 1])[-1]
        assert np.allclose(step_logits, full_logits, atol=1e-10)

    # --- the cache state has one k and one v per processed token ---
    assert len(cache["k"]) == len(cache["v"]) == len(out_full)
    assert cache["k"][0].shape == (d_model,)

    # --- work: cached decoding does asymptotically less ---
    # no-cache: sum of T^2 over steps; cache: sum of T (here T runs 3..22).
    t0, T = len(prompt), len(prompt) + n_new
    assert ops_full == sum(t * t for t in range(t0, T))
    assert ops_cache == sum(range(1, T + 1))
    assert ops_cache < ops_full / 10, (ops_cache, ops_full)

    # --- prompt is preserved verbatim ---
    assert out_full[: len(prompt)] == prompt

    print(f"score dot-products  no cache: {ops_full}   with cache: {ops_cache}")
    print("All tests passed.")
```

## Challenge 7 - 07_mini_gpt_forward.py

Source: [07_mini_gpt_forward.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/07_mini_gpt_forward.py)

```python
"""Challenge 07 - Mini GPT Forward Pass (Hard)

PROBLEM
-------
Implement the full forward pass of a decoder-only transformer (GPT-style) in
pure numpy. No autograd, no training - just inference-time math.

Architecture (GPT-2 style, pre-norm):

    token embeddings + learned position embeddings
    -> N x [ LayerNorm -> causal multi-head self-attention -> residual add
             LayerNorm -> MLP (4x expansion, GELU)         -> residual add ]
    -> final LayerNorm
    -> logits via tied embedding matrix (x @ W_emb.T)

Required signatures:

    init_params(cfg: GPTConfig, seed: int = 0) -> dict
    gpt_forward(params: dict, cfg: GPTConfig, token_ids, return_attn=False)
        token_ids: int array of shape (batch, seq_len)
        returns logits of shape (batch, seq_len, vocab_size)
        (and, if return_attn, a list of per-layer attention weight tensors
        of shape (batch, n_heads, seq_len, seq_len))

Constraints:
- Tiny config: vocab 64, d_model 32, 2 layers, 4 heads, max_seq_len 16.
- Attention must be causal: position i may attend only to positions <= i.
- Softmax must be numerically stable (subtract the row max).

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- Correct pre-norm residual wiring (norm INSIDE the residual branch; post-norm
  is the original 2017 layout and a common mix-up).
- Head split/merge done with reshape+transpose, not Python loops over heads.
- Scaling scores by 1/sqrt(head_dim), not 1/sqrt(d_model).
- The causality argument: masking scores (not weights) before softmax so each
  row renormalizes over the visible prefix only.
Common mistakes: forgetting the mask entirely (tests below catch it), masking
with 0 instead of -inf/-1e9, applying LayerNorm over the sequence axis instead
of the feature axis, and unstable softmax overflowing in float32.
Follow-up variations: add a KV cache and show decode is O(T) per step;
convert the block to the layout most current open models use (RMSNorm,
RoPE instead of learned positions, SwiGLU MLP, no biases, often untied
unembedding); make attention weights optional to save memory; implement
grouped-query attention (fewer K/V heads than Q heads).
"""

from dataclasses import dataclass

import numpy as np


@dataclass(frozen=True)
class GPTConfig:
    vocab_size: int = 64
    d_model: int = 32
    n_layers: int = 2
    n_heads: int = 4
    max_seq_len: int = 16


def layer_norm(x: np.ndarray, g: np.ndarray, b: np.ndarray, eps: float = 1e-5) -> np.ndarray:
    mu = x.mean(axis=-1, keepdims=True)
    var = x.var(axis=-1, keepdims=True)
    return g * (x - mu) / np.sqrt(var + eps) + b


def gelu(x: np.ndarray) -> np.ndarray:
    # tanh approximation, as used in GPT-2.
    return 0.5 * x * (1.0 + np.tanh(np.sqrt(2.0 / np.pi) * (x + 0.044715 * x**3)))


def softmax(x: np.ndarray, axis: int = -1) -> np.ndarray:
    x = x - x.max(axis=axis, keepdims=True)  # stability: exp of <=0 only
    e = np.exp(x)
    return e / e.sum(axis=axis, keepdims=True)


def init_params(cfg: GPTConfig, seed: int = 0) -> dict:
    rng = np.random.default_rng(seed)

    def w(*shape: int) -> np.ndarray:
        return rng.standard_normal(shape) * 0.02

    def ln() -> dict:
        return {"g": np.ones(cfg.d_model), "b": np.zeros(cfg.d_model)}

    blocks = []
    for _ in range(cfg.n_layers):
        blocks.append({
            "ln1": ln(),
            "attn": {
                "w_qkv": w(cfg.d_model, 3 * cfg.d_model),
                "b_qkv": np.zeros(3 * cfg.d_model),
                "w_o": w(cfg.d_model, cfg.d_model),
                "b_o": np.zeros(cfg.d_model),
            },
            "ln2": ln(),
            "mlp": {
                "w1": w(cfg.d_model, 4 * cfg.d_model),
                "b1": np.zeros(4 * cfg.d_model),
                "w2": w(4 * cfg.d_model, cfg.d_model),
                "b2": np.zeros(cfg.d_model),
            },
        })
    return {"wte": w(cfg.vocab_size, cfg.d_model), "wpe": w(cfg.max_seq_len, cfg.d_model),
            "blocks": blocks, "ln_f": ln()}


def causal_self_attention(x: np.ndarray, p: dict, n_heads: int) -> tuple[np.ndarray, np.ndarray]:
    """Returns (output, attention_weights). x: (B, T, D)."""
    B, T, D = x.shape
    head_dim = D // n_heads

    qkv = x @ p["w_qkv"] + p["b_qkv"]              # (B, T, 3D)
    q, k, v = np.split(qkv, 3, axis=-1)

    def split_heads(t: np.ndarray) -> np.ndarray:  # (B, T, D) -> (B, H, T, hd)
        return t.reshape(B, T, n_heads, head_dim).transpose(0, 2, 1, 3)

    q, k, v = split_heads(q), split_heads(k), split_heads(v)

    scores = q @ k.transpose(0, 1, 3, 2) / np.sqrt(head_dim)   # (B, H, T, T)
    future = np.triu(np.ones((T, T), dtype=bool), k=1)         # True above diagonal
    scores = np.where(future, -1e9, scores)                    # mask BEFORE softmax
    weights = softmax(scores, axis=-1)

    out = weights @ v                                          # (B, H, T, hd)
    out = out.transpose(0, 2, 1, 3).reshape(B, T, D)           # merge heads
    return out @ p["w_o"] + p["b_o"], weights


def gpt_forward(params: dict, cfg: GPTConfig, token_ids, return_attn: bool = False):
    ids = np.asarray(token_ids)
    B, T = ids.shape
    assert T <= cfg.max_seq_len, "sequence longer than max_seq_len"

    x = params["wte"][ids] + params["wpe"][:T]     # (B, T, D)
    attn_maps = []
    for blk in params["blocks"]:
        a, w = causal_self_attention(layer_norm(x, **blk["ln1"]), blk["attn"], cfg.n_heads)
        x = x + a                                  # pre-norm residual
        h = layer_norm(x, **blk["ln2"])
        m = blk["mlp"]
        x = x + gelu(h @ m["w1"] + m["b1"]) @ m["w2"] + m["b2"]
        attn_maps.append(w)

    x = layer_norm(x, **params["ln_f"])
    logits = x @ params["wte"].T                   # weight tying
    return (logits, attn_maps) if return_attn else logits


if __name__ == "__main__":
    cfg = GPTConfig()
    params = init_params(cfg, seed=0)
    rng = np.random.default_rng(42)
    B, T = 2, 10
    ids = rng.integers(0, cfg.vocab_size, size=(B, T))

    # 1. Output shape.
    logits, attn_maps = gpt_forward(params, cfg, ids, return_attn=True)
    assert logits.shape == (B, T, cfg.vocab_size)
    assert len(attn_maps) == cfg.n_layers
    assert attn_maps[0].shape == (B, cfg.n_heads, T, T)

    # 2. Attention softmax rows sum to 1, and future positions get zero weight.
    for w in attn_maps:
        assert np.allclose(w.sum(axis=-1), 1.0)
        assert np.allclose(w[..., np.triu_indices(T, k=1)[0], np.triu_indices(T, k=1)[1]], 0.0)

    # 3. Causality: changing a FUTURE token must not change past logits.
    t = 6
    ids2 = ids.copy()
    ids2[:, t] = (ids2[:, t] + 1) % cfg.vocab_size
    logits2 = gpt_forward(params, cfg, ids2)
    assert np.allclose(logits[:, :t], logits2[:, :t], rtol=0.0, atol=1e-12), \
        "past logits changed when a future token changed - attention is not causal"
    # ...and the changed position itself SHOULD produce different logits.
    assert not np.allclose(logits[:, t], logits2[:, t])

    # 3b. Batch rows are independent: running row 0 alone gives the same logits
    # (catches norms or reshapes that mix the batch axis).
    assert np.allclose(gpt_forward(params, cfg, ids[:1]), logits[:1])

    # 3c. Layer-0, head-0 weights match a hand-built reference scaled by
    # 1/sqrt(head_dim) (scaling by 1/sqrt(d_model) would fail this).
    hd = cfg.d_model // cfg.n_heads
    blk0 = params["blocks"][0]
    h0 = layer_norm(params["wte"][ids[0]] + params["wpe"][:T], **blk0["ln1"])
    qkv0 = h0 @ blk0["attn"]["w_qkv"] + blk0["attn"]["b_qkv"]
    q0, k0 = qkv0[:, :hd], qkv0[:, cfg.d_model:cfg.d_model + hd]
    ref = np.where(np.tril(np.ones((T, T), dtype=bool)), q0 @ k0.T / np.sqrt(hd), -np.inf)
    assert np.allclose(attn_maps[0][0, 0], softmax(ref, axis=-1))

    # 4. Logits are finite and the next-token distribution is valid.
    assert np.isfinite(logits).all()
    probs = softmax(logits, axis=-1)
    assert np.allclose(probs.sum(axis=-1), 1.0)
    assert (probs >= 0).all()

    # 5. Works at max context length.
    ids_full = rng.integers(0, cfg.vocab_size, size=(1, cfg.max_seq_len))
    assert gpt_forward(params, cfg, ids_full).shape == (1, cfg.max_seq_len, cfg.vocab_size)

    print("All tests passed.")
```

## Challenge 8 - 08_semantic_search_rag.py

Source: [08_semantic_search_rag.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/08_semantic_search_rag.py)

```python
"""Challenge 08 - Semantic Search + RAG Pipeline (Medium)

PROBLEM
-------
Build the retrieval core of a RAG system, end to end, with no external
services. Implement:

1. HashedNGramEmbedder - a deterministic mock embedder. Extract character
   n-grams (default n=3) from normalized text, hash each into one of `dim`
   buckets with a sign (the "hashing trick"), and L2-normalize the result.
   Same text must always produce the same unit vector.

       embed(text: str) -> np.ndarray            # shape (dim,), ||v|| == 1
       embed_batch(texts: list[str]) -> np.ndarray  # shape (len(texts), dim)

2. VectorIndex - cosine top-k retrieval over an in-memory corpus.

       add(docs: list[str]) -> None
       search(query: str, k: int = 3) -> list[tuple[int, float]]
           # [(doc_id, score), ...] sorted by score descending

3. build_prompt(query, docs) - assemble a grounded prompt with numbered
   citations [1], [2], ... so the model can cite sources.

4. recall_at_k(retrieved, relevant, k) - retrieval eval against a golden set:
   mean over queries of |top-k ∩ relevant| / |relevant|.

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- Knowing that cosine similarity over L2-normalized vectors is just a dot
  product, so search is a single matrix-vector multiply.
- Determinism awareness: Python's built-in hash() is salted per process
  (PYTHONHASHSEED), so a stable hash (crc32/md5) is required.
- top-k via argpartition (O(n)) before sorting only the k winners, rather
  than a full O(n log n) argsort. Brute force is fine to ~1M vectors; past
  that, say you'd move to an ANN index (HNSW, IVF-PQ) and measure the recall
  you trade for latency.
- Clean separation of embed / index / prompt / eval, which mirrors how real
  RAG stacks are tested (retrieval metrics independent of generation).
Common mistakes: normalizing after batching but not in embed(), recall@k
computed per-doc instead of per-query, prompts that dump documents with no
citation anchors, and dividing by zero when a query has no relevant docs.
Follow-ups: add MMR re-ranking for diversity; swap recall@k for MRR/nDCG;
add a keyword (BM25-ish) scorer and reciprocal-rank-fusion hybrid search;
rerank the top 50 with a cross-encoder; filter by metadata (tenant, ACL,
date) before or during the vector search, not after.
"""

import zlib

import numpy as np


class HashedNGramEmbedder:
    """Deterministic mock embedding: hashed character n-grams, L2-normalized."""

    def __init__(self, dim: int = 256, n: int = 3):
        self.dim = dim
        self.n = n

    def _ngrams(self, text: str) -> list[str]:
        text = " ".join(text.lower().split())  # normalize case + whitespace
        text = f" {text} "                     # mark word boundaries
        return [text[i:i + self.n] for i in range(max(len(text) - self.n + 1, 0))]

    def embed(self, text: str) -> np.ndarray:
        vec = np.zeros(self.dim)
        for gram in self._ngrams(text):
            h = zlib.crc32(gram.encode("utf-8"))   # stable across processes
            sign = 1.0 if (h >> 31) & 1 else -1.0  # signed hashing trick
            vec[h % self.dim] += sign
        norm = np.linalg.norm(vec)
        return vec / norm if norm > 0 else vec

    def embed_batch(self, texts: list[str]) -> np.ndarray:
        return np.stack([self.embed(t) for t in texts])


class VectorIndex:
    """In-memory cosine-similarity index."""

    def __init__(self, embedder: HashedNGramEmbedder):
        self.embedder = embedder
        self.docs: list[str] = []
        self._matrix: np.ndarray | None = None  # (n_docs, dim), rows unit-norm

    def add(self, docs: list[str]) -> None:
        self.docs.extend(docs)
        new = self.embedder.embed_batch(docs)
        self._matrix = new if self._matrix is None else np.vstack([self._matrix, new])

    def search(self, query: str, k: int = 3) -> list[tuple[int, float]]:
        if self._matrix is None:
            return []
        k = min(k, len(self.docs))
        scores = self._matrix @ self.embedder.embed(query)  # cosine == dot (unit norm)
        top = np.argpartition(-scores, k - 1)[:k]           # O(n) select, then sort k
        top = top[np.argsort(-scores[top])]
        return [(int(i), float(scores[i])) for i in top]


def build_prompt(query: str, docs: list[str]) -> str:
    sources = "\n".join(f"[{i}] {doc}" for i, doc in enumerate(docs, start=1))
    return (
        "Answer the question using ONLY the sources below. "
        "Cite sources inline like [1]. If the sources are insufficient, say so.\n\n"
        f"Sources:\n{sources}\n\n"
        f"Question: {query}\n"
        "Answer:"
    )


def recall_at_k(retrieved: list[list[int]], relevant: list[set[int]], k: int) -> float:
    """Mean over queries of |top-k retrieved ∩ relevant| / |relevant|."""
    if len(retrieved) != len(relevant):
        raise ValueError("retrieved and relevant must have one entry per query")
    scores = []
    for got, want in zip(retrieved, relevant):
        if not want:
            raise ValueError("each query needs at least one relevant doc")
        scores.append(len(set(got[:k]) & want) / len(want))
    return float(sum(scores) / len(scores))


CORPUS = [
    "Transformers use self-attention to weigh the relevance of every token to every other token.",
    "Photosynthesis converts sunlight, water, and carbon dioxide into glucose and oxygen.",
    "The token bucket algorithm enforces API rate limits by refilling tokens at a fixed rate.",
    "Retrieval-augmented generation grounds model answers in documents fetched at query time.",
    "Gradient descent updates model weights in the direction that reduces the loss.",
]


if __name__ == "__main__":
    embedder = HashedNGramEmbedder(dim=256, n=3)

    # 1. Embedder is deterministic, unit-norm, and case/whitespace-insensitive.
    v1, v2 = embedder.embed("hello world"), embedder.embed("hello world")
    assert np.array_equal(v1, v2)
    assert abs(np.linalg.norm(v1) - 1.0) < 1e-9
    assert np.allclose(embedder.embed("Hello   WORLD"), v1)
    assert not np.allclose(embedder.embed("goodbye moon"), v1)

    # 2. Known queries retrieve the right doc at rank 1.
    index = VectorIndex(embedder)
    index.add(CORPUS)
    results = index.search("how does self-attention work in transformers", k=3)
    assert results[0][0] == 0, f"expected doc 0 first, got {results}"
    assert results[0][1] > results[1][1]  # scores sorted descending
    assert index.search("what is retrieval augmented generation", k=2)[0][0] == 3
    assert index.search("rate limiting with token buckets", k=1)[0][0] == 2

    # 2b. argpartition top-k agrees with a brute-force full sort, and adding
    # docs in two batches is equivalent to adding them at once.
    q = "model weights and loss"
    brute = np.argsort(-(embedder.embed_batch(CORPUS) @ embedder.embed(q)))
    assert [i for i, _ in index.search(q, k=3)] == [int(i) for i in brute[:3]]
    split_index = VectorIndex(embedder)
    split_index.add(CORPUS[:2])
    split_index.add(CORPUS[2:])
    assert split_index.search(q, k=5) == index.search(q, k=5)
    assert VectorIndex(embedder).search(q) == []  # empty index

    # 3. Prompt assembly carries numbered citations and the query.
    top_docs = [CORPUS[i] for i, _ in results[:2]]
    prompt = build_prompt("How does attention work?", top_docs)
    assert "[1] " + CORPUS[0] in prompt
    assert "[2]" in prompt and "How does attention work?" in prompt

    # 4. recall@k against hand-computed values.
    retrieved = [[0, 2, 1], [3, 1, 0]]
    relevant = [{0}, {1, 4}]
    assert recall_at_k(retrieved, relevant, k=2) == (1.0 + 0.5) / 2   # 0.75
    assert recall_at_k(retrieved, relevant, k=1) == (1.0 + 0.0) / 2   # 0.5
    assert recall_at_k([[1], [1]], [{1}, {1}], k=1) == 1.0

    # 5. End-to-end eval on the live index: golden set is fully recovered.
    golden = {"self-attention in transformers": {0},
              "grounding answers with retrieval": {3},
              "api rate limiting": {2}}
    got = [[i for i, _ in index.search(q, k=2)] for q in golden]
    assert recall_at_k(got, list(golden.values()), k=2) == 1.0

    print("All tests passed.")
```

## Challenge 9 - 09_text_chunking.py

Source: [09_text_chunking.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/09_text_chunking.py)

```python
"""Challenge 09 - Text Chunking Strategies (Easy)

PROBLEM
-------
Implement four chunkers used in RAG ingestion pipelines:

    chunk_fixed(text, size) -> list[str]
        Non-overlapping fixed-size chunks. Concatenating the chunks must
        reconstruct the original text exactly.

    chunk_sliding(text, size, overlap) -> list[str]
        Sliding window: each chunk is at most `size` chars and consecutive
        chunks share exactly `overlap` chars (step = size - overlap).
        Every character of the text must be covered. overlap < size required.

    chunk_sentences(text, max_size) -> list[str]
        Split into sentences (on ., !, ? followed by whitespace), then greedily
        pack whole sentences into chunks of at most `max_size` chars. A single
        sentence longer than max_size is hard-split so the invariant holds.

    chunk_recursive(text, max_size, separators=("\n\n", "\n", ". ", "")) -> list[str]
        Recursive splitter (LangChain-style): try the coarsest separator first;
        pieces still over max_size fall through to finer separators, ending
        with a raw character split. Separators stay attached to the preceding
        piece so that "".join(chunks) == text.

All chunkers must return only non-empty chunks and respect their size bound.

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- Treating chunker properties as invariants (coverage, max size, overlap)
  and testing the invariants rather than hard-coding expected chunk lists.
- Correct sliding-window arithmetic: step = size - overlap, and the guard
  overlap < size (step <= 0 loops forever - a classic bug).
- In the recursive splitter, keeping separators attached so no characters are
  silently dropped; naive str.split() loses them and corrupts offsets.
- Knowing WHY each strategy exists: fixed is simple but cuts mid-sentence;
  overlap protects boundary context at the cost of index bloat (size 512 /
  overlap 128 stores ~1.33x the text); sentence/recursive respect semantics.
Common mistakes: dropping the tail chunk, empty-string chunks, off-by-one at
the last window, and recursion that never terminates on separator-free text.
Follow-ups: return (chunk, start_offset) pairs for citation highlighting;
token-based sizes with a real tokenizer (embedding models cap input in
tokens, not characters); semantic chunking via embedding similarity between
adjacent sentences; contextual chunk headers (prepend the document title or
an LLM-written one-line summary of where the chunk sits before embedding);
small-to-big retrieval (match on small chunks, return the parent section).
"""

import re


def chunk_fixed(text: str, size: int) -> list[str]:
    if size <= 0:
        raise ValueError("size must be positive")
    return [text[i:i + size] for i in range(0, len(text), size)]


def chunk_sliding(text: str, size: int, overlap: int) -> list[str]:
    if not 0 <= overlap < size:
        raise ValueError("require 0 <= overlap < size")
    if not text:
        return []
    step = size - overlap
    chunks = []
    for start in range(0, len(text), step):
        chunks.append(text[start:start + size])
        if start + size >= len(text):  # this window reached the end
            break
    return chunks


_SENTENCE_END = re.compile(r"(?<=[.!?])\s+")


def split_sentences(text: str) -> list[str]:
    return [s for s in _SENTENCE_END.split(text) if s]


def chunk_sentences(text: str, max_size: int) -> list[str]:
    if max_size <= 0:
        raise ValueError("max_size must be positive")
    chunks: list[str] = []
    buf = ""
    for sent in split_sentences(text):
        if len(sent) > max_size:            # oversized sentence: flush + hard split
            if buf:
                chunks.append(buf)
                buf = ""
            chunks.extend(chunk_fixed(sent, max_size))
            continue
        candidate = f"{buf} {sent}" if buf else sent
        if len(candidate) <= max_size:
            buf = candidate
        else:
            chunks.append(buf)
            buf = sent
    if buf:
        chunks.append(buf)
    return chunks


def _split_keep_sep(text: str, sep: str) -> list[str]:
    """Split on sep, keeping sep attached to the preceding piece."""
    parts = text.split(sep)
    return [p + sep for p in parts[:-1]] + ([parts[-1]] if parts[-1] else [])


def chunk_recursive(text: str, max_size: int,
                    separators: tuple[str, ...] = ("\n\n", "\n", ". ", "")) -> list[str]:
    if max_size <= 0:
        raise ValueError("max_size must be positive")
    if len(text) <= max_size:
        return [text] if text else []
    sep, rest = separators[0], separators[1:]
    if sep == "":                            # base case: raw character split
        return chunk_fixed(text, max_size)
    if sep not in text:
        return chunk_recursive(text, max_size, rest)

    chunks: list[str] = []
    buf = ""
    for part in _split_keep_sep(text, sep):
        if len(buf) + len(part) <= max_size:
            buf += part                      # greedy merge of small pieces
        else:
            if buf:
                chunks.append(buf)
            if len(part) > max_size:         # still too big: finer separator
                chunks.extend(chunk_recursive(part, max_size, rest))
                buf = ""
            else:
                buf = part
    if buf:
        chunks.append(buf)
    return chunks


if __name__ == "__main__":
    text = (
        "Retrieval quality gates RAG quality. Chunking is the first lever.\n\n"
        "Fixed windows are simple but cut sentences in half. Overlap keeps "
        "boundary context. Sentence packing respects meaning!\n"
        "Recursive splitting tries paragraphs, then lines, then sentences. "
        "Does it terminate? Yes, the character fallback guarantees it."
    )

    # 1. Fixed: exact coverage, max size respected, no empty chunks.
    for size in (7, 50, 1000):
        chunks = chunk_fixed(text, size)
        assert "".join(chunks) == text
        assert all(0 < len(c) <= size for c in chunks)

    # 2. Sliding: full coverage, size bound, exact overlap between neighbours.
    size, overlap = 40, 10
    chunks = chunk_sliding(text, size, overlap)
    step = size - overlap
    covered = set()
    for i, c in enumerate(chunks):
        assert len(c) <= size
        covered.update(range(i * step, i * step + len(c)))
    assert covered == set(range(len(text))), "sliding chunks must cover every char"
    for a, b in zip(chunks, chunks[1:]):
        assert len(a) == size, "only the final chunk may be short"
        assert a[-overlap:] == b[:overlap], "adjacent chunks must share `overlap` chars"
    assert chunk_sliding("", 10, 3) == []
    try:
        chunk_sliding(text, 10, 10)
        assert False, "overlap == size must raise"
    except ValueError:
        pass

    # 3. Sentences: size bound; every fitting sentence lands WHOLE in a single
    # chunk (never split across two), and sentence order is preserved.
    max_size = 80
    schunks = chunk_sentences(text, max_size)
    assert all(0 < len(c) <= max_size for c in schunks)
    homes = []
    for sent in split_sentences(text):
        if len(sent) <= max_size:
            hits = [i for i, c in enumerate(schunks) if sent in c]
            assert hits, f"sentence split across chunks: {sent!r}"
            homes.append(hits[0])
    assert homes == sorted(homes), "sentence order must be preserved"
    long_sent = "x" * 205
    assert chunk_sentences(long_sent, 100) == ["x" * 100, "x" * 100, "x" * 5]

    # 4. Recursive: lossless (separators kept), size bound, prefers coarse cuts.
    for max_size in (30, 60, 120):
        rchunks = chunk_recursive(text, max_size)
        assert "".join(rchunks) == text, "recursive chunking must be lossless"
        assert all(0 < len(c) <= max_size for c in rchunks)
    para_chunks = chunk_recursive(text, 200)
    assert para_chunks[0].endswith("\n\n"), "should split at paragraph boundary first"
    assert chunk_recursive("abcdefgh", 3) == ["abc", "def", "gh"]  # char fallback
    assert chunk_recursive("", 10) == []

    print("All tests passed.")
```

## Challenge 10 - 10_agent_loop.py

Source: [10_agent_loop.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/10_agent_loop.py)

```python
"""Challenge 10 - Minimal Agent Loop with Tool Use (Medium)

PROBLEM
-------
Implement the core loop of a tool-using agent, with the LLM mocked out so the
loop's control flow can be tested deterministically.

Model protocol - the "LLM" is any callable `llm(history) -> dict` returning:
    {"tool": "<name>", "args": {...}}   # tool call request
    {"final": "<text>"}                 # finished, return this answer

Implement:

    run_agent(llm, tools, task, max_iterations=8) -> AgentResult
        - history starts as [{"role": "user", "content": task}]
        - each model action is appended as {"role": "assistant", "content": action}
        - tool output (or an error string) is appended as
          {"role": "tool", "content": <observation>} and the loop continues
        - unknown tool or a tool raising -> feed the error text back to the
          model as the observation; do NOT crash the loop
        - stop when the model returns "final", or after max_iterations model
          calls (AgentResult.stopped_at_limit = True, output = None)

Tools to provide:
    calculator(expression) - safe arithmetic via the `ast` module (no eval()!)
    convert(value, from_unit, to_unit) - km/m/mi and kg/lb via base units
    lookup(key) - small in-memory fact table

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- The agent loop is just: model -> action -> execute -> observe -> repeat.
  Everything else (planning, reflection) layers on top of this skeleton.
- Errors are observations, not exceptions: feeding "unknown tool" back lets
  the model self-correct - exactly how production agents recover.
- A safe calculator: walking the AST whitelist (constants, + - * / ** %),
  never eval()/exec() on model output. Safe means bounded cost too: with
  Python ints, "9 ** 9 ** 9" builds a number with hundreds of millions of
  digits and hangs the worker, so evaluate in floats (overflow raises
  immediately) or cap exponents.
- Injecting `llm` and the tool registry makes the loop unit-testable
  without network calls.
Common mistakes: eval() on model-generated strings; no iteration cap
(runaway loops burn tokens/money); swallowing tool errors instead of
returning them to the model; mutating a shared history list across runs.
Follow-ups: parallel tool calls in one turn, with call ids so each result
maps back to its request (how native tool-calling APIs pair them); token
and wall-clock budgets in addition to iteration caps; detecting a stuck
loop (same tool, same args, repeated); JSON Schema tool definitions with
argument validation before execution (the shape MCP tools and
function-calling APIs share); human approval gates for side-effecting
tools; persisting history for resumability.
"""

import ast
import operator
import time
from dataclasses import dataclass, field
from typing import Any, Callable


# --------------------------------------------------------------------------- tools

_ALLOWED_BINOPS: dict[type, Callable] = {
    ast.Add: operator.add, ast.Sub: operator.sub, ast.Mult: operator.mul,
    ast.Div: operator.truediv, ast.Pow: operator.pow, ast.Mod: operator.mod,
}
_ALLOWED_UNARY: dict[type, Callable] = {ast.USub: operator.neg, ast.UAdd: operator.pos}


def calculator(expression: str) -> float:
    """Safely evaluate an arithmetic expression by walking its AST."""
    def ev(node: ast.AST) -> float:
        if isinstance(node, ast.Expression):
            return ev(node.body)
        if (isinstance(node, ast.Constant) and isinstance(node.value, (int, float))
                and not isinstance(node.value, bool)):
            # floats, not ints: 9**9**9 raises OverflowError at once instead
            # of spending minutes building a giant integer
            return float(node.value)
        if isinstance(node, ast.BinOp) and type(node.op) in _ALLOWED_BINOPS:
            return _ALLOWED_BINOPS[type(node.op)](ev(node.left), ev(node.right))
        if isinstance(node, ast.UnaryOp) and type(node.op) in _ALLOWED_UNARY:
            return _ALLOWED_UNARY[type(node.op)](ev(node.operand))
        raise ValueError(f"disallowed syntax: {type(node).__name__}")
    return float(ev(ast.parse(expression, mode="eval")))


# unit -> (dimension, factor to base unit)
_UNITS = {"m": ("length", 1.0), "km": ("length", 1000.0), "mi": ("length", 1609.344),
          "kg": ("mass", 1.0), "lb": ("mass", 0.45359237)}


def convert(value: float, from_unit: str, to_unit: str) -> float:
    if from_unit not in _UNITS or to_unit not in _UNITS:
        raise ValueError(f"unknown unit; supported: {sorted(_UNITS)}")
    (dim_f, f), (dim_t, t) = _UNITS[from_unit], _UNITS[to_unit]
    if dim_f != dim_t:
        raise ValueError(f"cannot convert {dim_f} to {dim_t}")
    return value * f / t


_FACTS = {"speed_of_light_kmps": 299792.458, "boiling_point_c": 100,
          "marathon_km": 42.195}


def lookup(key: str) -> Any:
    if key not in _FACTS:
        raise KeyError(f"no fact for {key!r}; known keys: {sorted(_FACTS)}")
    return _FACTS[key]


TOOLS: dict[str, Callable] = {"calculator": calculator, "convert": convert, "lookup": lookup}


# --------------------------------------------------------------------------- loop

@dataclass
class AgentResult:
    output: str | None
    history: list[dict]
    stopped_at_limit: bool = False


class MockLLM:
    """Plays back a scripted list of actions; records every history it saw."""

    def __init__(self, script: list[dict]):
        self.script = list(script)
        self.seen_histories: list[list[dict]] = []

    def __call__(self, history: list[dict]) -> dict:
        self.seen_histories.append([dict(m) for m in history])
        if not self.script:
            raise RuntimeError("MockLLM script exhausted")
        return self.script.pop(0)


def run_agent(llm: Callable[[list[dict]], dict], tools: dict[str, Callable],
              task: str, max_iterations: int = 8) -> AgentResult:
    history: list[dict] = [{"role": "user", "content": task}]
    for _ in range(max_iterations):
        action = llm(history)
        history.append({"role": "assistant", "content": action})

        if "final" in action:
            return AgentResult(output=action["final"], history=history)

        name = action.get("tool")
        if name not in tools:
            observation = f"Error: unknown tool {name!r}. Available tools: {sorted(tools)}"
        else:
            try:
                observation = repr(tools[name](**action.get("args", {})))
            except Exception as e:  # tool failure is an observation, not a crash
                observation = f"Error: {type(e).__name__}: {e}"
        history.append({"role": "tool", "content": observation})

    return AgentResult(output=None, history=history, stopped_at_limit=True)


if __name__ == "__main__":
    # 1. Scripted multi-step task: compute, convert, answer.
    llm = MockLLM([
        {"tool": "calculator", "args": {"expression": "(3 + 4) * 2"}},
        {"tool": "convert", "args": {"value": 14.0, "from_unit": "km", "to_unit": "mi"}},
        {"final": "That distance is about 8.70 miles."},
    ])
    result = run_agent(llm, TOOLS, "How many miles is (3+4)*2 km?")
    assert result.output == "That distance is about 8.70 miles."
    assert not result.stopped_at_limit
    tool_msgs = [m for m in result.history if m["role"] == "tool"]
    assert tool_msgs[0]["content"] == "14.0"
    assert tool_msgs[1]["content"].startswith("8.699")
    # The model saw the calculator result before its second action.
    assert any(m["role"] == "tool" for m in llm.seen_histories[1])

    # 2. Unknown tool: error is fed back, model corrects itself and recovers.
    llm = MockLLM([
        {"tool": "calculater", "args": {"expression": "6 * 7"}},   # typo'd tool
        {"tool": "calculator", "args": {"expression": "6 * 7"}},
        {"final": "42"},
    ])
    result = run_agent(llm, TOOLS, "What is 6*7?")
    assert result.output == "42"
    errors = [m for m in result.history if m["role"] == "tool"
              and m["content"].startswith("Error: unknown tool")]
    assert len(errors) == 1 and "calculator" in errors[0]["content"]

    # 3. Tool raising an exception is also recoverable.
    llm = MockLLM([
        {"tool": "lookup", "args": {"key": "speed_of_sound"}},     # missing key
        {"tool": "lookup", "args": {"key": "marathon_km"}},
        {"final": "42.195 km"},
    ])
    result = run_agent(llm, TOOLS, "How long is a marathon?")
    assert result.output == "42.195 km"
    assert any("KeyError" in m["content"] for m in result.history if m["role"] == "tool")

    # 4. Loop terminates at max_iterations when the model never finishes.
    llm = MockLLM([{"tool": "calculator", "args": {"expression": "1 + 1"}}] * 10)
    result = run_agent(llm, TOOLS, "Loop forever", max_iterations=3)
    assert result.stopped_at_limit and result.output is None
    assert sum(1 for m in result.history if m["role"] == "assistant") == 3

    # 5. Calculator refuses non-arithmetic payloads.
    for evil in ("__import__('os').system('rm -rf /')", "open('x')", "[1]*9**9"):
        try:
            calculator(evil)
            assert False, f"should have rejected: {evil}"
        except (ValueError, SyntaxError):
            pass
    assert calculator("-(2 ** 3) % 5") == 2.0
    for bad in ("True + 1", "'a' * 3"):
        try:
            calculator(bad)
            assert False, f"should have rejected: {bad}"
        except ValueError:
            pass

    # 6. Calculator cost is bounded: a power tower fails fast, not hangs, and
    # the failure reaches the model as an observation.
    t_start = time.perf_counter()
    try:
        calculator("9 ** 9 ** 9")
        assert False, "power tower should overflow"
    except OverflowError:
        pass
    assert time.perf_counter() - t_start < 1.0
    llm = MockLLM([{"tool": "calculator", "args": {"expression": "9 ** 9 ** 9"}},
                   {"final": "too large"}])
    result = run_agent(llm, TOOLS, "Compute 9^9^9")
    assert result.output == "too large"
    assert "OverflowError" in result.history[2]["content"]

    print("All tests passed.")
```

## Challenge 11 - 11_rate_limiter_and_retry.py

Source: [11_rate_limiter_and_retry.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/11_rate_limiter_and_retry.py)

```python
"""Challenge 11 - Token-Bucket Rate Limiter + Retry with Backoff (Medium)

PROBLEM
-------
LLM APIs throttle you (HTTP 429). Implement the two client-side primitives
every production caller needs, designed for deterministic testing:

1. TokenBucket(capacity, refill_rate, clock=time.monotonic)
     - starts full; refills continuously at `refill_rate` tokens/second,
       capped at `capacity`
     - try_acquire(tokens=1) -> bool          (non-blocking)
     - time_until_available(tokens=1) -> float seconds
     - both raise ValueError if tokens > capacity: no wait can satisfy it
     - `clock` is injectable so tests can use fake time.

2. RateLimitError(retry_after: float | None = None) - exception carrying the
   server's optional Retry-After hint.

3. retry(max_attempts=5, base_delay=1.0, max_delay=30.0,
         retryable=(RateLimitError,), sleep=time.sleep, rng=random.random)
     - decorator implementing exponential backoff with FULL jitter:
           delay = rng() * min(max_delay, base_delay * 2**attempt)
     - if the caught exception has retry_after set, wait at least that long
     - re-raise the last exception after max_attempts failures
     - `sleep` and `rng` are injectable for tests.

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- Lazy refill (compute elapsed * rate on access) instead of a background
  thread - simpler, exact, and trivially testable.
- Why FULL jitter: deterministic exponential backoff synchronizes retries of
  many clients into thundering-herd waves; sampling uniformly in [0, cap]
  decorrelates them (the classic AWS Architecture Blog result).
- Honouring Retry-After: the server knows its window, and retrying inside it
  burns attempts on guaranteed 429s, so take max(hint, jittered delay). Real
  headers may carry seconds or an HTTP-date; parse both.
- LLM limits are usually two buckets, requests per minute AND tokens per
  minute. try_acquire(tokens=n) exists so one bucket can be charged the
  request's estimated prompt plus max output tokens, not just 1 per call.
- Dependency injection of clock/sleep/rng - the difference between a test
  suite that runs in milliseconds and one that actually sleeps.
Common mistakes: sleeping before the FIRST attempt; off-by-one so the code
sleeps after the final failure; int token counts that leak fractional refill;
jitter as +/- 10% of a fixed delay (barely decorrelates); no max_delay cap,
so with a 1 s base the 13th retry may wait over an hour (cap 2**12 s);
a request larger than `capacity`, which no amount of waiting can satisfy and
which must fail fast rather than loop on 429s;
retrying non-idempotent side effects (a tool call that already fired) as if
they were reads.
Follow-ups: make the bucket thread-safe; add an async variant; distributed
limiting across processes (Redis + Lua); a retry budget or circuit breaker so
a sustained outage does not multiply load by max_attempts; read the
provider's remaining-requests and remaining-tokens response headers (names
vary by provider) to throttle proactively instead of reactively.
"""

import functools
import random
import time
from typing import Callable


class RateLimitError(Exception):
    """Client-visible 429. May carry the server's Retry-After hint (seconds)."""

    def __init__(self, message: str = "rate limited", retry_after: float | None = None):
        super().__init__(message)
        self.retry_after = retry_after


class TokenBucket:
    def __init__(self, capacity: float, refill_rate: float,
                 clock: Callable[[], float] = time.monotonic):
        if capacity <= 0 or refill_rate <= 0:
            raise ValueError("capacity and refill_rate must be positive")
        self.capacity = float(capacity)
        self.refill_rate = float(refill_rate)
        self.clock = clock
        self._tokens = float(capacity)  # start full: allows an initial burst
        self._last = clock()

    def _refill(self) -> None:
        now = self.clock()
        self._tokens = min(self.capacity, self._tokens + (now - self._last) * self.refill_rate)
        self._last = now

    def _check(self, tokens: float) -> None:
        if tokens > self.capacity:
            raise ValueError(f"{tokens} tokens can never fit a bucket of {self.capacity}")

    def try_acquire(self, tokens: float = 1.0) -> bool:
        self._check(tokens)
        self._refill()
        if self._tokens >= tokens:
            self._tokens -= tokens
            return True
        return False

    def time_until_available(self, tokens: float = 1.0) -> float:
        self._check(tokens)
        self._refill()
        return max(0.0, (tokens - self._tokens) / self.refill_rate)


def retry(max_attempts: int = 5, base_delay: float = 1.0, max_delay: float = 30.0,
          retryable: tuple[type[Exception], ...] = (RateLimitError,),
          sleep: Callable[[float], None] = time.sleep,
          rng: Callable[[], float] = random.random):
    """Exponential backoff with full jitter; honours exc.retry_after if present."""
    if max_attempts < 1:
        raise ValueError("max_attempts must be >= 1")

    def decorator(fn: Callable) -> Callable:
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return fn(*args, **kwargs)
                except retryable as exc:
                    if attempt == max_attempts - 1:
                        raise  # exhausted: surface the last error
                    cap = min(max_delay, base_delay * (2 ** attempt))
                    delay = rng() * cap  # full jitter: uniform in [0, cap]
                    hint = getattr(exc, "retry_after", None)
                    if hint is not None:
                        delay = max(delay, hint)
                    sleep(delay)
        return wrapper
    return decorator


class FakeClock:
    """Deterministic monotonic clock for tests."""

    def __init__(self, start: float = 0.0):
        self.t = start

    def __call__(self) -> float:
        return self.t

    def advance(self, dt: float) -> None:
        self.t += dt


if __name__ == "__main__":
    # 1. Bucket allows an initial burst, then throttles until refill.
    clock = FakeClock()
    bucket = TokenBucket(capacity=5, refill_rate=1.0, clock=clock)
    assert all(bucket.try_acquire() for _ in range(5)), "burst up to capacity"
    assert not bucket.try_acquire(), "6th immediate request must be rejected"
    assert abs(bucket.time_until_available() - 1.0) < 1e-9
    clock.advance(2.0)                       # refills 2 tokens
    assert bucket.try_acquire() and bucket.try_acquire()
    assert not bucket.try_acquire()
    clock.advance(100.0)                     # refill is capped at capacity
    assert sum(bucket.try_acquire() for _ in range(10)) == 5

    # 2. Retry succeeds after N simulated 429s; sleeps recorded, no real time.
    sleeps: list[float] = []
    attempts = {"n": 0}

    @retry(max_attempts=5, base_delay=1.0, max_delay=30.0,
           sleep=sleeps.append, rng=lambda: 0.5)
    def flaky() -> str:
        attempts["n"] += 1
        if attempts["n"] <= 3:
            raise RateLimitError()
        return "ok"

    assert flaky() == "ok"
    assert attempts["n"] == 4
    assert sleeps == [0.5, 1.0, 2.0]         # rng=0.5 -> half of caps 1, 2, 4

    # 3. Full jitter stays within [0, min(max_delay, base * 2**attempt)].
    sleeps.clear()
    r = random.Random(1234)
    always_429 = retry(max_attempts=6, base_delay=1.0, max_delay=4.0,
                       sleep=sleeps.append, rng=r.random)(
        lambda: (_ for _ in ()).throw(RateLimitError()))
    try:
        always_429()
        assert False, "must raise after exhausting attempts"
    except RateLimitError:
        pass
    assert len(sleeps) == 5, "no sleep after the final attempt"
    for attempt, d in enumerate(sleeps):
        assert 0.0 <= d <= min(4.0, 2.0 ** attempt)

    # 4. Retry-After hint is honoured as a floor on the delay.
    sleeps.clear()
    calls = {"n": 0}

    @retry(max_attempts=3, base_delay=1.0, sleep=sleeps.append, rng=lambda: 0.0)
    def hinted() -> str:
        calls["n"] += 1
        if calls["n"] == 1:
            raise RateLimitError(retry_after=7.5)
        return "ok"

    assert hinted() == "ok"
    assert sleeps == [7.5], "jitter said 0.0 but server hint must win"

    # 5. Integration: retry drives fake time forward until the bucket refills.
    clock = FakeClock()
    bucket = TokenBucket(capacity=1, refill_rate=0.5, clock=clock)  # 1 token / 2s

    def guarded_api() -> str:
        if not bucket.try_acquire():
            raise RateLimitError(retry_after=bucket.time_until_available())
        return "response"

    call = retry(max_attempts=4, base_delay=0.1, sleep=clock.advance,
                 rng=lambda: 0.0)(guarded_api)
    assert call() == "response"              # consumes the only token at t=0
    assert call() == "response"              # 429 -> waits retry_after -> succeeds
    assert abs(clock.t - 2.0) < 1e-9

    # 6. Non-retryable exceptions propagate immediately: one call, no sleep.
    sleeps.clear()
    boom_calls = {"n": 0}

    @retry(max_attempts=5, sleep=sleeps.append)
    def boom() -> None:
        boom_calls["n"] += 1
        raise KeyError("nope")

    try:
        boom()
        assert False, "KeyError must propagate"
    except KeyError:
        pass
    assert boom_calls["n"] == 1 and sleeps == [], "non-retryable must not retry"

    # 7. Fractional refill is kept, and a weighted acquire (TPM-style) waits for
    #    exactly the missing tokens.
    clock = FakeClock()
    tpm = TokenBucket(capacity=1000, refill_rate=10.0, clock=clock)
    assert tpm.try_acquire(900) and not tpm.try_acquire(150)
    assert abs(tpm.time_until_available(150) - 5.0) < 1e-9   # 50 short at 10/s
    clock.advance(0.25)                                       # 2.5 tokens, not 2
    assert abs(tpm.time_until_available(150) - 4.75) < 1e-9

    # 8. A request bigger than the bucket fails fast instead of waiting forever.
    for oversized in (tpm.try_acquire, tpm.time_until_available):
        try:
            oversized(1001)
            assert False, "tokens > capacity must be rejected"
        except ValueError:
            pass

    print("All tests passed.")
```

## Challenge 12 - 12_eval_metrics.py

Source: [12_eval_metrics.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/12_eval_metrics.py)

```python
"""Challenge 12 - Eval Metrics: pass@k, QA F1, Model-Graded Harness (Medium)

PROBLEM
-------
Implement three evaluation building blocks:

1. pass_at_k(n, c, k) -> float
   Unbiased estimator of pass@k for code generation (Chen et al., 2021,
   "Evaluating Large Language Models Trained on Code"): given n samples of
   which c passed, estimate P(at least one of k random samples passes):
       pass@k = 1 - C(n-c, k) / C(n, k)
   Compute it in the numerically stable product form
       1 - prod_{i=n-c+1..n} (1 - k/i)
   never materializing huge binomial coefficients.

2. SQuAD-style QA metrics:
       normalize_answer(s) - lowercase, strip punctuation, drop articles
                              (a/an/the), collapse whitespace
       exact_match(pred, gold) -> float   (0.0 or 1.0, on normalized text)
       token_f1(pred, gold) -> float      (multiset token overlap F1;
                              if either normalized side is empty, EM instead)

3. A minimal model-graded (LLM-as-judge) pairwise harness:
       pairwise_eval(judge, examples, rubric) -> EvalReport
   - judge is an injected callable: judge(prompt: str) -> str
   - for each example, build a judge prompt from the rubric and BOTH answer
     orders (position swap), parse the two verdicts, and score:
     consistent winner -> win; both TIE -> tie; disagreement -> inconsistent
   - report wins_a, wins_b, ties, inconsistent, and win_rate_a
     (ties and inconsistent count 0.5).

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- WHY the alternatives are worse. Drawing exactly k samples and checking for
  a pass is unbiased but high-variance and wastes the other n - k samples.
  The plug-in 1 - (1 - c/n)**k uses all n but is biased: it systematically
  UNDERESTIMATES pass@k (Chen et al., appendix A). The combinatorial form is
  unbiased and uses every sample.
- Numerical maturity: C(200, 100) ~ 9e58 still fits in float64, but
  C(2000, 1000) ~ 2e600 overflows it (float64 max ~1.8e308), so a
  numpy/scipy.special.comb version returns inf / inf = nan. Python's exact
  ints hide the problem in tests; the product form never leaves [0, 1].
- Knowing the official SQuAD normalization (lowercase, strip punctuation,
  drop articles, collapse whitespace) by heart. A homegrown F1 that skips a
  step scores differently from the official script, so its numbers cannot be
  compared with published baselines.
- Position bias is the best-documented failure mode of pairwise LLM judges;
  swapping answer order and requiring agreement is the standard mitigation.
  Verbosity bias and self-preference (a judge favouring its own model
  family) need separate controls.
Common mistakes: pass@k returning >1 or negative for edge cases (c=0, c=n,
n-c<k); F1 using set intersection instead of multiset (double-counted tokens);
judge harness trusting a single ordering; parsing free-text judge output
with strict equality (tolerant matching helps, a schema-constrained verdict
field removes the problem); silently scoring an unparseable verdict as a tie
or a loss instead of surfacing it.
Follow-ups: confidence intervals on pass@k via bootstrap over tasks;
length-bias controls for judges; Bradley-Terry (rather than online Elo)
aggregation across many model pairs, which is order-independent; agreement
metrics (Cohen's kappa) between judge and humans.
"""

import math
import re
import string
from collections import Counter
from dataclasses import dataclass
from typing import Callable

# ------------------------------------------------------------------ pass@k


def pass_at_k(n: int, c: int, k: int) -> float:
    """Unbiased pass@k estimate from n samples with c successes."""
    if not 0 <= c <= n or not 1 <= k <= n:
        raise ValueError("require 0 <= c <= n and 1 <= k <= n")
    if n - c < k:
        return 1.0  # every size-k draw must contain a passing sample
    prob_all_fail = 1.0
    for i in range(n - c + 1, n + 1):  # stable: product of factors in (0, 1)
        prob_all_fail *= 1.0 - k / i
    return 1.0 - prob_all_fail


# ------------------------------------------------------------------ QA metrics

_ARTICLES = re.compile(r"\b(a|an|the)\b")
_PUNCT = set(string.punctuation)


def normalize_answer(s: str) -> str:
    s = s.lower()
    s = "".join(ch for ch in s if ch not in _PUNCT)
    s = _ARTICLES.sub(" ", s)
    return " ".join(s.split())


def exact_match(pred: str, gold: str) -> float:
    return float(normalize_answer(pred) == normalize_answer(gold))


def token_f1(pred: str, gold: str) -> float:
    p_tokens = normalize_answer(pred).split()
    g_tokens = normalize_answer(gold).split()
    if not p_tokens or not g_tokens:
        return float(p_tokens == g_tokens)  # SQuAD convention for empty sides
    overlap = sum((Counter(p_tokens) & Counter(g_tokens)).values())  # multiset
    if overlap == 0:
        return 0.0
    precision = overlap / len(p_tokens)
    recall = overlap / len(g_tokens)
    return 2 * precision * recall / (precision + recall)


# ------------------------------------------------------------------ judge harness

JUDGE_TEMPLATE = """You are an impartial grader. Rubric: {rubric}

Question: {question}

FIRST answer: {first}

SECOND answer: {second}

Which answer better satisfies the rubric? Reply with exactly one word:
FIRST, SECOND, or TIE."""


@dataclass
class Example:
    question: str
    answer_a: str
    answer_b: str


@dataclass
class EvalReport:
    wins_a: int
    wins_b: int
    ties: int
    inconsistent: int
    verdicts: list[str]

    @property
    def win_rate_a(self) -> float:
        n = len(self.verdicts)
        return (self.wins_a + 0.5 * (self.ties + self.inconsistent)) / n if n else 0.0


def _parse_verdict(raw: str) -> str:
    word = raw.strip().upper().split()[0].strip(".,!") if raw.strip() else ""
    if word in ("FIRST", "SECOND", "TIE"):
        return word.lower()
    raise ValueError(f"unparseable judge output: {raw!r}")


def pairwise_eval(judge: Callable[[str], str], examples: list[Example],
                  rubric: str) -> EvalReport:
    wins_a = wins_b = ties = inconsistent = 0
    verdicts: list[str] = []
    for ex in examples:
        # Run both orderings to control for position bias.
        v_ab = _parse_verdict(judge(JUDGE_TEMPLATE.format(
            rubric=rubric, question=ex.question, first=ex.answer_a, second=ex.answer_b)))
        v_ba = _parse_verdict(judge(JUDGE_TEMPLATE.format(
            rubric=rubric, question=ex.question, first=ex.answer_b, second=ex.answer_a)))
        pick_1 = {"first": "A", "second": "B", "tie": "tie"}[v_ab]
        pick_2 = {"first": "B", "second": "A", "tie": "tie"}[v_ba]  # swapped order
        if pick_1 == pick_2 == "A":
            wins_a += 1; verdicts.append("A")
        elif pick_1 == pick_2 == "B":
            wins_b += 1; verdicts.append("B")
        elif pick_1 == pick_2 == "tie":
            ties += 1; verdicts.append("tie")
        else:  # orderings disagree -> judge is position-sensitive here
            inconsistent += 1; verdicts.append("inconsistent")
    return EvalReport(wins_a, wins_b, ties, inconsistent, verdicts)


if __name__ == "__main__":
    # 1. pass@k against hand-computed values.
    assert abs(pass_at_k(5, 2, 2) - 0.7) < 1e-12          # 1 - C(3,2)/C(5,2) = 7/10
    assert pass_at_k(10, 0, 5) == 0.0
    assert pass_at_k(10, 10, 1) == 1.0
    assert pass_at_k(5, 4, 2) == 1.0                       # n-c=1 < k=2
    assert abs(pass_at_k(4, 1, 1) - 0.25) < 1e-12
    for n, c, k in [(20, 7, 5), (100, 13, 10), (50, 50, 25), (30, 1, 30)]:
        exact = 1.0 - math.comb(n - c, k) / math.comb(n, k)
        assert abs(pass_at_k(n, c, k) - exact) < 1e-12     # matches comb form
    # Stable at scale: matches the exact big-int ratio where float64 comb overflows.
    for n, c, k in [(2000, 3, 100), (2000, 10, 1000)]:
        exact = 1.0 - math.comb(n - c, k) / math.comb(n, k)   # Python ints, exact
        assert abs(pass_at_k(n, c, k) - exact) < 1e-12
    try:
        float(math.comb(2000, 1000))
        assert False, "C(2000, 1000) should not fit in float64"
    except OverflowError:
        pass
    # The plug-in estimator 1 - (1 - c/n)**k is biased low; the unbiased one is not.
    assert 1.0 - (1.0 - 2 / 5) ** 2 < pass_at_k(5, 2, 2)  # 0.64 < 0.70
    try:
        pass_at_k(5, 6, 1); assert False
    except ValueError:
        pass

    # 2. EM + F1 edge cases.
    assert exact_match("The Eiffel Tower.", "eiffel tower") == 1.0  # articles/punct
    assert exact_match("Paris", "London") == 0.0
    assert token_f1("same answer", "same answer") == 1.0
    assert token_f1("", "nonempty") == 0.0
    assert token_f1("nonempty", "") == 0.0
    assert token_f1("", "") == 1.0
    assert token_f1("the a an", "") == 1.0                 # normalizes to empty
    assert abs(token_f1("The cat sat", "cat sat down") - 0.8) < 1e-12
    assert token_f1("completely wrong", "right answer") == 0.0
    assert abs(token_f1("cat cat cat", "cat") - 0.5) < 1e-12  # multiset, not set

    # 3. Judge harness with a deterministic mock judge.
    def mock_judge(prompt: str) -> str:
        """Prefers whichever answer contains '42' - position-consistent."""
        first = re.search(r"FIRST answer: (.*)\n", prompt).group(1)
        second = re.search(r"SECOND answer: (.*)\n", prompt).group(1)
        if ("42" in first) == ("42" in second):
            return "TIE"
        return "FIRST" if "42" in first else "second."     # parser must cope

    examples = [
        Example("Meaning of life?", "It is 42.", "Unknowable."),   # A wins
        Example("Meaning of life?", "No idea.", "Clearly 42."),    # B wins
        Example("Meaning of life?", "42", "It is 42."),            # tie
    ]
    report = pairwise_eval(mock_judge, examples, rubric="Factual accuracy.")
    assert (report.wins_a, report.wins_b, report.ties, report.inconsistent) == (1, 1, 1, 0)
    assert abs(report.win_rate_a - (1 + 0.5) / 3) < 1e-12
    assert report.verdicts == ["A", "B", "tie"]

    # 4. Position-biased judge (always says FIRST) -> flagged inconsistent.
    biased = pairwise_eval(lambda prompt: "FIRST", examples, rubric="anything")
    assert biased.inconsistent == 3 and biased.wins_a == 0
    assert abs(biased.win_rate_a - 0.5) < 1e-12            # bias doesn't inflate A

    # 5. An unparseable verdict raises instead of being scored as something.
    try:
        pairwise_eval(lambda prompt: "Both answers have merit.", examples[:1], "x")
        assert False, "free-text verdict must not be silently scored"
    except ValueError:
        pass

    print("All tests passed.")
```

## Challenge 13 - 13_streaming_parser.py

Source: [13_streaming_parser.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/13_streaming_parser.py)

```python
"""Challenge 13 - Streaming SSE Parser + Tool-Call Assembler (Hard)

PROBLEM
-------
LLM APIs stream responses as Server-Sent Events over HTTP. The network hands
you raw byte chunks split at ARBITRARY boundaries - mid-line, even mid-way
through a multi-byte UTF-8 character. Implement:

1. SSEParser - incremental push parser.

       feed(chunk: bytes) -> list[SSEEvent]   # complete events only

   Requirements:
   - byte chunks may split anywhere; buffer partial lines AND partial UTF-8
     sequences (an emoji is 4 bytes and can straddle chunks)
   - `data:` field lines; multiple data lines in one event join with "\n"
   - `event:` field sets the event type (default "message")
   - comment lines starting with ":" are ignored (keep-alive pings)
   - events are dispatched on a blank line; `data: [DONE]` marks the sentinel
     (SSEEvent.done == True)
   - handles both "\n" and "\r\n" line endings
   - feeding the same byte stream in different chunkings must yield the
     IDENTICAL sequence of events.

2. ToolCallAssembler - reassembles streamed tool calls. Providers stream a
   tool call as deltas: the name/id arrive first, then the JSON `arguments`
   string arrives in fragments (which are NOT individually valid JSON).

       add_delta(index, *, id=None, name=None, arguments=None) -> None
       is_complete(index) -> bool     # accumulated args parse as JSON?
       finish() -> list[ToolCall]     # all calls, ordered by index

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- Two distinct buffering layers: bytes -> text (incremental UTF-8 decoder)
  and text -> lines (find "\n" in a buffer). Decoding each chunk with
  bytes.decode() crashes on a split code point, the most common bug here and
  one that only shows up on non-ASCII output in production.
- Push-parser design: feed() returns only COMPLETE events and keeps partial
  state; no assumption that one chunk == one event (or even one line).
- Knowing the SSE grammar details: value may have one optional leading space
  ("data: x" and "data:x" are both "x"); a lone "data" line means empty data;
  comments keep connections alive through proxies.
- For tool calls: argument fragments are meaningless until concatenated.
  "Accumulated string parses as JSON" is a useful readiness check, but the
  authoritative end of a call is the provider's own signal (a finish reason,
  or a content-block or output-item done event). Dispatch on that, then
  validate the parsed arguments against the tool's schema.
- Wire formats differ: [DONE] is an OpenAI Chat Completions convention.
  Other APIs end with a typed event (e.g. message_stop, response.completed)
  and name every event via `event:`, so the parser must not depend on [DONE].
Common mistakes: bytes.decode() per chunk (UnicodeDecodeError on split
emoji); str(chunk) instead of decoding; discarding "data:" lines that follow
another (multi-line data is legal); treating [DONE] as JSON; json.loads on
each argument fragment; letting `event:` leak into the next event instead of
resetting it on dispatch.
Follow-ups: support the `id:` field and Last-Event-ID reconnection; lone-\r
line endings and a leading UTF-8 BOM, both in the SSE spec; backpressure via a
generator API; parallel tool calls interleaved by index (already supported
here - discuss why the index, not order of arrival, keys the accumulator).
"""

import codecs
import json
from dataclasses import dataclass
from typing import Any


@dataclass(frozen=True)
class SSEEvent:
    data: str
    event: str = "message"
    done: bool = False


class SSEParser:
    DONE_SENTINEL = "[DONE]"

    def __init__(self) -> None:
        self._decoder = codecs.getincrementaldecoder("utf-8")()  # buffers partial code points
        self._text = ""                 # decoded text not yet split into lines
        self._data_lines: list[str] = []
        self._event_type: str | None = None

    def feed(self, chunk: bytes) -> list[SSEEvent]:
        self._text += self._decoder.decode(chunk)
        events: list[SSEEvent] = []
        while (nl := self._text.find("\n")) != -1:
            line = self._text[:nl]
            if line.endswith("\r"):     # tolerate \r\n
                line = line[:-1]
            self._text = self._text[nl + 1:]
            ev = self._process_line(line)
            if ev is not None:
                events.append(ev)
        return events

    def _process_line(self, line: str) -> SSEEvent | None:
        if line == "":                  # blank line dispatches the pending event
            if not self._data_lines:
                self._event_type = None  # event with no data is dropped per spec
                return None
            data = "\n".join(self._data_lines)
            ev = SSEEvent(data=data, event=self._event_type or "message",
                          done=(data == self.DONE_SENTINEL))
            self._data_lines = []
            self._event_type = None
            return ev
        if line.startswith(":"):        # comment / keep-alive
            return None
        f, _, value = line.partition(":")
        if value.startswith(" "):       # spec: strip ONE leading space only
            value = value[1:]
        if f == "data":
            self._data_lines.append(value)
        elif f == "event":
            self._event_type = value
        # id:/retry:/unknown fields ignored in this challenge
        return None


@dataclass
class ToolCall:
    index: int
    id: str | None
    name: str
    arguments: dict[str, Any]


class ToolCallAssembler:
    """Accumulates streamed tool-call deltas keyed by call index."""

    def __init__(self) -> None:
        self._calls: dict[int, dict] = {}

    def add_delta(self, index: int, *, id: str | None = None,
                  name: str | None = None, arguments: str | None = None) -> None:
        slot = self._calls.setdefault(index, {"id": None, "name": [], "args": []})
        if id is not None:
            slot["id"] = id
        if name is not None:
            slot["name"].append(name)       # names can also stream in pieces
        if arguments is not None:
            slot["args"].append(arguments)  # fragments are NOT valid JSON alone

    def raw_arguments(self, index: int) -> str:
        return "".join(self._calls[index]["args"])

    def is_complete(self, index: int) -> bool:
        if index not in self._calls or not self._calls[index]["name"]:
            return False
        try:
            json.loads(self.raw_arguments(index) or "{}")
            return True
        except json.JSONDecodeError:
            return False

    def finish(self) -> list[ToolCall]:
        calls = []
        for index in sorted(self._calls):
            slot = self._calls[index]
            raw = self.raw_arguments(index)
            try:
                args = json.loads(raw) if raw else {}
            except json.JSONDecodeError as e:
                raise ValueError(f"tool call {index} has incomplete arguments: {raw!r}") from e
            calls.append(ToolCall(index=index, id=slot["id"],
                                  name="".join(slot["name"]), arguments=args))
        return calls


if __name__ == "__main__":
    stream = (
        b": keep-alive ping\n"
        + 'data: {"delta": "Hel"}\n\n'.encode()
        + 'data: {"delta": "lo \U0001f680"}\n\n'.encode()     # rocket emoji: 4 UTF-8 bytes
        + b"event: usage\r\ndata: line one\r\ndata: line two\r\n\r\n"
        + b"data: [DONE]\n\n"
    )

    def run(chunks: list[bytes]) -> list[SSEEvent]:
        parser = SSEParser()
        out: list[SSEEvent] = []
        for c in chunks:
            out.extend(parser.feed(c))
        return out

    # 1. Same stream, three chunkings: whole, every 3 bytes, every 1 byte.
    whole = run([stream])
    by_3 = run([stream[i:i + 3] for i in range(0, len(stream), 3)])
    by_1 = run([stream[i:i + 1] for i in range(0, len(stream), 1)])
    assert whole == by_3 == by_1, "chunking must not change parsed events"

    # 2. Event contents: comment dropped, emoji intact, multi-line data joined.
    assert len(whole) == 4
    assert whole[0] == SSEEvent(data='{"delta": "Hel"}')
    assert json.loads(whole[1].data)["delta"] == "lo \U0001f680"  # survived byte splits
    assert whole[2] == SSEEvent(data="line one\nline two", event="usage")
    assert whole[3].done and whole[3].data == "[DONE]"
    assert whole[3].event == "message", "event type must reset after dispatch"
    assert not whole[0].done

    # 3. Deliberate split INSIDE the emoji's 4-byte sequence.
    emoji_pos = stream.find("\U0001f680".encode())
    parts = [stream[:emoji_pos + 2], stream[emoji_pos + 2:]]   # cut after 2 of 4 bytes
    assert run(parts) == whole

    # 4. Partial trailing event is never emitted early.
    parser = SSEParser()
    assert parser.feed(b"data: incomplete") == []
    assert parser.feed(b" tail\n") == []                       # still no blank line
    assert parser.feed(b"\n") == [SSEEvent(data="incomplete tail")]

    # 5. "data:x" (no space) and bare "data" lines follow the spec.
    parser = SSEParser()
    assert parser.feed(b"data:x\n\n") == [SSEEvent(data="x")]
    assert parser.feed(b"data\n\n") == [SSEEvent(data="")]
    # An event with no data is dropped, and its type must not leak forward.
    assert parser.feed(b"event: ping\n\n") == []
    assert parser.feed(b"data: y\n\n") == [SSEEvent(data="y", event="message")]
    # id:, retry: and unknown fields are skipped without corrupting the event.
    assert parser.feed(b"id: 7\nretry: 1000\nfoo: bar\ndata: z\n\n") == [SSEEvent(data="z")]

    # 6. Tool-call assembler reconstructs fragmented JSON arguments.
    asm = ToolCallAssembler()
    asm.add_delta(0, id="call_1", name="get_", arguments="")
    asm.add_delta(0, name="weather")
    assert asm.is_complete(0)                    # no args streamed yet == {} (valid)
    asm.add_delta(0, arguments='{"loc')
    assert not asm.is_complete(0)                # fragment is not valid JSON
    asm.add_delta(0, arguments='ation": "Par')
    asm.add_delta(1, id="call_2", name="get_time", arguments='{"tz": "UTC"}')
    assert asm.is_complete(1) and not asm.is_complete(0)
    asm.add_delta(0, arguments='is", "unit": "c"}')
    assert asm.is_complete(0)
    calls = asm.finish()
    assert [c.name for c in calls] == ["get_weather", "get_time"]
    assert calls[0].arguments == {"location": "Paris", "unit": "c"}
    assert calls[0].id == "call_1" and calls[0].index == 0

    # 7. finish() on incomplete arguments fails loudly.
    bad = ToolCallAssembler()
    bad.add_delta(0, name="f", arguments='{"x": ')
    try:
        bad.finish()
        assert False, "must reject unparseable arguments"
    except ValueError:
        pass

    print("All tests passed.")
```

## Challenge 14 - 14_lora_adapter.py

Source: [14_lora_adapter.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/14_lora_adapter.py)

```python
"""Challenge 14 - LoRA Adapters: Zero Init, Merging, Multi-Adapter Serving (Medium)

PROBLEM
-------
Implement LoRA (Hu et al., 2021) for a single linear layer, plus the batched
dispatch that lets one copy of the base weights serve many fine-tunes at once.

    LoRALinear(W, r, alpha, seed)
        W       base weight of shape (d, k), frozen
        A       shape (d, r), drawn from N(0, 1/r): variance 1/r, scale 1/sqrt(r)
        B       shape (r, k), all zeros
        scaling alpha / r

    forward(x) -> x @ W + (alpha / r) * (x @ A) @ B
        Keep the two thin matmuls. Forming A @ B here materialises a d x k
        matrix on every step and throws away the whole point of the method.
    merge() -> a single (d, k) matrix, W + (alpha / r) * A @ B, leaving W alone.
    trainable_params() -> entries in A and B
    param_ratio()      -> trainable_params() / W.size

    apply_adapters(x, base_W, adapters, request_ids) -> (batch, k)
        Batched multi-adapter serving, the S-LoRA idea. x is (batch, d) and
        request_ids is a (batch,) array of indices into `adapters`, where -1
        means "base model, no adapter". Run the base projection ONCE for the
        whole batch, then add each adapter's low-rank delta to the rows that
        asked for it, gathered by adapter id. A per-request Python loop over
        the base matmul is the wrong answer.

Constraints: numpy and the standard library only, float64, seeded throughout.

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- Why B starts at zero and A does not. At step 0 the delta is exactly zero, so
  the adapted layer reproduces the pretrained one bit for bit. But dL/dB is
  proportional to (x @ A) transposed, so zeroing A as well would leave B with
  no gradient forever. One side zero, one side random. The exact distribution
  of A matters far less: the paper says Gaussian, Hugging Face PEFT defaults to
  Kaiming-uniform, and N(0, 1/r) here is simply a fixed, testable choice.
- Why the update is scaled by alpha / r rather than alpha. The paper's aim is
  that, with Adam, changing r should not force a fresh learning-rate sweep, so
  it fixes alpha and tunes r. Practitioners often set alpha = 2r instead, which
  pins the scaling at 2. rsLoRA (Kalajdzievski, 2023) shows alpha / r shrinks
  the update too much at high rank and argues for alpha / sqrt(r); PEFT
  exposes it as use_rslora.
- The cost model: r(d + k) trainable entries against d*k frozen ones. At
  d = k = 4096 and r = 8 that is under 0.4 percent of the layer. Gradients and
  optimizer state shrink with it. In mixed-precision Adam fine-tuning each
  parameter costs ~16 bytes: 2 for the bf16 weight, 2 for its gradient and 12
  for the fp32 master copy and two moments, so LoRA drops ~14 of those 16 on
  every frozen weight. Activations do not shrink, so long sequences still need
  checkpointing.
- Merging is a deployment decision, not a correctness one. The merged matrix is
  one matmul of the original shape, so inference overhead is zero, but it now
  serves exactly one tenant. Left unmerged you pay two thin matmuls per token
  and buy hot-swapping: one base copy, many adapters batched together.
- Merging into a quantized base is lossy. The base sits on a discrete grid and
  the delta does not, so you dequantize, add, and requantize, and that rounding
  is not the rounding the adapter trained against (QLoRA trains the adapter
  against the quantized base). Keep it unmerged, or merge before quantizing.
Common mistakes: random B, which corrupts the model on step 0; scaling by alpha
alone or dropping the scaling; computing A @ B inside forward; leaving W
trainable; looping request by request in the serving path; expecting merged and
unmerged to agree bit for bit in fp16, or merging to be undone by subtraction.
Follow-ups: DoRA, which splits the update into magnitude and direction; QLoRA
with an NF4 base and higher-precision adapters; which projections to adapt and
how that trades against r; rank scheduling, as in AdaLoRA; stacking several
adapters and the interference that follows; paged adapter memory (S-LoRA) and
segmented gather kernels such as Punica's SGMV for the gathered low-rank matmul
in a real server, the approach behind multi-LoRA serving in vLLM and SGLang.
"""

from typing import Sequence

import numpy as np


# --------------------------------------------------------------------------- layer

class LoRALinear:
    """A frozen linear layer with a trainable rank-r update."""

    def __init__(self, W: np.ndarray, r: int, alpha: float, seed: int = 0):
        W = np.asarray(W, dtype=np.float64)
        if W.ndim != 2:
            raise ValueError("W must be 2-D, shape (d, k)")
        d, k = W.shape
        if not 1 <= r <= min(d, k):
            raise ValueError(f"require 1 <= r <= min(d, k) = {min(d, k)}, got {r}")

        self.W = W                      # frozen, never written to
        self.r = int(r)
        self.alpha = float(alpha)
        self.scaling = self.alpha / self.r
        rng = np.random.default_rng(seed)
        self.A = rng.normal(0.0, 1.0 / np.sqrt(self.r), size=(d, self.r))
        self.B = np.zeros((self.r, k))  # zero init: the delta starts at exactly 0

    def forward(self, x: np.ndarray) -> np.ndarray:
        x = np.asarray(x, dtype=np.float64)
        # (x @ A) @ B, left to right: two thin matmuls, no d x k intermediate.
        return x @ self.W + self.scaling * (x @ self.A) @ self.B

    def delta(self) -> np.ndarray:
        """The full (d, k) weight update. Fine offline, never in the hot path."""
        return self.scaling * (self.A @ self.B)

    def merge(self) -> np.ndarray:
        return self.W + self.delta()    # a new array; self.W is untouched

    def trainable_params(self) -> int:
        return self.A.size + self.B.size

    def param_ratio(self) -> float:
        return self.trainable_params() / self.W.size


# --------------------------------------------------------------------------- serving

def apply_adapters(x: np.ndarray, base_W: np.ndarray,
                   adapters: Sequence[LoRALinear],
                   request_ids: Sequence[int]) -> np.ndarray:
    """Run one batch through one base weight and per-request LoRA adapters."""
    x = np.asarray(x, dtype=np.float64)
    ids = np.asarray(request_ids, dtype=np.int64)
    if x.ndim != 2:
        raise ValueError("x must be 2-D, shape (batch, d)")
    if ids.shape != (x.shape[0],):
        raise ValueError("request_ids must have one entry per row of x")

    y = x @ base_W                      # one shared matmul for the whole batch
    for adapter_id in np.unique(ids):
        if adapter_id < 0:
            continue                    # base model, no delta
        if adapter_id >= len(adapters):
            raise ValueError(f"no adapter with id {int(adapter_id)}")
        rows = np.flatnonzero(ids == adapter_id)
        adapter = adapters[int(adapter_id)]
        # Gather the rows for this adapter, apply its rank-r delta, scatter back.
        y[rows] += adapter.scaling * (x[rows] @ adapter.A) @ adapter.B
    return y


class _MatmulCounter(np.ndarray):
    """Test scaffolding: an ndarray that records every matmul it takes part in."""
    calls: list = []

    def __array_ufunc__(self, ufunc, method, *inputs, **kwargs):
        if ufunc is np.matmul:
            _MatmulCounter.calls.append(1)
        plain = tuple(np.asarray(i) if isinstance(i, _MatmulCounter) else i
                      for i in inputs)
        return getattr(ufunc, method)(*plain, **kwargs)


if __name__ == "__main__":
    rng = np.random.default_rng(0)
    d, k, r = 64, 48, 8
    W = rng.normal(0.0, 1.0 / np.sqrt(d), size=(d, k))
    x = rng.normal(size=(6, d))

    # 1. Zero-init B: at step 0 the adapted layer IS the base layer, exactly.
    lora = LoRALinear(W, r=r, alpha=16, seed=1)
    assert lora.A.shape == (d, r) and lora.B.shape == (r, k)
    assert np.array_equal(lora.forward(x), x @ W)          # bit for bit, not allclose
    assert np.count_nonzero(lora.B) == 0                   # B is zeroed
    assert np.count_nonzero(lora.A) == lora.A.size         # A breaks the symmetry

    # The killer: a plausible-looking random B corrupts the pretrained model
    # before a single gradient step, which is why B is zeroed and A is not.
    broken = LoRALinear(W, r=r, alpha=16, seed=1)
    broken.B = rng.normal(0.0, 0.05, size=broken.B.shape)
    assert not np.allclose(broken.forward(x), x @ W, atol=1e-3)

    # Zeroing A as well would be worse than useless: dL/dB = s (x @ A).T @ dY,
    # so the adapter would sit at zero gradient forever.
    dY = rng.normal(size=(6, k))

    def grad_B(a: np.ndarray) -> np.ndarray:
        return lora.scaling * (x @ a).T @ dY

    assert np.max(np.abs(grad_B(lora.A))) > 1e-6           # trainable from step 0
    assert np.array_equal(grad_B(np.zeros_like(lora.A)), np.zeros((r, k)))

    # 2. Merged and unmerged compute the same function.
    trained = LoRALinear(W, r=r, alpha=16, seed=2)
    trained.B = rng.normal(0.0, 0.05, size=trained.B.shape)   # stand-in for training
    merged = trained.merge()
    assert merged.shape == (d, k)
    assert np.max(np.abs(trained.forward(x) - x @ merged)) < 1e-12
    assert np.array_equal(trained.W, W)                    # merge must not touch W
    assert np.max(np.abs(merged - W)) > 1e-3               # the test is not vacuous

    # 3. The scaling really is alpha / r, not alpha and not 1.
    a1 = LoRALinear(W, r=8, alpha=8, seed=5)               # scaling 1.0
    a2 = LoRALinear(W, r=8, alpha=16, seed=5)              # scaling 2.0, same A
    assert np.array_equal(a1.A, a2.A) and a1.scaling == 1.0 and a2.scaling == 2.0
    trained_B = rng.normal(0.0, 0.05, size=a1.B.shape)
    a1.B, a2.B = trained_B, trained_B.copy()
    delta_1, delta_2 = a1.forward(x) - x @ W, a2.forward(x) - x @ W
    assert np.max(np.abs(delta_1)) > 1e-3                  # not vacuous
    assert np.max(np.abs(delta_2 - 2.0 * delta_1)) < 1e-12
    assert np.max(np.abs(delta_2 - (16 / 8) * (x @ a2.A @ a2.B))) < 1e-12

    # 4. Parameter budget: d = k = 4096, r = 8 is well under one percent.
    W_big = np.zeros((4096, 4096))
    r8, r32 = LoRALinear(W_big, 8, 16, seed=3), LoRALinear(W_big, 32, 16, seed=3)
    assert r8.trainable_params() == 8 * (4096 + 4096) == 65536
    assert r8.param_ratio() < 0.01
    assert abs(r8.param_ratio() - 65536 / 4096 ** 2) < 1e-15
    assert abs(r32.param_ratio() - 4 * r8.param_ratio()) < 1e-15  # linear in r

    # 5. The delta is rank-limited by construction: rank <= r, whatever alpha is.
    assert np.linalg.matrix_rank(trained.delta()) == r
    assert np.linalg.matrix_rank(merged - W) <= r
    assert np.linalg.matrix_rank(W) == min(d, k)           # the base is full rank
    rank_one = LoRALinear(W, r=1, alpha=8, seed=4)
    rank_one.B = rng.normal(0.0, 0.05, size=rank_one.B.shape)
    assert np.linalg.matrix_rank(rank_one.delta()) == 1

    # 6. Batched multi-adapter dispatch matches a per-request loop.
    base = rng.normal(0.0, 1.0 / np.sqrt(d), size=(d, k))
    adapters = []
    for i in range(3):
        ad = LoRALinear(base, r=r, alpha=16, seed=10 + i)
        ad.B = rng.normal(0.0, 0.05, size=ad.B.shape)      # each tenant trained apart
        adapters.append(ad)
    batch = rng.normal(size=(9, d))
    ids = np.array([0, 2, 1, 1, -1, 0, 2, -1, 1])
    # Adapters must be distinguishable, otherwise dispatch cannot be tested.
    assert not np.allclose(adapters[0].forward(batch[0]), adapters[1].forward(batch[0]))

    out = apply_adapters(batch, base, adapters, ids)
    expected = np.stack([batch[i] @ base if ids[i] < 0
                         else adapters[ids[i]].forward(batch[i])
                         for i in range(len(ids))])
    assert out.shape == (9, k) and np.max(np.abs(out - expected)) < 1e-12
    assert np.max(np.abs(out[4] - batch[4] @ base)) < 1e-12       # id -1 is untouched
    assert np.max(np.abs(out[0] - batch[0] @ base)) > 1e-3        # id 0 is not

    # The point of batched dispatch: one base matmul, however many adapters and
    # rows are in flight. A per-request loop passes the check above and fails here.
    _MatmulCounter.calls.clear()
    counted = base.view(_MatmulCounter)
    out2 = apply_adapters(batch, counted, adapters, ids)
    assert len(_MatmulCounter.calls) == 1
    assert np.max(np.abs(out2 - expected)) < 1e-12

    # 7. Init statistics and reproducibility.
    W_sq = np.zeros((512, 512))
    stats, same = LoRALinear(W_sq, 8, 8, seed=7), LoRALinear(W_sq, 8, 8, seed=7)
    other = LoRALinear(W_sq, 8, 8, seed=8)
    assert abs(np.var(stats.A) - 1.0 / 8) < 0.02 and abs(np.mean(stats.A)) < 0.03
    assert np.array_equal(stats.A, same.A) and not np.array_equal(stats.A, other.A)

    # 8. Input validation.
    for bad_rank in (0, -1, min(d, k) + 1):
        try:
            LoRALinear(W, r=bad_rank, alpha=16, seed=0)
            assert False, f"rank {bad_rank} should be rejected"
        except ValueError:
            pass
    for bad_ids in (np.array([0, 1]), np.array([0, 1, 9] + [0] * 6)):
        try:
            apply_adapters(batch, base, adapters, bad_ids)
            assert False, "bad request_ids should be rejected"
        except ValueError:
            pass

    print("All tests passed.")
```

## Challenge 15 - 15_beam_search.py

Source: [15_beam_search.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/15_beam_search.py)

```python
"""Challenge 15 - Beam Search with Length Normalization (Medium)

PROBLEM
-------
Implement beam search over an injected next-token function, with the language
model mocked out so decoding is deterministic and testable.

Model protocol - `step_fn(prefix) -> np.ndarray` of shape (V,), the
log-probabilities of the next token given the token list `prefix`.

Implement:

    beam_search(step_fn, start_token, beam_width, max_len, eos_id,
                length_penalty=0.0) -> list[tuple[list[int], float]]

    - a beam is the token list generated after start_token; the prefix handed
      to step_fn is [start_token] + tokens
    - carry a CUMULATIVE LOG-PROBABILITY per beam: add log-probs, never
      multiply probabilities
    - each step scores all B * V continuations at once and keeps the best B
      via np.argpartition (O(B*V), not a full O(B*V log(B*V)) sort)
    - a beam whose new token is eos_id is parked in a `completed` list and
      never expanded again; the survivors carry on, and beams still alive at
      max_len are completed as they stand
    - the reported score is the GNMT length normalization (Wu et al., 2016),
      with len the number of generated tokens:
          score = logp / ((5 + len) / 6) ** length_penalty
    - return at most beam_width (tokens, score) pairs, best score first
    - an eos_id outside the vocabulary disables early stopping

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- Why decoding lives in log space: 800 tokens at an average probability of
  0.25 each is 0.25**800 ~ 2e-482, far below float64's smallest subnormal
  (~5e-324), so the product is exactly 0.0. Sums stay representable,
  products do not.
- Beam width is one dial, greedy decode at one end (B=1) and exhaustive search
  at the other (B >= V**max_len). Everything between is a heuristic with no
  optimality guarantee, so a wider beam can still score worse on the metric
  you care about.
- Beam search is biased towards short sequences: every extra token adds a
  negative log-prob, so EOS looks attractive early. Length normalization
  divides that bias out, and alpha is a real tuning knob.
- Finished beams are results, not candidates. Parking them leaves the live set
  free for hypotheses that can still improve. This version lets the live set
  shrink as beams finish; Hugging Face transformers instead keeps the top 2B
  candidates per step so B beams stay alive, a trade of compute for recall.
Common mistakes: multiplying probabilities and underflowing to zero;
re-expanding a beam that already emitted EOS, which puts EOS mid-output;
killing the whole search when the top beam finishes; ranking raw log-probs
against normalized scores in the same list; sorting all B*V candidates when a
partition suffices; quoting a length_penalty value without saying which
formula it feeds (transformers divides by len**alpha, not the GNMT form).
Follow-ups: the GNMT coverage penalty; diverse beam search; batching all B
prefixes through one forward pass with a shared, copy-on-write KV cache;
min_len by masking EOS; why search suits closed-ended tasks (translation, ASR) while
open-ended generation samples instead, since high-likelihood text degenerates
into repetition (Holtzman et al., 2020); why chat LLM serving rarely offers
beam search (up to B times the KV cache, poor fit with continuous batching).
"""

import itertools
import math
from typing import Callable

import numpy as np


# --------------------------------------------------------------------------- mock LM

class MockLM:
    """Stand-in for a forward pass: a seeded (V, V) table of bigram log-probs,
    so every test below is reproducible without a model or a network call."""

    def __init__(self, vocab_size: int, seed: int = 0, sharpness: float = 1.0):
        rng = np.random.default_rng(seed)
        logits = rng.normal(size=(vocab_size, vocab_size)) * sharpness
        logits -= logits.max(axis=-1, keepdims=True)          # stable log_softmax
        self.table = logits - np.log(np.exp(logits).sum(axis=-1, keepdims=True))
        self.calls = 0

    def __call__(self, prefix: list[int]) -> np.ndarray:
        self.calls += 1
        return self.table[prefix[-1]]

    def logp(self, start_token: int, tokens: list[int]) -> float:
        """Cumulative log-prob of `tokens`, used as an independent reference."""
        total, last = 0.0, start_token
        for token in tokens:
            total += float(self.table[last][token])
            last = token
        return total


# --------------------------------------------------------------------------- search

def length_penalty_factor(length: int, alpha: float) -> float:
    """GNMT normalizer ((5 + len) / 6) ** alpha; exactly 1.0 when alpha == 0."""
    return ((5.0 + length) / 6.0) ** alpha


def greedy_decode(step_fn: Callable[[list[int]], np.ndarray], start_token: int,
                  max_len: int, eos_id: int) -> tuple[list[int], float]:
    """Reference decoder: always take the argmax. Beam search at B=1 must match."""
    prefix, tokens, total = [start_token], [], 0.0
    for _ in range(max_len):
        logprobs = np.asarray(step_fn(prefix), dtype=np.float64)
        token = int(np.argmax(logprobs))
        total += float(logprobs[token])
        tokens.append(token)
        prefix.append(token)
        if token == eos_id:
            break
    return tokens, total


def beam_search(step_fn: Callable[[list[int]], np.ndarray], start_token: int,
                beam_width: int, max_len: int, eos_id: int,
                length_penalty: float = 0.0) -> list[tuple[list[int], float]]:
    if beam_width < 1:
        raise ValueError("beam_width must be >= 1")
    if max_len < 1:
        raise ValueError("max_len must be >= 1")

    live: list[tuple[list[int], float]] = [([], 0.0)]
    completed: list[tuple[list[int], float]] = []

    for step in range(max_len):
        if not live:
            break
        rows = np.stack([np.asarray(step_fn([start_token] + toks), dtype=np.float64)
                         for toks, _ in live])
        running = np.array([logp for _, logp in live], dtype=np.float64)[:, None]
        candidates = rows + running          # addition, never multiplication
        flat = candidates.ravel()
        vocab = candidates.shape[1]

        # Partition the B*V candidates, then order only the k survivors.
        k = min(beam_width, flat.size)
        top = np.argpartition(-flat, k - 1)[:k]
        top = top[np.argsort(-flat[top], kind="stable")]

        survivors: list[tuple[list[int], float]] = []
        for idx in top:
            beam_index, token = divmod(int(idx), vocab)
            tokens = live[beam_index][0] + [token]
            logp = float(flat[idx])
            if token == eos_id or step == max_len - 1:
                completed.append((tokens, logp))   # parked, never expanded again
            else:
                survivors.append((tokens, logp))
        live = survivors

    scored = [(toks, logp / length_penalty_factor(len(toks), length_penalty))
              for toks, logp in completed]
    scored.sort(key=lambda pair: -pair[1])
    return scored[:beam_width]


if __name__ == "__main__":
    NO_EOS = -1  # an id outside the vocabulary, so nothing terminates early

    # 1. beam_width=1 reproduces greedy decode exactly, token for token.
    lm = MockLM(vocab_size=6, seed=3)
    greedy_tokens, greedy_logp = greedy_decode(lm, 5, max_len=12, eos_id=0)
    greedy_calls, lm.calls = lm.calls, 0
    beams = beam_search(lm, 5, beam_width=1, max_len=12, eos_id=0)
    assert len(beams) == 1 and beams[0][0] == greedy_tokens
    assert abs(beams[0][1] - greedy_logp) < 1e-12
    assert lm.calls == greedy_calls          # one forward pass per step, none wasted

    # 2. Exhaustive check: V=4, max_len=5, brute-force all 4**5 sequences.
    V, L, START = 4, 5, 0
    lm = MockLM(vocab_size=V, seed=10)
    brute = [(list(s), lm.logp(START, list(s)))
             for s in itertools.product(range(V), repeat=L)]
    brute.sort(key=lambda pair: -pair[1])
    exhaustive = beam_search(lm, START, beam_width=V ** L, max_len=L, eos_id=NO_EOS)
    assert len(brute) == len(exhaustive) == V ** L       # every sequence retained
    assert brute[0][1] > brute[1][1]                     # the argmax is unique
    assert exhaustive[0][0] == brute[0][0]               # and beam search finds it
    # Permuted transition multisets tie under a bigram table: rank scores, set sequences.
    for (_, got), (_, want) in zip(exhaustive, brute):
        assert abs(got - want) < 1e-12
    assert {tuple(t) for t, _ in exhaustive} == {tuple(t) for t, _ in brute}

    # A narrow beam is a heuristic: it beats greedy here and still misses the argmax.
    narrow = beam_search(lm, START, beam_width=2, max_len=L, eos_id=NO_EOS)
    _, greedy_score = greedy_decode(lm, START, max_len=L, eos_id=NO_EOS)
    assert greedy_score < narrow[0][1] < brute[0][1]

    # 3. Length penalty flips the winner: EOS now (p=0.6) versus a long, nearly
    #    free run of token 1 that ends with EOS at length 8.
    first = np.log(np.array([0.6, 0.4]))
    keep = np.log(np.array([0.01, 0.99]))
    stop = np.log(np.array([0.99, 0.01]))

    def length_bias_step(prefix: list[int]) -> np.ndarray:
        generated = len(prefix) - 1
        if generated == 0:
            return first
        return keep if generated < 7 else stop

    short = beam_search(length_bias_step, 1, 2, 8, eos_id=0, length_penalty=0.0)
    long = beam_search(length_bias_step, 1, 2, 8, eos_id=0, length_penalty=1.0)
    assert short[0][0] == [0]                            # raw log-prob stops early
    assert long[0][0] == [1, 1, 1, 1, 1, 1, 1, 0]        # normalized score does not
    assert long[1][0] == [0]                             # the order actually swapped
    # The flip comes from the divisor, not from a better raw log-prob.
    long_raw = float(first[1] + 6 * keep[1] + stop[0])   # ln .4 + 6 ln .99 + ln .99
    short_raw = float(first[0])                          # ln .6
    assert long_raw < short_raw < 0.0
    assert abs(short[0][1] - short_raw) < 1e-12          # alpha=0 divides by 1.0
    assert abs(long[0][1] - long_raw / (13.0 / 6.0)) < 1e-12   # (5 + 8) / 6
    assert abs(long[1][1] - short_raw) < 1e-12
    assert abs(length_penalty_factor(4, 0.5) - math.sqrt(1.5)) < 1e-12
    assert length_penalty_factor(8, 0.0) == 1.0 == length_penalty_factor(1, 1.0)

    # 4. EOS parks one beam without truncating the others. Row 0 makes staying
    #    in EOS almost free, so re-expanding a finished beam is impossible to miss.
    eos_table = np.log(np.array([
        [0.997, 0.001, 0.001, 0.001],   # after EOS (a correct search never reads this)
        [0.62, 0.21, 0.13, 0.04],
        [0.06, 0.23, 0.59, 0.12],
        [0.04, 0.51, 0.31, 0.14],       # start row
    ]))
    results = beam_search(lambda p: eos_table[p[-1]], 3, 3, max_len=4, eos_id=0)
    assert len(results) == 3 and results[0][0] == [1, 0]   # best beam stops at len 2
    assert abs(results[0][1] - float(eos_table[3][1] + eos_table[1][0])) < 1e-12
    for tokens, _ in results:
        assert 0 not in tokens[:-1]                      # no EOS mid-sequence
        assert tokens[-1] == 0 or len(tokens) == 4       # ended, or ran to max_len
    assert any(len(tokens) == 4 for tokens, _ in results)  # others were not cut short

    # 5. Beams come back sorted by normalized score, and it is the normalized
    #    ordering: sorting on raw log-prob would put [0] first here.
    ranked = beam_search(length_bias_step, 1, 5, 8, eos_id=0, length_penalty=0.9)
    assert [s for _, s in ranked] == sorted((s for _, s in ranked), reverse=True)
    raw = [s * length_penalty_factor(len(t), 0.9) for t, s in ranked]
    assert raw != sorted(raw, reverse=True)

    lm = MockLM(vocab_size=6, seed=11)
    ranked = beam_search(lm, 2, 4, max_len=9, eos_id=1, length_penalty=0.6)
    assert len(ranked) == 4
    assert [s for _, s in ranked] == sorted((s for _, s in ranked), reverse=True)
    for tokens, score in ranked:
        want = lm.logp(2, tokens) / length_penalty_factor(len(tokens), 0.6)
        assert abs(score - want) < 1e-12

    # 6. Log space is not optional: 800 steps of ~1e-1 tokens is 0.0 as a product.
    lm = MockLM(vocab_size=8, seed=5, sharpness=0.3)
    deep = beam_search(lm, 0, beam_width=2, max_len=800, eos_id=NO_EOS)
    total = deep[0][1]
    assert math.isfinite(total) and total < -745.0   # below float64 exp underflow
    assert float(np.exp(total)) == 0.0               # multiplying probs gives 0.0
    assert abs(total - lm.logp(0, deep[0][0])) < 1e-9

    # 7. Argument validation.
    for bad in ({"beam_width": 0}, {"max_len": 0}):
        try:
            beam_search(lm, 0, eos_id=NO_EOS, **{"beam_width": 2, "max_len": 4, **bad})
            assert False, f"should have rejected {bad}"
        except ValueError:
            pass

    print("All tests passed.")
```

## Challenge 16 - 16_semantic_cache.py

Source: [16_semantic_cache.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/16_semantic_cache.py)

```python
"""Challenge 16 - Semantic Cache with TTL, LRU and Tag Invalidation (Medium)

PROBLEM
-------
Model calls are slow and metered, and query traffic for support or FAQ-style
products is often heavy-tailed, with a head of near-identical questions. That
makes a cache in front of the model one of the cheapest wins available. A
*semantic* cache goes further than a hash map: it serves a stored response
when a new query is close enough to one already answered. Implement:

    SemanticCache(embedder, threshold=0.92, capacity=128, ttl=None,
                  clock=time.monotonic)

        get(query) -> str | None
            L1 exact hit on the canonical key (lowercased, punctuation
            stripped, whitespace collapsed), then L2 cosine nearest neighbour
            over the stored query vectors, which hits only when the best score
            >= threshold. Records exactly one exact_hit, semantic_hit or miss
            per call and marks whichever entry it served as most recently used.

        put(query, response, tags=()) -> None
            Insert or refresh. Over capacity, evict the least recently USED
            entry. With ttl set, an entry dies ttl seconds after the write
            that created or refreshed it, measured with clock().

        invalidate(tag) -> int
            Drop every entry carrying that tag, from both tiers, and return
            how many went: the document-version hook, since when doc 42 is
            re-indexed every cached answer derived from it has to die.

        stats -> CacheStats(exact_hits, semantic_hits, misses, hit_rate)
        len(cache) -> number of live (unexpired) entries

numpy and the standard library only, with the clock injected so TTL behaviour
is testable without sleeping. The embedder is the hashed character n-gram one
from challenge 08: it scores surface overlap rather than meaning, so the test
pairs below are crafted as lexical near-twins.

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- The threshold is a business decision. A miss costs one model call; a false
  hit serves a confidently wrong answer. Support deflection with a feedback
  escape can run loose; billing or legal answers run tight or are not cached
  semantically at all. Set it by measuring false-hit rate per threshold on
  labelled query pairs against an error budget, and re-tune whenever the
  encoder changes: cosine scales differ between embedding models.
- Both tiers must share one store. Deleting from the exact map while leaving
  the vector in the search index is how expired and invalidated answers keep
  getting served, the classic bug in naive semantic caches for RAG. The TTL
  and invalidation tests probe with a paraphrase for exactly that reason.
- Knowing what this is NOT. Provider prompt caching reuses the KV cache of a
  repeated prompt prefix: it cuts input cost and time to first token but
  still decodes a fresh answer, drawn from the same distribution an uncached
  call would use. A response cache skips the model entirely and can be wrong.
  Most stacks want both.
- Eviction by recency of *use*, not of insertion: an OrderedDict plus
  move_to_end on every hit and every write is the whole trick.
- Never cache across tenants, or across system-prompt and model versions.
  Keying on query text alone serves tenant A's answer to tenant B, a data leak
  rather than a cache bug, and an entry that outlives a prompt change serves
  the old behaviour while your rollout metrics measure nothing. So the key is
  hash(model id + decoding params + prompt template version + tool schema
  version + tenant + canonical query): whatever can change the output goes in
  it, whatever cannot stays out or the hit rate collapses. One namespace per
  (model, prompt version, tenant) makes a version bump a namespace drop.
Common mistakes: unbounded growth; expiry checked only on the exact path;
caching a streamed response before the stream completes; caching errors and
refusals; serving a cached answer where the product promises variety, such as
a regenerate button; caching answers that depend on per-user context or live
tool results; embedding before the exact tier is checked, which bills an
embedding on every request; a threshold copied from a blog post.
Follow-ups: in-process L1 plus shared Redis L2 and the coherence problem
between them; writing the new query in as an alias of the entry that served
it; negative caching; an ANN index sharded by namespace; reporting money saved
and false hits rather than hit rate alone.
"""

import string
import time
import zlib
from collections import OrderedDict
from dataclasses import dataclass
from typing import Callable, Iterable

import numpy as np


class HashedNGramEmbedder:
    """Deterministic mock embedding: hashed character n-grams, L2-normalized."""

    def __init__(self, dim: int = 256, n: int = 3):
        self.dim, self.n = dim, n

    def embed(self, text: str) -> np.ndarray:
        text = f" {' '.join(text.lower().split())} "   # mark word boundaries
        vec = np.zeros(self.dim)
        for i in range(max(len(text) - self.n + 1, 0)):
            h = zlib.crc32(text[i:i + self.n].encode("utf-8"))  # stable across processes
            vec[h % self.dim] += 1.0 if (h >> 31) & 1 else -1.0
        norm = np.linalg.norm(vec)
        return vec / norm if norm > 0 else vec


_PUNCT = str.maketrans("", "", string.punctuation)


def canonical_key(text: str) -> str:
    """Lowercase, drop punctuation, collapse whitespace."""
    return " ".join(text.lower().translate(_PUNCT).split())


@dataclass
class CacheStats:
    exact_hits: int = 0
    semantic_hits: int = 0
    misses: int = 0

    @property
    def hit_rate(self) -> float:
        total = self.exact_hits + self.semantic_hits + self.misses
        return (self.exact_hits + self.semantic_hits) / total if total else 0.0


@dataclass
class _Entry:
    response: str
    vector: np.ndarray
    tags: frozenset[str]
    expires_at: float | None


class SemanticCache:
    """Two-tier cache: exact key first, cosine nearest neighbour second."""

    def __init__(self, embedder: HashedNGramEmbedder, threshold: float = 0.92,
                 capacity: int = 128, ttl: float | None = None,
                 clock: Callable[[], float] = time.monotonic):
        if capacity < 1:
            raise ValueError("capacity must be >= 1")
        self.embedder, self.threshold = embedder, threshold
        self.capacity, self.ttl, self.clock = capacity, ttl, clock
        # Key order is recency of use; the front of the dict is the next victim.
        self._entries: OrderedDict[str, _Entry] = OrderedDict()
        self._stats = CacheStats()

    @property
    def stats(self) -> CacheStats:
        return self._stats

    def __len__(self) -> int:
        self._expire()
        return len(self._entries)

    def _expire(self) -> None:
        # Linear sweep; a real cache leans on store-level key expiry instead.
        if self.ttl is None:
            return
        now = self.clock()
        for key in [k for k, e in self._entries.items()
                    if e.expires_at is not None and e.expires_at <= now]:
            del self._entries[key]

    def put(self, query: str, response: str, tags: Iterable[str] = ()) -> None:
        self._expire()
        key = canonical_key(query)
        expires_at = None if self.ttl is None else self.clock() + self.ttl
        self._entries[key] = _Entry(response, self.embedder.embed(key),
                                    frozenset(tags), expires_at)
        self._entries.move_to_end(key)          # a write counts as a use
        while len(self._entries) > self.capacity:
            self._entries.popitem(last=False)   # evict least recently used

    def get(self, query: str) -> str | None:
        self._expire()
        key = canonical_key(query)
        entry = self._entries.get(key)          # L1: costs no embedding
        if entry is not None:
            self._entries.move_to_end(key)
            self._stats.exact_hits += 1
            return entry.response
        if self._entries:                       # L2: cosine nearest neighbour
            keys = list(self._entries)
            matrix = np.stack([self._entries[k].vector for k in keys])
            scores = matrix @ self.embedder.embed(key)   # rows are unit norm
            best = int(np.argmax(scores))
            if scores[best] >= self.threshold:
                self._entries.move_to_end(keys[best])
                self._stats.semantic_hits += 1
                return self._entries[keys[best]].response
        self._stats.misses += 1
        return None

    def invalidate(self, tag: str) -> int:
        # Both tiers read one store, so a single delete removes the entry from
        # the exact map and from the vector search space together.
        doomed = [k for k, e in self._entries.items() if tag in e.tags]
        for key in doomed:
            del self._entries[key]
        return len(doomed)


class FakeClock:
    """Injectable clock so TTL tests never sleep."""

    def __init__(self, now: float = 0.0): self.now = now
    def __call__(self) -> float: return self.now
    def advance(self, seconds: float) -> None: self.now += seconds


if __name__ == "__main__":
    embedder = HashedNGramEmbedder(dim=256, n=3)

    def sim(a: str, b: str) -> float:
        return float(embedder.embed(canonical_key(a)) @ embedder.embed(canonical_key(b)))

    AUDIT_Q = "What is the retention period for audit logs on the enterprise plan?"
    AUDIT_A = "Audit logs are retained for 400 days on the enterprise plan."
    AUDIT_PARA = "What is the retention period for audit logs in the enterprise plan?"
    PASSWORD_Q, PASSWORD_A = "How do I reset my password?", "Use the Forgot password link."

    # 1. Exact tier: casing, punctuation and spacing are canonicalised away.
    cache = SemanticCache(embedder)
    cache.put(PASSWORD_Q, PASSWORD_A)
    assert cache.get("  how do i RESET my password ") == PASSWORD_A
    assert (cache.stats.exact_hits, cache.stats.semantic_hits) == (1, 0)

    # 2. A paraphrase above the threshold hits the semantic tier.
    cache.put(AUDIT_Q, AUDIT_A, tags=("doc:42",))
    assert sim(AUDIT_Q, AUDIT_PARA) > 0.92          # the pair really is that close
    assert cache.get(AUDIT_PARA) == AUDIT_A and cache.stats.semantic_hits == 1

    # 3. A distant query misses instead of serving the nearest thing available.
    assert cache.get("What is the boiling point of water at sea level?") is None
    assert cache.stats.misses == 1 and abs(cache.stats.hit_rate - 2 / 3) < 1e-12

    # 4. The threshold is the precision/recall knob. One crafted pair, two
    #    settings: the strings barely move, one word flips the answer.
    FREE_Q = "Does the free plan include API access?"
    PAID_Q = "Does the paid plan include API access?"
    FREE_A = "No, API access starts on the Pro plan."
    assert 0.80 < sim(FREE_Q, PAID_Q) < 0.92
    strict = SemanticCache(embedder, threshold=0.92)
    strict.put(FREE_Q, FREE_A)
    assert strict.get(PAID_Q) is None and strict.stats.misses == 1   # refuses it
    lenient = SemanticCache(embedder, threshold=0.80)                # serves it: recall
    lenient.put(FREE_Q, FREE_A)                                      # bought with a
    assert lenient.get(PAID_Q) == FREE_A and lenient.stats.semantic_hits == 1  # wrong answer

    # 5. TTL expiry on an advanced fake clock, in BOTH tiers.
    clock = FakeClock()
    ttl_cache = SemanticCache(embedder, ttl=60.0, clock=clock)
    ttl_cache.put(AUDIT_Q, AUDIT_A)
    ttl_cache.put(PASSWORD_Q, PASSWORD_A)
    clock.advance(59.0)
    assert ttl_cache.get(AUDIT_Q) == AUDIT_A        # still inside the window
    clock.advance(2.0)
    assert ttl_cache.get(PASSWORD_Q) is None        # the exact path honours expiry
    assert ttl_cache.get(AUDIT_PARA) is None        # and so does the vector search
    assert len(ttl_cache) == 0
    ttl_cache.put(AUDIT_Q, AUDIT_A)
    clock.advance(40.0)
    ttl_cache.put(AUDIT_Q, AUDIT_A)                 # a rewrite re-arms the TTL
    clock.advance(40.0)
    assert ttl_cache.get(AUDIT_Q) == AUDIT_A        # would be dead on the old one

    # 6. LRU evicts the least recently USED, not the least recently inserted.
    #    Exact hit, semantic hit and rewrite all count as uses.
    WATER_Q = "What is the boiling point of water?"
    REGIONS_Q = "Which regions support GPU inference?"
    COST_Q = "How much does the enterprise plan cost?"
    lru = SemanticCache(embedder, capacity=3)
    lru.put(PASSWORD_Q, "A")
    lru.put(WATER_Q, "B")
    lru.put(AUDIT_Q, "C")
    assert lru.get(PASSWORD_Q) == "A"               # exact hit on the oldest write
    lru.put(COST_Q, "D")                            # evicts WATER, not PASSWORD
    assert len(lru) == 3 and lru.get(WATER_Q) is None
    assert lru.get(PASSWORD_Q) == "A"               # survives: recently used
    assert lru.get(AUDIT_PARA) == "C"               # a semantic hit is a use too,
    lru.put(REGIONS_Q, "E")                         # so this evicts COST, not AUDIT
    assert lru.get(AUDIT_Q) == "C" and lru.get(COST_Q) is None
    lru.put(PASSWORD_Q, "A2")                       # and so is a rewrite,
    lru.put("Where can I download the SDK?", "F")   # so this evicts REGIONS
    assert lru.get(PASSWORD_Q) == "A2" and lru.get(REGIONS_Q) is None

    # 7. Tag invalidation drops exactly the tagged entries. The paraphrase probe is
    #    the point: forget the vector store and the cache keeps answering from a
    #    document version that no longer says that.
    rag = SemanticCache(embedder)
    rag.put(AUDIT_Q, AUDIT_A, tags=("doc:42", "tenant:acme"))
    rag.put("Who signs off on audit log retention changes?", "The security lead.",
            tags=("doc:42",))
    rag.put(WATER_Q, "100 C at sea level.", tags=("doc:7",))
    rag.put(PASSWORD_Q, PASSWORD_A)                 # untagged, must survive
    assert rag.invalidate("doc:42") == 2 and len(rag) == 2
    assert rag.get(AUDIT_Q) is None and rag.get(AUDIT_PARA) is None
    assert rag.get(WATER_Q) == "100 C at sea level." and rag.get(PASSWORD_Q) == PASSWORD_A
    assert rag.invalidate("doc:42") == 0 and rag.invalidate("doc:7") == 1  # idempotent

    print("All tests passed.")
```

## Challenge 17 - 17_hybrid_search_and_rerank.py

Source: [17_hybrid_search_and_rerank.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/17_hybrid_search_and_rerank.py)

```python
"""Challenge 17 - Hybrid Search: BM25, Reciprocal Rank Fusion, MMR (Medium)

PROBLEM
-------
Dense retrieval tends to miss exact identifiers (error codes, SKUs, function
names). Lexical retrieval misses paraphrases. Hybrid search runs both and
fuses the results. Implement the three pieces.

1. bm25_scores(query_tokens, corpus_tokens, k1=1.5, b=0.75) -> np.ndarray
   Okapi BM25 over pre-tokenized documents, one score per document:
       score(d) = sum_t idf(t) * tf(t,d) * (k1 + 1)
                  / (tf(t,d) + k1 * (1 - b + b * len(d) / avgdl))
       idf(t) = ln(1 + (N - df(t) + 0.5) / (df(t) + 0.5))   non-negative form
   Unseen terms contribute nothing, a term repeated in the query counts once,
   b controls length normalization, k1 sets how fast tf saturates.

2. reciprocal_rank_fusion(rankings, k=60) -> list[int]
   Fuse ranked id lists from independent retrievers, ranks counting from 1:
       rrf(d) = sum over lists of 1 / (k + rank(d))
   A document missing from a list contributes nothing from that list. Return
   doc ids best first, ties broken by id so the output is deterministic.

3. mmr(query_vec, doc_vecs, candidate_ids, lambda_=0.5, k=5) -> list[int]
   Maximal Marginal Relevance re-ranking. Greedily pick the candidate that
   maximises, until k are chosen:
       lambda_ * sim(q, d) - (1 - lambda_) * max sim(d, s) over selected s
   Rows of doc_vecs are L2-normalized, so sim is a dot product. The first pick
   has an empty selected set and falls back to pure query similarity.

The dense side reuses the hashed n-gram embedder from the semantic search
challenge, so the whole thing runs on numpy alone.

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- Why the "+ 1" idf variant matters: the classic Robertson idf goes negative
  once a term is in more than half the corpus, so containing it can rank a
  document below one that does not.
- What the knobs do. b=0 switches length normalization off, and tf saturates at
  idf * (k1 + 1) however often a term repeats, unlike cosine over raw counts.
- That RRF fuses ranks, not scores: a BM25 score of 3.0 and a cosine of 0.4 are
  not comparable, and any weighted sum re-scores the corpus the moment either
  scorer is recalibrated. k damps each list's head, so a small k lets one
  rank-1 vote dominate while k=60 (the value from Cormack et al., 2009)
  rewards consensus. RRF is the zero-tuning default, not the ceiling: with
  labelled queries, a tuned convex combination of normalised scores can beat
  it, at the cost of re-tuning whenever a scorer changes.
- That MMR is greedy, trades relevance against redundancy, and collapses to
  plain top-k at lambda_=1.0, which is the cheapest way to test it.
Common mistakes: idf that can go negative; forgetting avgdl so long documents
win; recomputing document frequency per document instead of once per term; RRF
summing similarities instead of reciprocal ranks; MMR measuring redundancy
against the mean of the selected set rather than the max, which lets a cluster
in by attrition. Follow-ups: weighted RRF when one retriever is stronger; a
cross-encoder second stage over the fused top-50, and its latency budget;
per-field BM25 weights (BM25F); learned sparse retrieval such as SPLADE as the
lexical leg; whether MMR runs before or after the reranker, and which
relevance score it should then use.
"""

import math
import re
import zlib
from collections import Counter, defaultdict

import numpy as np


class HashedNGramEmbedder:
    """Deterministic mock embedding: hashed character n-grams, L2-normalized."""

    def __init__(self, dim: int = 256, n: int = 3):
        self.dim, self.n = dim, n

    def embed(self, text: str) -> np.ndarray:
        text = f" {' '.join(text.lower().split())} "   # normalize, mark boundaries
        vec = np.zeros(self.dim)
        for i in range(max(len(text) - self.n + 1, 0)):
            h = zlib.crc32(text[i:i + self.n].encode("utf-8"))  # stable across runs
            vec[h % self.dim] += 1.0 if (h >> 31) & 1 else -1.0
        norm = np.linalg.norm(vec)
        return vec / norm if norm > 0 else vec

    def embed_batch(self, texts: list[str]) -> np.ndarray:
        return np.stack([self.embed(t) for t in texts])


def tokenize(text: str) -> list[str]:
    """Lowercase alphanumeric runs. No stemming, which is the point of test 2b."""
    return re.findall(r"[a-z0-9]+", text.lower())


def bm25_idf(n_docs: int, df: int) -> float:
    """Non-negative inverse document frequency, as used by Lucene."""
    return math.log(1.0 + (n_docs - df + 0.5) / (df + 0.5))


def bm25_scores(query_tokens: list[str], corpus_tokens: list[list[str]],
                k1: float = 1.5, b: float = 0.75) -> np.ndarray:
    n_docs = len(corpus_tokens)
    if n_docs == 0:
        return np.zeros(0)
    lengths = np.array([len(doc) for doc in corpus_tokens], dtype=float)
    avgdl = float(lengths.mean())
    counts = [Counter(doc) for doc in corpus_tokens]
    # The length factor carries no term, so hoist it out of the term loop.
    norm = k1 * (1 - b + b * (lengths / avgdl if avgdl > 0 else np.ones(n_docs)))
    scores = np.zeros(n_docs)
    for term in dict.fromkeys(query_tokens):        # dedupe, insertion ordered
        df = sum(1 for c in counts if term in c)
        if df == 0:
            continue                                # unseen term adds nothing
        tf = np.array([c.get(term, 0) for c in counts], dtype=float)
        scores += bm25_idf(n_docs, df) * tf * (k1 + 1) / (tf + norm)
    return scores


def rank_by_score(scores: np.ndarray) -> list[int]:
    """Doc ids a retriever would return: positive scores only, best first."""
    # A zero BM25 score means no query term hit the posting list, so the
    # document was never retrieved and must not enter the fusion at all.
    order = sorted(range(len(scores)), key=lambda i: (-scores[i], i))
    return [i for i in order if scores[i] > 0]


def reciprocal_rank_fusion(rankings: list[list[int]], k: int = 60) -> list[int]:
    fused: dict[int, float] = defaultdict(float)
    for ranking in rankings:
        for rank, doc_id in enumerate(ranking, start=1):
            fused[doc_id] += 1.0 / (k + rank)
    return sorted(fused, key=lambda doc_id: (-fused[doc_id], doc_id))


def mmr(query_vec: np.ndarray, doc_vecs: np.ndarray, candidate_ids: list[int],
        lambda_: float = 0.5, k: int = 5) -> list[int]:
    if not 0.0 <= lambda_ <= 1.0:
        raise ValueError("lambda_ must be in [0, 1]")
    cands = list(candidate_ids)
    k = min(k, len(cands))
    if k == 0:
        return []
    vecs = doc_vecs[cands]
    sim_q = vecs @ query_vec          # relevance, computed once
    sim_dd = vecs @ vecs.T            # redundancy, computed once
    selected: list[int] = []          # positions within `cands`
    remaining = list(range(len(cands)))
    while len(selected) < k:
        if not selected:
            objective = sim_q[remaining]         # empty max term, pure relevance
        else:
            redundancy = sim_dd[np.ix_(remaining, selected)].max(axis=1)
            objective = lambda_ * sim_q[remaining] - (1 - lambda_) * redundancy
        best = remaining[int(np.argmax(objective))]   # argmax breaks ties leftward
        selected.append(best)
        remaining.remove(best)
    return [cands[pos] for pos in selected]


# A support knowledge base. Doc 0 is the only page for E4021, doc 1 is a decoy
# an n-gram embedder loves, doc 6 answers the throttling question in words that
# query never uses, and docs 12 to 14 are near-duplicates of each other.
CORPUS = [
    "E4021 is the error you get when one uploaded file is larger than the limit "
    "your plan allows for a single upload.",
    "Errors and codes E4020 and E4022 are reserved and never sent to clients.",
    "Every failed response carries a machine readable code and a request id you "
    "can quote in a support ticket.",
    "The status code alone rarely explains a failure, so read the message next to it.",
    "Our reference table maps each code prefix to the team that owns it.",
    "The log rotates daily, which keeps an error hunt from becoming an archaeology dig.",
    "The client throttles each retry so a flaky upload never floods the server.",
    "Exponential backoff spreads repeated calls out over a widening window.",
    "Set a per-file size limit in the console before you enable public sharing.",
    "Streaming a response token by token cuts the time to first byte.",
    "Batch small calls together to stay under the per-minute quota.",
    "A code review is required before any change reaches the release branch.",
    "Rotate your API key from the dashboard every ninety days.",
    "Rotate your API key from the dashboard every 90 days.",
    "Rotate the API key from the dashboard at least every ninety days.",
]


if __name__ == "__main__":
    EMBEDDER = HashedNGramEmbedder(dim=256, n=3)
    CORPUS_TOKENS = [tokenize(doc) for doc in CORPUS]
    DOC_VECS = EMBEDDER.embed_batch(CORPUS)
    GOLD_CODE, DECOY, GOLD_PARAPHRASE, DUPES = 0, 1, 6, {12, 13, 14}

    # 1. BM25 against the formula written out by hand.
    tiny = [["a", "b"], ["a", "a", "c", "d"]]
    k1, b, avgdl = 1.5, 0.75, 3.0
    idf_a = math.log(1 + (2 - 2 + 0.5) / (2 + 0.5))
    assert np.allclose(bm25_scores(["a"], tiny), [
        idf_a * 1 * (k1 + 1) / (1 + k1 * (1 - b + b * 2 / avgdl)),
        idf_a * 2 * (k1 + 1) / (2 + k1 * (1 - b + b * 4 / avgdl))])
    assert np.all(bm25_scores(["zzz"], tiny) == 0.0)               # unseen term
    # A term repeated in the query is one clause, not two.
    assert np.allclose(bm25_scores(["a", "a"], tiny), bm25_scores(["a"], tiny))

    # idf stays non-negative for a term in every document, so containing the term
    # is never worse than lacking it. Robertson idf here is log(0.5 / 3.5) < 0.
    universal = [["the", "error", "log"], ["the", "code"], ["the", "quota", "the"]]
    assert bm25_idf(3, 1) > bm25_idf(3, 2) > bm25_idf(3, 3) > 0.0
    assert np.all(bm25_scores(["the"], universal) > bm25_scores(["gone"], universal))

    # Length normalization, and term frequency saturating at idf * (k1 + 1).
    pair = [["x", "y"], ["x"] + ["y"] * 9]
    same_tf, flat = bm25_scores(["x"], pair), bm25_scores(["x"], pair, b=0.0)
    assert same_tf[0] > same_tf[1] and abs(flat[0] - flat[1]) < 1e-12
    once, many = bm25_scores(["x"], [["x"]])[0], bm25_scores(["x"], [["x"] * 50])[0]
    assert once < many < bm25_idf(1, 1) * (k1 + 1) and many < 50 * once

    # 2. The argument for hybrid search, on one corpus. Exact identifier: BM25
    #    wins on a rare token, the embedder is fooled by the neighbouring code
    #    numbers in doc 1 and ranks the gold page second.
    lex = bm25_scores(tokenize("error code E4021"), CORPUS_TOKENS)
    dense = DOC_VECS @ EMBEDDER.embed("error code E4021")
    lex_rank, dense_rank = rank_by_score(lex), rank_by_score(dense)
    assert lex_rank[0] == GOLD_CODE and lex[GOLD_CODE] > 1.5 * lex[lex_rank[1]]
    assert dense_rank[0] == DECOY and dense_rank[1] == GOLD_CODE
    assert reciprocal_rank_fusion([lex_rank, dense_rank])[0] == GOLD_CODE

    # Pure paraphrase: "throttling retried uploads" shares no token with any
    # document, so BM25 retrieves nothing, while the embedder still matches
    # throttles / retry / upload on character n-grams. RRF wins both ways.
    lex_p = bm25_scores(tokenize("throttling retried uploads"), CORPUS_TOKENS)
    dense_p = rank_by_score(DOC_VECS @ EMBEDDER.embed("throttling retried uploads"))
    assert np.all(lex_p == 0.0) and rank_by_score(lex_p) == []
    assert dense_p[0] == GOLD_PARAPHRASE
    assert reciprocal_rank_fusion([rank_by_score(lex_p), dense_p])[0] == GOLD_PARAPHRASE

    # 3. RRF reads ranks, so a monotone rescaling of either scorer leaves the
    #    fusion untouched. A raw score sum does not survive the same treatment.
    baseline = reciprocal_rank_fusion([lex_rank, dense_rank])
    scaled_lex = rank_by_score(np.sqrt(lex) * 100.0)     # monotone, fixes zero
    scaled_dense = rank_by_score(dense ** 3)             # monotone, sign preserving
    for two_lists in ([scaled_lex, dense_rank], [lex_rank, scaled_dense],
                      [scaled_lex, scaled_dense]):
        assert reciprocal_rank_fusion(two_lists) == baseline
    assert int(np.argmax(lex + dense)) == GOLD_CODE
    assert int(np.argmax(lex + 100 * dense)) == DECOY    # same ranks, wrong answer

    # 4. RRF arithmetic: agreement beats one strong vote, and k decides how much
    #    the head of each list is favoured.
    lists = [[0, 1, 2, 3, 4], [4, 1, 3, 2, 0]]
    assert reciprocal_rank_fusion(lists) == [1, 0, 4, 2, 3]   # 1/62+1/62 > 1/61+1/65
    assert reciprocal_rank_fusion(lists, k=0)[0] == 0         # 1/1+1/5 dominates
    assert reciprocal_rank_fusion(lists, k=0).index(1) == 2   # consensus demoted
    assert reciprocal_rank_fusion([[7], []]) == [7] and reciprocal_rank_fusion([]) == []

    # 5. MMR on the same corpus. Docs 12 to 14 state one fact three ways, so
    #    plain top-k spends the whole context window on it. lambda_=1.0 drops the
    #    redundancy term and must reproduce that top-k exactly.
    key_query = EMBEDDER.embed("how often should I rotate the api key")
    candidates, sims = list(range(len(CORPUS))), DOC_VECS @ key_query
    plain_top3 = sorted(candidates, key=lambda i: (-sims[i], i))[:3]
    assert set(plain_top3) == DUPES
    assert mmr(key_query, DOC_VECS, candidates, lambda_=1.0, k=3) == plain_top3

    # lambda_=0.0 optimises for diversity alone: one member of the cluster, then
    # the documents least like it. lambda_=0.5 still leads with the best match.
    diverse = mmr(key_query, DOC_VECS, candidates, lambda_=0.0, k=3)
    assert len(set(diverse) & DUPES) == 1 and len(set(diverse)) == 3
    balanced = mmr(key_query, DOC_VECS, candidates, lambda_=0.5, k=3)
    assert balanced[0] == plain_top3[0] and len(set(balanced) & DUPES) == 1

    # 6. Redundancy is a max over the selected set, not a mean. Unit rows: doc 3
    #    duplicates doc 0 (cosine 0.9) but is unlike the rest, while doc 4 is
    #    mildly similar to all three picks. max rejects doc 3, a mean would not.
    geo = np.array([[1.0, 0, 0, 0], [0, 1.0, 0, 0], [0, 0, 1.0, 0],
                    [0.9, 0, 0, math.sqrt(0.19)],
                    [0.35, 0.35, 0.35, math.sqrt(1 - 3 * 0.35 ** 2)]])
    assert mmr(geo[0], geo, [0, 1, 2, 3, 4], lambda_=0.0, k=4) == [0, 1, 2, 4]

    # 7. Candidate set respected, k clamped, lambda_ validated.
    subset = mmr(key_query, DOC_VECS, [1, 3, 5], lambda_=0.5, k=2)
    assert set(subset) <= {1, 3, 5} and len(subset) == 2
    assert len(mmr(key_query, DOC_VECS, [0, 3], k=9)) == 2
    assert mmr(key_query, DOC_VECS, [], k=3) == []
    try:
        mmr(key_query, DOC_VECS, candidates, lambda_=1.5); assert False
    except ValueError:
        pass

    print("All tests passed.")
```

## Challenge 18 - 18_constrained_json_decoding.py

Source: [18_constrained_json_decoding.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/18_constrained_json_decoding.py)

```python
"""Challenge 18 - Constrained JSON Decoding with a Schema Walker (Hard)

PROBLEM
-------
Force a model to emit schema-conforming JSON by masking the logits at every
decoding step, so only grammatically valid tokens survive. The vocabulary is
character level, 42 tokens: digits 0-9, lowercase a-z (which also spell the
pieces of `true` and `false`), the characters " { } : , and one EOS token.

Implement:
    SchemaWalker(schema, max_str_len=8, max_int_digits=4)
        `schema` is flat, e.g. {"name": "string", "age": "integer",
        "active": "boolean"}, and the walker accepts exactly
            {"<key1>":<value1>,...,"<keyN>":<valueN>}<EOS>
        keys in schema order, no whitespace, string values of 1..max_str_len
        alphanumeric characters, integers with no leading zeros past a bare 0,
        booleans spelled one character at a time.
        allowed_next() -> set[int]  ids that keep a complete document
                                    reachable, empty only after EOS
        advance(token_id) -> None   consume a token, ValueError if illegal
    mask_logits(logits, allowed) -> np.ndarray
        copy of `logits` with disallowed entries at -inf, input untouched
    constrained_decode(model_fn, walker, max_len=64, rng=None) -> list[int]
        `model_fn(prefix_ids) -> np.ndarray` of shape (VOCAB_SIZE,). Sample from
        softmax(mask_logits(logits, walker.allowed_next())), advance, stop on
        EOS or max_len.

numpy and the standard library only. Mask the logits before the softmax, never
the probabilities after it.

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- The grammar is the decoder. A flat schema is a regular language, so a DFA is
  enough, and so is any non-recursive schema with bounded nesting (it unrolls
  into a bigger regex). Recursive schemas and arbitrary JSON are not: matching
  arbitrarily deep braces needs a stack, so engines such as XGrammar and
  llguidance run a pushdown automaton or an Earley-style parser, while
  regex-first designs compile the regular parts to a DFA.
- Constrained decoding shifts the distribution. Renormalising onto the allowed
  set gives the model's conditional given validity, which is not its belief
  about good content: forcing a key order it did not want, or truncating a
  field, pushes it into low-probability regions and can hurt quality (reported
  mostly on reasoning tasks, and the evidence is mixed). Describing the schema
  in the prompt as well as masking keeps the two closer, and putting a free
  text reasoning field before the answer fields gives the model room to think.
- Cost awareness. The mask is a vocabulary-sized boolean per step, and at 100k+
  vocabularies rebuilding it per token is a visible slice of the step budget.
  Production systems cache masks per parser state, precompute the
  token-to-state transitions offline, and compute the next mask on the CPU
  while the GPU runs the forward pass, so the hot path is a lookup.
Common mistakes: masking after the softmax without renormalising, so the
probabilities no longer sum to 1; using 0.0 instead of -inf, which leaves
disallowed tokens weight exp(0) = 1; dead states, where a legal prefix has no
legal continuation, every logit is -inf and the softmax is NaN; allowing EOS
anywhere, so the model can stop mid-object; letting an integer field open with
a quote because the value grammar is not keyed off the declared type.
Follow-ups: nested objects and arrays with a state stack; regex-constrained
fields; multi-character (BPE) tokens, where one token straddles a grammar
boundary so the mask must be built over token strings; measuring the KL between
the constrained and unconstrained distributions to price the quality cost; why
"JSON mode" (any valid JSON) is weaker than schema-constrained structured
output, and what a hosted API still cannot guarantee (semantic correctness,
values that pass business rules).
"""

import copy
import json
from typing import Callable, Iterable

import numpy as np

# ------------------------------------------------------------------ vocabulary

_STRUCTURAL = ['"', "{", "}", ":", ","]
VOCAB: list[str] = ([str(d) for d in range(10)]
                    + [chr(c) for c in range(ord("a"), ord("z") + 1)]
                    + _STRUCTURAL + ["<eos>"])
TOKEN_TO_ID: dict[str, int] = {tok: i for i, tok in enumerate(VOCAB)}
VOCAB_SIZE = len(VOCAB)

EOS = TOKEN_TO_ID["<eos>"]
QUOTE, LBRACE, RBRACE, COLON, COMMA = (TOKEN_TO_ID[c] for c in _STRUCTURAL)
DIGITS = frozenset(TOKEN_TO_ID[str(d)] for d in range(10))
LETTERS = frozenset(TOKEN_TO_ID[chr(c)] for c in range(ord("a"), ord("z") + 1))
STR_CHARS = DIGITS | LETTERS


def decode_tokens(ids: Iterable[int]) -> str:
    return "".join("" if i == EOS else VOCAB[i] for i in ids)


def encode_text(text: str) -> list[int]:
    return [TOKEN_TO_ID[c] for c in text]


# ------------------------------------------------------------------ schema walker


class SchemaWalker:
    """DFA over a flat JSON schema: which token ids keep the output valid."""

    def __init__(self, schema: dict[str, str], max_str_len: int = 8,
                 max_int_digits: int = 4) -> None:
        bad_type = any(t not in ("string", "integer", "boolean") for t in schema.values())
        bad_key = any(not k or any(TOKEN_TO_ID.get(c, -1) not in LETTERS for c in k)
                      for k in schema)
        if not schema or bad_type or bad_key:
            raise ValueError("need lowercase keys and string/integer/boolean types")
        self.schema, self.keys = dict(schema), list(schema)
        self.max_str_len, self.max_int_digits = max_str_len, max_int_digits
        self.reset()

    def reset(self) -> None:
        self.state = "start"   # position in the grammar
        self.field = 0         # index into self.keys
        self.pos = 0           # offset inside a key or a boolean literal
        self.count = 0         # characters emitted in the current value
        self.literal = ""      # boolean literal committed to by its first char
        self.zero = False      # the integer value opened with a bare 0
        self.tokens: list[int] = []

    def state_key(self) -> tuple:
        """Identity of the DFA state, ignoring the token history."""
        return (self.state, self.field, self.pos, self.count, self.literal, self.zero)

    @property
    def done(self) -> bool:
        return self.state == "done"

    def allowed_next(self) -> set[int]:
        s = self.state
        # After a value: a comma if fields remain, otherwise the closing brace.
        sep = {COMMA} if self.field < len(self.keys) - 1 else {RBRACE}
        if s == "start":
            return {LBRACE}
        if s in ("key_quote", "str_open"):
            return {QUOTE}
        if s == "key_chars":
            key = self.keys[self.field]
            return {TOKEN_TO_ID[key[self.pos]]} if self.pos < len(key) else {QUOTE}
        if s == "colon":
            return {COLON}
        if s == "str_body":
            chars = STR_CHARS if self.count < self.max_str_len else set()
            return set(chars) | ({QUOTE} if self.count else set())  # no empty strings
        if s == "int_body":
            more = self.count < self.max_int_digits and not self.zero
            return (set(DIGITS) if self.count == 0 or more else set()) | (
                sep if self.count else set())
        if s == "bool_body":
            if not self.literal:
                return {TOKEN_TO_ID["t"], TOKEN_TO_ID["f"]}
            return ({TOKEN_TO_ID[self.literal[self.pos]]}
                    if self.pos < len(self.literal) else sep)
        if s == "sep":
            return sep
        return {EOS} if s == "end" else set()   # "done": nothing follows EOS

    def advance(self, token_id: int) -> None:
        if token_id not in self.allowed_next():
            raise ValueError(f"token {VOCAB[token_id]!r} illegal in state {self.state!r}")
        self.tokens.append(token_id)
        s, closing = self.state, token_id == QUOTE
        if s in ("start", "key_quote"):
            self.state, self.pos = "key_chars" if s == "key_quote" else "key_quote", 0
        elif s == "key_chars":
            self.state, self.pos = ("colon", 0) if closing else (s, self.pos + 1)
        elif s == "colon":
            self.state = {"string": "str_open", "integer": "int_body",
                          "boolean": "bool_body"}[self.schema[self.keys[self.field]]]
            self.count, self.pos, self.literal, self.zero = 0, 0, "", False
        elif s == "str_open":
            self.state = "str_body"
        elif s == "str_body":
            self.state, self.count = ("sep", 0) if closing else (s, self.count + 1)
        elif s == "int_body":
            if token_id in DIGITS:
                self.zero = self.count == 0 and token_id == TOKEN_TO_ID["0"]
                self.count += 1
            else:
                self._separator(token_id)
        elif s == "bool_body":
            if not self.literal:
                self.literal = "true" if token_id == TOKEN_TO_ID["t"] else "false"
                self.pos = 1
            elif self.pos < len(self.literal):
                self.pos += 1
            else:
                self._separator(token_id)
        elif s == "sep":
            self._separator(token_id)
        elif s == "end":
            self.state = "done"

    def _separator(self, token_id: int) -> None:
        self.count, self.pos, self.literal, self.zero = 0, 0, "", False
        if token_id == COMMA:
            self.field, self.state = self.field + 1, "key_quote"
        else:
            self.state = "end"


# ------------------------------------------------------------------ masked sampling


def mask_logits(logits: np.ndarray, allowed: Iterable[int]) -> np.ndarray:
    out = np.array(logits, dtype=np.float64, copy=True)
    keep = np.zeros(out.shape, dtype=bool)
    for token_id in allowed:
        keep[token_id] = True
    out[~keep] = -np.inf
    return out


def softmax(x: np.ndarray) -> np.ndarray:
    finite = x[np.isfinite(x)]
    if finite.size == 0:
        raise ValueError("every token is masked out: the walker is in a dead state")
    e = np.exp(x - finite.max())                # exp(-inf) is exactly 0.0
    return e / e.sum()


def constrained_decode(model_fn: Callable[[list[int]], np.ndarray], walker: SchemaWalker,
                       max_len: int = 64,
                       rng: np.random.Generator | None = None) -> list[int]:
    rng = np.random.default_rng(0) if rng is None else rng
    out: list[int] = []
    for _ in range(max_len):
        allowed = walker.allowed_next()
        if not allowed:
            break
        probs = softmax(mask_logits(np.asarray(model_fn(out), dtype=np.float64), allowed))
        token_id = int(rng.choice(VOCAB_SIZE, p=probs))
        out.append(token_id)
        walker.advance(token_id)
        if token_id == EOS:
            break
    return out


if __name__ == "__main__":
    SCHEMA = {"name": "string", "age": "integer", "active": "boolean"}
    WANT = {"string": str, "integer": int, "boolean": bool}

    def conforms(text: str) -> bool:
        """Parses as JSON, keys in schema order, values of the declared types."""
        try:
            pairs = json.loads(text, object_pairs_hook=list)
        except Exception:
            return False
        return (isinstance(pairs, list) and [k for k, _ in pairs] == list(SCHEMA)
                # bool subclasses int, so compare the exact type.
                and all(type(v) is WANT[t] for (_, v), t in zip(pairs, SCHEMA.values())))

    def is_json(text: str) -> bool:
        try:
            json.loads(text)
        except Exception:
            return False
        return True

    def noise_model(seed: int) -> Callable[[list[int]], np.ndarray]:
        gen = np.random.default_rng(seed)
        return lambda prefix: gen.uniform(-5.0, 5.0, VOCAB_SIZE)

    def walk(prefix: str, schema: dict = SCHEMA, **kw) -> SchemaWalker:
        walker = SchemaWalker(schema, **kw)
        for token_id in encode_text(prefix):
            walker.advance(token_id)
        return walker

    # 1. THE KILLER TEST: pure noise in, schema-conforming JSON out. The same
    #    sampler on the same seeds without the mask never conforms, and its
    #    output is rarely even JSON.
    free_conforming = free_parsed = 0
    for trial in range(500):
        ids = constrained_decode(noise_model(1000 + trial), SchemaWalker(SCHEMA),
                                 max_len=64, rng=np.random.default_rng(trial))
        assert ids[-1] == EOS, f"trial {trial} hit max_len: {decode_tokens(ids)!r}"
        assert conforms(decode_tokens(ids)), f"trial {trial}: {decode_tokens(ids)!r}"
        model, rng, free = noise_model(1000 + trial), np.random.default_rng(trial), []
        while len(free) < 64 and EOS not in free:
            free.append(int(rng.choice(VOCAB_SIZE, p=softmax(model(free)))))
        free_conforming += conforms(decode_tokens(free))
        free_parsed += is_json(decode_tokens(free))
    assert free_conforming == 0, "unconstrained sampling should never hit the schema"
    assert free_parsed <= 5, "random text should almost never parse as JSON at all"

    # 2. No dead states: exhaustive walk of the DFA, every live state has a move.
    start = SchemaWalker(SCHEMA)
    seen, frontier, terminal = {start.state_key()}, [start], 0
    while frontier:
        walker = frontier.pop()
        allowed = walker.allowed_next()
        if walker.done:
            terminal += 1
            assert not allowed
            continue
        assert allowed, f"dead state: {walker.state_key()}"
        probs = softmax(mask_logits(np.zeros(VOCAB_SIZE), allowed))  # NaN if all -inf
        assert np.count_nonzero(probs) == len(allowed)
        assert abs(probs.sum() - 1.0) < 1e-12
        for token_id in allowed:
            nxt = copy.deepcopy(walker)
            nxt.advance(token_id)
            if nxt.state_key() not in seen:
                seen.add(nxt.state_key())
                frontier.append(nxt)
    assert terminal == 1 and len(seen) > 30     # the DFA really was explored

    # 3. Required keys come out in schema order, and the value grammar is keyed
    #    off the declared type: an integer field cannot open with a quote.
    letter = TOKEN_TO_ID
    for prefix, want in [
            ("", {LBRACE}),
            ('{', {QUOTE}),
            ('{"', {letter["n"]}),                        # only "name" may start
            ('{"name":"', set(STR_CHARS)),                # no empty string values
            ('{"name":"bob","', {letter["a"]}),           # then "age", not "active"
            ('{"name":"bob","age":', set(DIGITS)),        # no quote, no letter, no EOS
            ('{"name":"bob","age":0', {COMMA}),           # bare 0 cannot grow to 07
            ('{"name":"bob","age":41,"active":', {letter["t"], letter["f"]}),
            ('{"name":"bob","age":41,"active":f', {letter["a"]}),   # literal forced
            ('{"name":"bob","age":41,"active":false', {RBRACE}),
            ('{"name":"bob","age":41,"active":false}', {EOS})]:     # EOS only at the end
        assert walk(prefix).allowed_next() == want, prefix
    for prefix, bad in [('{"', "a"), ('{"name":"bob","age":', '"'), ('{"name', "}")]:
        try:
            walk(prefix).advance(TOKEN_TO_ID[bad])
            assert False, f"accepted {bad!r} after {prefix!r}"
        except ValueError:
            pass
    done = walk('{"name":"bob","age":41,"active":false}')
    done.advance(EOS)
    assert done.done and done.allowed_next() == set()

    # 4. A model desperate to stop early is still held to the schema.
    def eager_eos(prefix: list[int]) -> np.ndarray:
        logits = np.full(VOCAB_SIZE, -10.0)
        logits[EOS], logits[RBRACE] = 50.0, 40.0
        return logits

    ids = constrained_decode(eager_eos, SchemaWalker(SCHEMA),
                             rng=np.random.default_rng(7))
    assert conforms(decode_tokens(ids)) and decode_tokens(ids).startswith('{"name":"')

    # 5. Masking happens on the logits, before the softmax: the masked
    #    distribution is exactly the original conditioned on the allowed set.
    logits = np.random.default_rng(11).normal(0.0, 3.0, VOCAB_SIZE)
    allowed = sorted(walk('{"name":"a').allowed_next())
    blocked = sorted(set(range(VOCAB_SIZE)) - set(allowed))
    assert blocked, "this state must block something for the test to mean anything"
    masked_probs, full = softmax(mask_logits(logits, allowed)), softmax(logits)
    assert np.allclose(masked_probs[allowed], full[allowed] / full[allowed].sum())
    assert np.all(masked_probs[blocked] == 0.0) and abs(masked_probs.sum() - 1.0) < 1e-12
    # Zeroing probabilities after the softmax leaves an unnormalised vector; only
    # renormalising recovers the same conditional.
    post_hoc = full.copy()
    post_hoc[blocked] = 0.0
    assert post_hoc.sum() < 1.0 - 1e-6
    assert np.allclose(post_hoc / post_hoc.sum(), masked_probs)
    # Masking with 0.0 instead of -inf leaves blocked tokens weight exp(0) = 1.
    # Shown on the integer state, where only the ten digits are legal.
    int_allowed = sorted(walk('{"name":"a","age":').allowed_next())
    int_blocked = sorted(set(range(VOCAB_SIZE)) - set(int_allowed))
    flat = np.full(VOCAB_SIZE, -2.0)
    flat[TOKEN_TO_ID["7"]] = 1.0
    zeroed = flat.copy()
    zeroed[int_blocked] = 0.0
    assert softmax(zeroed)[int_blocked].sum() > 0.8   # most mass escapes the grammar
    assert softmax(mask_logits(flat, int_allowed))[int_blocked].sum() == 0.0
    before = logits.copy()
    mask_logits(logits, allowed)
    assert np.array_equal(logits, before)             # mask_logits does not mutate

    # 6. Other schemas: a lone boolean, and a tighter string budget.
    ids = constrained_decode(noise_model(3), SchemaWalker({"ok": "boolean"}),
                             max_len=32, rng=np.random.default_rng(5))
    assert decode_tokens(ids) in ('{"ok":true}', '{"ok":false}'), decode_tokens(ids)
    assert walk('{"tag":"ab', {"tag": "string"}, max_str_len=2).allowed_next() == {QUOTE}

    print("All tests passed.")
```

## Challenge 19 - 19_speculative_decoding.py

Source: [19_speculative_decoding.py](https://github.com/ombharatiya/AI-Engineer-Interview-Questions/blob/main/12-coding-challenges/19_speculative_decoding.py)

```python
"""Challenge 19 - Speculative Decoding: Draft, Verify, Accept (Hard)

PROBLEM
-------
A small draft model proposes gamma tokens, the large target model verifies all
of them in one forward pass, and the accept/reject rule keeps the output
distribution exactly equal to the target's. Implement it, then prove by test
that it is lossless. Both models here are seeded probability tables, so the
tests are deterministic:
    draft_probs_fn(prefix) -> array (V,), one sequential step
    target_probs_fn(prefix, continuation) -> array (len(continuation) + 1, V),
        ONE forward pass scoring every position at once: row i is the target's
        distribution for the token following prefix + continuation[:i]

Implement:

    draft_tokens(draft_probs_fn, prefix, gamma, rng) -> (tokens, q_probs)
        sample gamma tokens autoregressively from the draft, returning the
        tokens and the distribution used at each position (keep them:
        re-running the draft to recover q defeats the point)

    speculative_step(target_probs_fn, draft_probs_fn, prefix, gamma, rng)
        -> (accepted_tokens, n_target_calls)
        - draft gamma tokens, then call the target exactly once
        - accept each drafted x_i, in order, with prob min(1, p_i(x_i)/q_i(x_i))
        - on the first rejection emit one token from the residual
          norm(max(p_i - q_i, 0)) and stop, discarding the rest of the draft
        - if all gamma are accepted, emit a bonus token from p_gamma, which
          that same forward pass already paid for
        - output length is n_accepted + 1, always in [1, gamma + 1], and
          n_target_calls is 1 for any gamma, gamma = 0 included (that case
          degenerates to plain autoregressive sampling)

    residual_distribution(p, q) -> array (V,)
        max(p - q, 0) renormalised, falling back to p if the residual mass is
        zero (unreachable after a real rejection, but do not divide by zero)

INTERVIEW NOTES
---------------
A strong solution demonstrates:
- WHY it is lossless, in one line. P(emit t at the drafted position)
  = q(t) * min(1, p(t)/q(t)) + P(reject) * residual(t) = min(p(t), q(t))
  + (p(t) - q(t))+ = p(t), since P(reject) is exactly sum_t (p(t) - q(t))+,
  the normaliser the residual divides by. No approximation, no quality knob.
- WHY it is a memory-bandwidth win, not a FLOPs win. Batch-1 decoding streams
  every weight from HBM to produce one token, roughly one multiply-accumulate
  per weight loaded, so the arithmetic units idle while memory works. Verifying
  gamma + 1 positions in one pass reads those weights once and does gamma + 1
  times the arithmetic on them: total FLOPs go UP (rejected drafts are wasted
  work), wall-clock latency goes down.
- The crossover where it stops paying. With i.i.d. acceptance rate a, expected
  output per step is (1 - a^(gamma+1)) / (1 - a), saturating in gamma while
  draft cost stays linear in it, so there is an optimal gamma per model pair.
  Raising the batch size makes the target pass compute-bound, the spare
  arithmetic disappears and the wasted work becomes real time: a latency
  optimisation for small-batch serving that can cut throughput on a saturated
  server. The exception is long context, where KV-cache reads keep even large
  batches memory-bound and speculation can pay again. Too big a draft pays its
  own latency gamma times per step; too weak a draft drives a towards zero.
  Serving engines therefore tune gamma per workload or adapt it at runtime.
Common mistakes: resampling from p rather than the residual after a rejection
(nothing crashes, output silently drifts towards what the draft over-proposes);
accepting on argmax agreement, defensible only at temperature 0 and still
biased once you sample; forgetting the bonus token; not rolling back BOTH KV
caches past the rejected position; measuring the win in FLOPs.
Follow-ups: tree or multi-candidate drafting; n-gram or prompt-lookup drafting
with no draft model at all; self-speculation via early-exit layers; draft
heads on the target's own hidden states (Medusa, EAGLE) and multi-token
prediction heads trained with the model (DeepSeek-V3), both of which often
replace a separate draft model in production; lenient acceptance
thresholds that buy speed by giving up exactness; ragged batching when
sequences accept different numbers of tokens. References: Leviathan et
al., 2023, "Fast Inference from Transformers via Speculative Decoding"; Chen
et al., 2023, "Accelerating Large Language Model Decoding with Speculative
Sampling".
"""

from typing import Callable, Sequence

import numpy as np

Probs = np.ndarray
DraftFn = Callable[[Sequence[int]], Probs]
TargetFn = Callable[[Sequence[int], Sequence[int]], Probs]


# ----------------------------------------------------------------- primitives

def sample_token(probs: Probs, rng: np.random.Generator) -> int:
    """Inverse-CDF categorical sample: cheaper and more predictable than choice()."""
    idx = int(np.searchsorted(np.cumsum(probs), rng.random(), side="right"))
    return min(idx, probs.shape[0] - 1)  # guard against a cumsum ending at 1-eps


def residual_distribution(p: Probs, q: Probs) -> Probs:
    """norm(max(p - q, 0)): the mass the target still owes after the draft's share."""
    residual = np.clip(p - q, 0.0, None)
    total = residual.sum()
    if total <= 0.0:  # p == q, so no rejection can reach here; stay safe anyway
        return np.asarray(p, dtype=float) / np.sum(p)
    return residual / total


class TableModel:
    """Toy autoregressive model: next-token distribution keyed on the last token.

    Two call protocols, because that is how the models really run: the draft
    one step at a time, the target once over a whole block.
    """

    def __init__(self, table: np.ndarray):
        self.table = table
        self.calls = 0

    @classmethod
    def random(cls, vocab_size: int, seed: int) -> "TableModel":
        logits = np.random.default_rng(seed).normal(size=(vocab_size, vocab_size))
        e = np.exp(logits - logits.max(axis=1, keepdims=True))
        return cls(e / e.sum(axis=1, keepdims=True))

    def next_probs(self, prefix: Sequence[int]) -> Probs:
        self.calls += 1
        return self.table[prefix[-1]]

    def batch_probs(self, prefix: Sequence[int], continuation: Sequence[int]) -> Probs:
        self.calls += 1  # one forward pass, however long the continuation
        return self.table[[prefix[-1], *continuation]]


def interpolate(draft: TableModel, target: TableModel, alpha: float) -> TableModel:
    """Mix a draft towards the target: alpha=0 leaves it alone, alpha=1 matches it."""
    return TableModel((1.0 - alpha) * draft.table + alpha * target.table)


# ----------------------------------------------------------------- the sampler

def draft_tokens(draft_probs_fn: DraftFn, prefix: Sequence[int], gamma: int,
                 rng: np.random.Generator) -> tuple[list[int], list[Probs]]:
    """Sample gamma tokens from the draft, keeping the distribution used at each."""
    tokens, q_probs, context = [], [], list(prefix)
    for _ in range(gamma):
        q = np.asarray(draft_probs_fn(context), dtype=float)
        tokens.append(sample_token(q, rng))
        q_probs.append(q)
        context.append(tokens[-1])  # the draft conditions on its own guesses
    return tokens, q_probs


def speculative_step(target_probs_fn: TargetFn, draft_probs_fn: DraftFn,
                     prefix: Sequence[int], gamma: int,
                     rng: np.random.Generator) -> tuple[list[int], int]:
    """One draft-and-verify round. Returns (tokens emitted, target calls used)."""
    drafted, q_probs = draft_tokens(draft_probs_fn, prefix, gamma, rng)
    p_probs = target_probs_fn(prefix, drafted)  # the single expensive call
    out: list[int] = []
    for i, token in enumerate(drafted):
        p, q = p_probs[i], q_probs[i]
        if rng.random() >= min(1.0, p[token] / q[token]):  # rejected: correct and stop
            return out + [sample_token(residual_distribution(p, q), rng)], 1
        out.append(token)
    return out + [sample_token(p_probs[gamma], rng)], 1  # bonus token, already paid for


def naive_greedy_step(target_probs_fn: TargetFn, draft_probs_fn: DraftFn,
                      prefix: Sequence[int], gamma: int,
                      rng: np.random.Generator) -> tuple[list[int], int]:
    """WRONG ON PURPOSE: accept when the draft token matches the target's argmax.

    The plausible variant candidates reach for, kept so the tests can show it
    failing the distributional check that the real rule passes."""
    drafted, _ = draft_tokens(draft_probs_fn, prefix, gamma, rng)
    p_probs = target_probs_fn(prefix, drafted)
    out: list[int] = []
    for i, token in enumerate(drafted):
        if token != int(np.argmax(p_probs[i])):
            return out + [sample_token(p_probs[i], rng)], 1
        out.append(token)
    return out + [sample_token(p_probs[gamma], rng)], 1


if __name__ == "__main__":
    VOCAB, PREFIX, GAMMA, TRIALS = 6, (0, 3), 4, 200_000
    target = TableModel.random(VOCAB, seed=1)
    base_draft = TableModel.random(VOCAB, seed=2)
    p_row, q_row = target.table[PREFIX[-1]], base_draft.table[PREFIX[-1]]

    def first_token_counts(step_fn, draft: TableModel) -> np.ndarray:
        """Histogram of the token emitted at the drafted position, gamma=1."""
        rng = np.random.default_rng(7)
        counts = np.zeros(VOCAB, dtype=np.int64)
        for _ in range(TRIALS):
            out, n_calls = step_fn(target.batch_probs, draft.next_probs, PREFIX, 1, rng)
            assert n_calls == 1 and 1 <= len(out) <= 2
            counts[out[0]] += 1  # out[1], if present, belongs to another context
        return counts

    def z_scores(counts: np.ndarray) -> np.ndarray:
        """Per-token deviation from the target distribution, in binomial sigmas."""
        return np.abs(counts - TRIALS * p_row) / np.sqrt(TRIALS * p_row * (1.0 - p_row))

    # 1. Losslessness: 200k single-token steps reproduce the TARGET distribution
    #    to within 3 sigma, even though every proposal came from the draft.
    z_spec = z_scores(first_token_counts(speculative_step, base_draft))
    assert z_spec.max() < 3.0, f"output is not target-distributed: {z_spec}"

    #    The argmax variant fails the same test by a mile, over-emitting the
    #    target's top token by exactly q(top) * (1 - p(top)).
    naive = first_token_counts(naive_greedy_step, base_draft)
    assert z_scores(naive).max() > 10.0, "naive variant should fail 3 sigma"
    top = int(np.argmax(p_row))
    assert abs(naive[top] / TRIALS - (q_row[top] + (1 - q_row[top]) * p_row[top])) < 0.01

    #    Position 1 with gamma=2 goes through accept/reject too, so it checks that
    #    row i of the target pass is paired with draft step i. Given an accepted
    #    first token x, the second must follow p(. | x) = target.table[x]. Pairing
    #    every drafted token with row 0 passes the test above and fails this one.
    rng = np.random.default_rng(29)
    obs, expect, var = np.zeros(VOCAB), np.zeros(VOCAB), np.zeros(VOCAB)
    for _ in range(60_000):
        out, _ = speculative_step(target.batch_probs, base_draft.next_probs, PREFIX, 2, rng)
        if len(out) >= 2:
            p_next = target.table[out[0]]
            obs[out[1]] += 1
            expect += p_next
            var += p_next * (1.0 - p_next)
    assert obs.sum() > 20_000  # enough accepted first tokens to mean something
    assert (np.abs(obs - expect) / np.sqrt(var)).max() < 3.0

    def acceptance_rate(draft: TableModel, steps: int = 4000) -> float:
        """Fraction of gamma=1 proposals accepted, so output length 2 not 1."""
        rng = np.random.default_rng(11)
        return sum(len(speculative_step(target.batch_probs, draft.next_probs, PREFIX,
                                        1, rng)[0]) - 1 for _ in range(steps)) / steps

    # 2. Interpolating the draft towards the target raises acceptance monotonically,
    #    and every point lands on the theoretical 1 - TV(p, q).
    alphas = (0.0, 0.25, 0.5, 0.75, 1.0)
    total_variation = 0.5 * np.abs(p_row - q_row).sum()
    assert total_variation > 0.2  # the draft really is a poor match to start with
    rates = [acceptance_rate(interpolate(base_draft, target, a)) for a in alphas]
    assert all(rates[i] + 0.01 < rates[i + 1] for i in range(len(alphas) - 1)), rates
    for alpha, rate in zip(alphas, rates):
        assert abs(rate - (1.0 - (1.0 - alpha) * total_variation)) < 0.02

    # 3. Draft == target: acceptance is 1.0 and every step yields gamma + 1.
    twin, rng = TableModel(target.table.copy()), np.random.default_rng(13)
    calls_before, emitted = target.calls, 0
    for _ in range(300):
        out, n = speculative_step(target.batch_probs, twin.next_probs, PREFIX, GAMMA, rng)
        assert len(out) == GAMMA + 1 and n == 1  # nothing is ever rejected
        emitted += len(out)
    # gamma + 1 tokens per forward pass, and one forward pass per step, not five.
    assert emitted / (target.calls - calls_before) == GAMMA + 1

    # 4. Target calls per emitted token beat the gamma=0 baseline.
    good_draft = interpolate(base_draft, target, 0.7)

    def calls_per_token(gamma: int, steps: int = 2000) -> float:
        rng, tokens = np.random.default_rng(17), 0
        for _ in range(steps):
            out, n_calls = speculative_step(target.batch_probs, good_draft.next_probs,
                                            PREFIX, gamma, rng)
            assert n_calls == 1 and 1 <= len(out) <= gamma + 1
            tokens += len(out)
        return steps / tokens  # exactly one target call per step, whatever gamma is

    assert calls_per_token(0) == 1.0  # gamma=0 degenerates to plain autoregression
    assert calls_per_token(GAMMA) < 0.45

    # 5. The residual is a valid distribution wherever a rejection can land.
    hand = residual_distribution(np.array([0.5, 0.3, 0.2]), np.array([0.2, 0.1, 0.7]))
    assert np.allclose(hand, [0.6, 0.4, 0.0])
    rng = np.random.default_rng(23)
    for _ in range(500):
        p, q = rng.dirichlet(np.full(VOCAB, 0.4)), rng.dirichlet(np.full(VOCAB, 0.4))
        r = residual_distribution(p, q)
        assert abs(r.sum() - 1.0) < 1e-12 and (r >= 0.0).all() and r.max() > 0.0
        assert np.clip(p - q, 0.0, None).sum() > 0.0  # a rejection needs p(x) < q(x)
    assert abs(residual_distribution(p_row, p_row.copy()).sum() - 1.0) < 1e-12  # no 0/0

    print("All tests passed.")
```
