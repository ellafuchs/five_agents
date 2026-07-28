# Speculative Speculative Decoding

*Adapted from "Speculative Speculative Decoding" by Tanishq Kumar, Tri Dao and Avner May (arXiv:2603.03251).*

Modern inference is bottlenecked by a simple fact: a language model generates one token at a time, and each token depends on the one before it. The hardware underneath is built for massive parallelism, and most of it sits idle waiting for the sequence to advance.

Speculative decoding is the standard answer. A small, fast draft model guesses the next few tokens the large target model would produce, and the target verifies all of those guesses in a single parallel forward pass. The verification rule is constructed so that the accepted tokens are still drawn from the target's distribution, which makes the technique lossless: same output distribution, less waiting. Each verification decides how many speculated tokens to accept, and samples one additional bonus token that follows them.

It works. But it carries a sequential dependence of its own, and that one is easy to overlook: verification has to finish before the next speculation can begin. The draft waits for the verifier, then the verifier waits for the draft.

So the question is whether that dependence can be removed too.

## Pre-speculating for outcomes that have not happened yet

Speculative speculative decoding (SSD) is a framework for methods that overlap drafting and verification. Rather than waiting for round *T* to be verified, the draft model predicts which verification outcomes are most likely and prepares a speculation for each of them, in parallel with the verification that is still running. When the real outcome arrives, the draft checks whether it prepared for that case. If it did, it hands over the speculated tokens immediately and the drafting cost vanishes. If it did not, it falls back to a synchronous speculator.

The closest intuition comes from speculative execution in CPUs (González & González, 1997), which uses idle compute to pre-execute conditional paths so the right one is already available when it is needed. SSD does the same thing across the draft/verify boundary.

SSD stays lossless for a straightforward reason. On a cache hit, the pre-speculated sequence is verified exactly as it would be in ordinary speculative decoding. On a miss, the algorithm degrades to ordinary speculative decoding. Either way the tokens that come out are distributed according to the target model.

One structural difference is worth flagging up front: in SSD the draft model runs on separate hardware from the target, because it needs to be computing while verification is underway.

A few definitions carry the rest of the argument:

- A **speculation** at round *T* is the sequence of *K* tokens the draft proposes autoregressively. *K* is the **speculative lookahead**.
- A **verification outcome** is a pair `(k, t*)`: the number of draft tokens accepted, and the bonus token sampled after them.
- The **speculation cache** maps a set of verification outcomes to speculations precomputed for each one.
- A **cache hit** is when the actual verification outcome is in the cache; a **cache miss** is when it is not.
- `p_hit,p` is the probability of a hit given that the previous round was speculated by the primary speculator, `p_hit,b` the same for the backup, and `p_hit` the unconditional hit rate.

## The mechanics being extended

Ordinary speculative decoding samples candidate continuations from a cheap draft distribution `p_draft` and accepts them selectively against the target `p_target`. The target computes probabilities for all speculated tokens in one forward pass. Tokens are then accepted sequentially, each with probability `min{1, p_target(x) / p_draft(x)}`. At the first rejection the remaining draft tokens are discarded and a bonus token is sampled from the residual distribution:

```
r(·) ∝ max(p_target(·) − p_draft(·), 0)
```

If every token was accepted, the residual is simply the target distribution. This construction is what preserves the output distribution.

Efficiency is governed by the acceptance rate — the probability of accepting a given token conditioned on having accepted all prior ones — and Leviathan et al. (2023) showed it depends only on how close the two distributions are:

```
α = Σ_x min{p_target(x), p_draft(x)} = 1 − ½ ‖p_target − p_draft‖₁
```

In SSD, the speculator and verifier run as parallel processes on separate devices. The verifier prefills the prompt, waits for a first speculation, then loops: verify, append the generated tokens, send the outcome back to the speculator, wait for the next speculation. The speculator loops in the other direction: send the current speculation for verification, predict likely verification outcomes, speculate for each of them into the cache, then wait for the real outcome and either serve it from the cache or fall back.

## What the framework is worth before any tuning

Let `T_p` and `T_b` be the time taken by the primary and backup speculators relative to the verifier, and let `E_hit` and `E_miss` be the expected number of tokens generated by each. The expected speedup over autoregressive decoding is:

```
speedup_SSD = ( p_hit · E_hit + (1 − p_hit) · E_miss )
              ────────────────────────────────────────────────
              ( p_hit · max(1, T_p) + (1 − p_hit) · (1 + T_b) )
```

The numerator is the expected number of tokens per iteration; the denominator is the expected latency of an iteration relative to autoregressive decoding. The unconditional hit rate itself resolves to a closed form, since whether this round hits depends on which speculator ran last round:

```
p_hit = p_hit,b / (1 + p_hit,b − p_hit,p)
```

Two consequences follow.

**SSD is never slower than speculative decoding.** Run SSD with the same model `M` as both primary and backup, and it does no worse than running `M` in ordinary speculative decoding — strictly better whenever `p_hit > 0` and `T_SD > 0`. The reason is visible in the denominator: on a hit the latency is `max(1, T_p)` rather than `1 + T_SD`.

**The gain is bounded on both sides.** Choose a primary speculator that finishes drafting before verification completes (`T_p < 1`) and a backup with negligible latency (`T_b = 0`). Then, writing `T_SD` and `E_SD` for the latency and expected token count of a draft model under ordinary speculative decoding:

```
(1 + T_SD) · (E_hit / E_SD) · p_hit  ≤  speedup_SSD / speedup_SD  ≤  (1 + T_SD) · (E_hit / E_SD)
```

The upper bound says the maximum available gain is the product of two things: the latency you stop paying by hiding drafting (`1 + T_SD`), and the extra tokens you get from having had more time to draft (`E_hit / E_SD`). The lower bound says a poor cache hit rate eats all of it. Everything that follows is about protecting `p_hit`.

## Three problems

Turning the framework into a fast algorithm means solving three things. First, the draft has to guess the verification outcome correctly — not just how many tokens were accepted, but which bonus token was sampled. Second, there is a tension between how well a speculator predicts verification outcomes and how good its speculations are. Third, misses have to be handled, and at large batch sizes and high temperatures they stop being rare.

Saguaro is an optimized instantiation of SSD that addresses each in turn. Unless stated otherwise, its experiments run at batch size 1 with greedy decoding, the target model on 4×H100 and — in the SSD case — the draft on a separate 1×H100, across four datasets: Alpaca, GSM8K, UltraFeedback and HumanEval.

### Predicting the verification outcome

The space of possible verification outcomes is roughly `(K + 1) · V`, where *V* is the vocabulary size — on the order of *KV* candidates. Preparing for all of them is out of the question, which turns cache construction into a constrained optimization: given a budget *B* of outcomes, which ones do you pick? In practice *B* is set by how many outcomes the draft can finish speculating for before verification completes.

Define the **fan-out** `F_k` as the number of cached outcomes in which exactly *k* tokens were accepted. Saguaro's construction is then simple: at each lookahead position *k*, take the top `F_k` tokens from the draft logits and add them to the cache. Those are the top logits *excluding* the token already sent for verification at that position, which is guaranteed not to be the bonus token.

The question is how to spread a fixed budget across positions. Empirically, the rejection rate `1 − p_hit(F)` falls as a power law in the fan-out, which motivates calling a speculator's hit rate an *r* power-law hit rate when `1 − p_hit(F) = 1/F^r`. Under that assumption, and for a draft model with acceptance rate `a_p`, the optimal allocation subject to `Σ_k F_k ≤ B` is a capped geometric series:

```
F_k = F_0 · a_p^(k/(1+r))                             for k < K
F_K = F_0 · a_p^(K/(1+r)) · (1 − a_p)^(−1/(1+r))
```

with `F_0` fixed by the budget. This matches the intuition that the number of accepted tokens follows a capped geometric distribution over the lookahead: if it is unlikely that *j* tokens get accepted, do not spend compute guessing bonus tokens at position *j*.

Measured against a naive uniform fan-out, the geometric allocation improves both the cache hit rate and end-to-end decoding speed, and the margin widens at higher temperatures — exactly where ordinary speculative decoding and uniform fan-out both start to struggle. At every temperature tested, SSD with either allocation still beat ordinary speculative decoding.

The same technique is what lets the draft predict the bonus token with up to 90% accuracy.

### The tension between cache hits and acceptance

Most of the time the bonus token comes from the residual distribution, and the residual is hard to predict — increasingly so as temperature rises. But the residual is a function of the draft distribution, which means it can be shaped.

Since `r(t) ∝ max(p_target(t) − p_draft(t), 0)`, *lowering* `p_draft(t)` *raises* t's probability in the residual. Saguaro sampling does exactly that, downweighting the draft probabilities on the tokens it has cached. Given draft logits *z*, a fan-out *F* and a downweighting constant `C ∈ [0, 1]`:

```
σ_{F,C}(z) ∝ C · exp(z_t)    if t ∈ top_F(z)
             exp(z_t)        otherwise
```

The cache hit rate increases monotonically as `C → 0`. Residual mass gets pushed onto precisely the tokens that are in the cache, so the bonus token lands inside the cache by construction.

The cost is that biasing the draft distribution moves it away from the target, which by Theorem 1 lowers the acceptance rate. Both quantities feed end-to-end speed, so *C* is a dial between them, tuned empirically. Lower *C* buys hit rate and sells acceptance.

That this trade can come out positive is not obvious, so it is worth having a concrete case. Over a four-token vocabulary, take:

```
p_target = (0.48, 0.48, 0.02, 0.02)
p_draft  = (0.49, 0.49, 0.01, 0.01)
```

Applying Saguaro sampling with `C = 47/147` and `F = 2` gives `p'_draft = (0.47, 0.47, 0.03, 0.03)`. Both draft distributions sit at an acceptance rate of 0.98, since both are the same L1 distance from the target. But the residuals are mirror images: `(0, 0, 0.5, 0.5)` before, `(0.5, 0.5, 0, 0)` after. Under the original draft, a rejection implies token 1 or 2 was sampled, the cache holds token 2 and one of the low-probability tokens, and the residual puts the bonus token in the cache half the time. Under the modified draft, a rejection implies token 3 or 4 was sampled, the cache holds tokens 1 and 2, and the residual puts all of its mass there. Same acceptance rate, hit rate up from 50% to 100%.

### Handling misses

At large batch sizes, cache misses are close to certain — and in SSD a miss means the whole batch waits for the backup speculator before anything can be verified. That changes the arithmetic. At batch size *b*:

```
speedup = ( p_hit · E_hit + (1 − p_hit) · E_miss )
          ──────────────────────────────────────────────────
          ( p_hit^b · max(1, T_p) + (1 − p_hit^b) · (1 + T_b) )
```

As *b* grows, `p_hit^b → 0` and the expression collapses to `(p_hit · E_hit + (1 − p_hit) · E_miss) / (1 + T_b)`. The backup's latency is all that is left in the denominator.

That points to a batch-size-dependent policy, and it turns out to be the optimal one. Given a slow, accurate speculator and a fast, low-quality one, the right backup is the slow accurate speculator for batch sizes below a critical `b*`, and the fast one above it:

```
b* = (1 / log p_hit) · log( 1 + 1/T_p − E_hit / (T_p · (p_hit · E_hit + (1 − p_hit) · E_miss)) )
```

The proof is short: the speedup with the slow backup is monotonically decreasing in *b*, while the speedup with the fast backup does not depend on *b* at all. So they cross once, and `b*` is the crossing point.

Saguaro adopts this policy — backup equal to the primary speculator at small batch sizes, switching to a low-latency speculator beyond `b*`. In the implementation the fast backup returns random tokens; the slower alternative is just-in-time speculation with the neural draft. Random tokens is a floor, not a ceiling: extremely fast non-neural speculators based on n-grams would do better in the same slot.

Empirically the crossover behaves as predicted. As batch size grows, the fast random-token backup overtakes the accurate neural one. And there is a second lever available: at batch size 16, projections from the measured hit-rate curves show decoding speed continuing to improve as more GPUs are dedicated to drafting, since more draft compute means a larger cache and a higher hit rate. With this fallback strategy in place, Saguaro stays 20% ahead of speculative decoding even at larger batch sizes, despite doing considerably more compute per batch element.

## Building it

Saguaro runs in a custom PyTorch inference engine with PagedAttention, continuous batching, tensor parallelism, BF16 mixed precision, torch compilation and CUDA graphs. The target model is split across four devices, with a small draft on its own device.

The two sides talk once per speculation round over NCCL. The target sends only the result of the previous round — number of accepted tokens, bonus token sampled — and the draft uses that to key a lookup into its prepared cache, returning tokens and logits immediately on a hit, and either random outputs or just-in-time speculation on a miss. The target never sees the draft's speculation cache, and no KV cache is ever transferred between devices. In practice the fused payloads are slightly richer: the target also sends sequence lengths, draft block tables for KV addressing and per-row temperatures; the draft returns a cache-hit bitmap alongside the *K* speculative tokens and *K*-step logits per sequence.

A coordinator process on the main GPU orchestrates; a scheduler and block manager handle prefill/decode scheduling and page-table bookkeeping; a ModelRunner on each target GPU prepares attention metadata and runs forward passes. The draft's KV cache lives on the draft device even though the target host keeps page tables for both. The scheduler reserves enough pages for `K + 1` multi-query decoding steps and preempts sequences when it cannot. After each verification both page tables are reconciled — completed pages finalized and hashed for prefix caching, pages allocated past the accepted suffix deallocated. That rollback forces a host-side post-processing step after every verification.

The performance-critical piece is the attention mask. During speculation, all `F(K + 1)` branches of each sequence decode in parallel under a custom sparse mask that lets every branch attend to the verified trunk and to its own forking path only. FlashAttention kernels are used where possible, with FlashInfer covering the multi-query decoding paths that need custom masks. Materializing those masks is expensive — they depend on prefix length, batch size, *K*, *F* and step index — and the sparse, non-coalesced memory access in custom-mask attention dominates the critical path. That caps how many steps can profitably be drafted, which is why most of the end-to-end gain comes from hiding draft latency rather than from a longer lookahead. Because accepted branches land in fragmented KV cache locations, the previous speculation is extended into the KV cache before each round of async decoding, so all forked branches can attend to a shared prefix.

## What it costs

**Compute.** The draft decodes `BK(K + 1)F` tokens per round instead of `BK`, so relative to ordinary speculative decoding it burns a factor of `ĉ(K + 1)F` more draft FLOPs, where `ĉ` is the cost of a draft forward pass in units of target FLOPs. Speculative decoding already trades compute for latency; in ordinary SD the waste is speculated tokens the target rejects. SSD adds a second category of waste — entire chains decoded for verification outcomes that never occurred — and buys lower latency with it.

**Memory.** The speculation cache stores length-*K* speculations for `B(K + 1)F` possible outcomes, plus logits of size *V* per token, which comes to `O(BFK(K + 1)(V + 1))` bits — a few hundred megabytes in practice. It is refreshed every round, and modern HBM is large enough that this is a non-issue.

**Communication.** One synchronization per round. The target sends `O(B)` bits, the draft sends back `O(BKV)`. Device to device over NCCL and NVLink, fast enough not to be a bottleneck.

## Results

Against a strong internal speculative decoding baseline and the leading open-source engines, Saguaro is on average 30% faster than the strongest speculative decoding baselines and up to 5× faster than autoregressive generation.

Decode throughput in tokens per second, 512 prompts drawn equally from the four datasets, 512 generated tokens each:

| Model | Dataset | AR | SD | SSD | SSD/SD | SSD/AR |
| --- | --- | --- | --- | --- | --- | --- |
| Llama-3.1-Instruct 70B/1B | HumanEval | 54.7 | 176 | 283 | 1.60× | 5.17× |
| | UltraFeedback | 54.7 | 138 | 215 | 1.55× | 3.93× |
| | Alpaca | 54.7 | 145 | 224 | 1.55× | 4.10× |
| | GSM8K | 54.7 | 188 | 301 | 1.60× | 5.50× |
| | **Average** | **54.7** | **161.8** | **255.8** | **1.58×** | **4.68×** |
| Qwen-3 32B/0.6B | HumanEval | 88.8 | 146 | 222 | 1.52× | 2.50× |
| | UltraFeedback | 88.8 | 122 | 174 | 1.43× | 1.96× |
| | Alpaca | 88.8 | 127 | 185 | 1.47× | 2.08× |
| | GSM8K | 88.8 | 152 | 234 | 1.54× | 2.64× |
| | **Average** | **88.8** | **136.8** | **203.8** | **1.49×** | **2.29×** |

The baselines are vLLM 0.16.0 and SGLang 0.5.9, in autoregressive, standalone speculative decoding and EAGLE-3 configurations, all with tensor parallelism across 4×H100 80GB, greedy decoding, radix caching disabled and a single concurrent request unless stated otherwise. Llama-3.2-1B-Instruct drafts for Llama-3.1-70B-Instruct and Qwen3-0.6B drafts for Qwen3-32B, proposing five draft tokens per step. SGLang usually outperformed vLLM and served as the main baseline. Sweeping lookahead and tree size, the best SGLang standalone configuration reached 201.9 tok/s and the best SGLang EAGLE-3 configuration 192.8 tok/s on Llama-3.1-70B/1B; the best vLLM EAGLE-3 configuration reached 197.6 tok/s. Notably, Llama-3.2-1B outperformed EAGLE-3 as a draft model for Llama-3.1-70B under SGLang.

Measurements exclude prefill and use vanilla sampling rather than top-p or top-k. Experiments run on a single node of NVIDIA H100s, using four GPUs for AR and SD and five for SSD. The internal speculative decoding implementation runs at speeds comparable to vLLM and SGLang, which is what makes it a fair baseline rather than a strawman.

The Qwen-3 results reproduce the same trends: the same power-law scaling of hit rate with fan-out, the same advantage for geometric fan-out, the same batch-size crossover in fallback strategy. The algorithm is not tuned to one model family.

The result that matters most in deployment is the Pareto frontier. Speculative decoding methods are usually understood as trading compute for latency, so a fair reading has to account for the extra device. SSD improves the throughput-latency frontier across a range of batch sizes, with the largest gains at small batch sizes — meaning it is not only faster but more compute-efficient per device.

## Where this sits relative to other work

Several methods have overlapped drafting and verification before. AMUSD (McDanel, 2025) and PEARL (Liu et al., 2025) speculate the next round during verification, but prepare only for the case where every token is accepted — one outcome out of many. DSI (Timor et al., 2025) overlaps the two by verifying multiple sequences in parallel across distinct logical copies of the verifier. Mirror-SD (Bhendawade et al., 2025) uses branch-complete rollouts conditioned on early-exit signals from the target, with heterogeneous execution across devices.

Closest are SwiftSpec (Zhang et al., 2025) and SpecBranch (Shen et al., 2025), which prepare a larger cache from a token tree branching off the speculation under verification. Both use fallback strategies that do not hold up at large batch sizes. In SSD terms, SpecBranch is approximately the special case with a single branching point and a fallback speculator equal to the regular one; SwiftSpec handles greedy sampling and falls back to just-in-time speculation, which struggles at higher temperatures and batch sizes once cache misses become unavoidable.

Tree-based speculative decoding (Miao et al., 2024; Li et al., 2024b; Chen et al., 2024; Svirschevski et al., 2024) raises the expected number of accepted tokens by giving the verifier several options at each position. It differs from SSD in three ways. It is still sequential — speculate, then verify. It adds a large amount of *verifier* compute, which is the expensive kind, since the whole tree goes through the target's forward pass. SSD instead scales up *speculation* compute and adds nothing to the verifier.

Work on better draft architectures is complementary and directly usable inside SSD: EAGLE (Li et al., 2024a,b, 2025b) feeds the draft the target's representations for the current prefix; GliDe (Du et al., 2024) and LongSpec (Yang et al., 2025) let the draft cross-attend to the target's KV cache. Alternative architectures — diffusion language models, SSMs such as Mamba — can also speed up the draft's token production.

More broadly, SSD is orthogonal to hardware-aware algorithms like FlashAttention, to KV-cache management and paging, to sparse and approximate attention, and to multi-token or tree-based drafting. It targets a bottleneck none of those address: the sequential dependence between drafting and verification.

## Composing with EAGLE-3 and token trees

EAGLE-3 raises the acceptance rate by training the draft to condition on target activations extracted during the previous round's verification. That is compatible with SSD, with one wrinkle. Because the SSD draft starts speculating round *T*+1 pre-emptively, it does not yet have target activations from round *T*, so it substitutes its own. With lookahead *K*, the draft ends up conditioning on up to 2*K* self-generated tokens, which lowers acceptance on the latter *K*. Acceptance degrades slowly as more self-generated activations are used, and the effect can be mitigated by training the EAGLE-3 draft to hold up over longer stretches of self-conditioning. In the implementation, the target sends the number of accepted tokens per sequence along with target activations at each relevant position over NCCL, for the draft to condition on.

Token-tree methods compose naturally. SSD drafts a linear chain for each of many verification outcomes; to combine the two, pre-speculate and verify a token tree per outcome instead of a chain. The practical cost is a more elaborate attention mask.

## Limits and open questions

Speculative decoding is a latency technique. It is generally ineffective for throughput-bound workloads — large-scale RL, offline data generation — because it adds verification work to a process that is already compute-bound. SSD does not change that framing, though it does push the latency-throughput Pareto frontier outward even after accounting for the additional hardware.

Three directions are open. SSD composes with EAGLE and with token-tree speculation, and the joint design space is largely unexplored. Latency can be pushed further by scaling the number of draft devices and therefore the size of the speculation cache, though the returns will eventually flatten. And speculation endpoints could be shared across several target model deployments at the cluster level, in the spirit of prefill-decode disaggregation.

The core claim is narrow and worth restating plainly. Speculative decoding trades compute for latency but keeps drafting and verification synchronous. SSD parallelizes that last dependence, and a carefully optimized instance of it — the right cache shape, the right sampling bias, the right fallback for the batch size — is on average 30% faster than the strongest speculative decoding baselines and up to 5× faster than autoregressive generation, across datasets and model families.
