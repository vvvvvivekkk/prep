# hybrid-retrieval-lab — measured hybrid search (BM25 + dense + RRF + reranking)

**Repo:** [vvvvvivekkk/hybrid-retrieval-lab](https://github.com/vvvvvivekkk/hybrid-retrieval-lab) · **Tier:** ⭐ Flagship — best evidence of rigorous ML evaluation

## Intro
A hybrid search system built from scratch (keyword BM25, dense embeddings, Reciprocal Rank Fusion, cross-encoder reranking) and measured on two BEIR benchmarks with **leakage-free tuning**. The point is not the pipeline but measuring what each component actually buys. The uncomfortable answer: three of the four "standard" upgrades did nothing or made things worse, and the best reranker flips by corpus.

## Problem / motivation
RAG quality is capped by retrieval: if the wrong passages are handed over, no model can save the answer. Tutorials assemble hybrid search and declare victory without an answer key. This lab asks "did it help, on which data, and is the number honest?"

## Tech stack
Python, rank-BM25-style sparse retrieval (`src/sparse.py`), 384-d sentence embeddings (`src/dense.py`), RRF fusion (`src/fusion.py`), cross-encoders `ms-marco-MiniLM-L-6-v2` and `bge-reranker-base` (`src/rerank.py`), HNSW ANN (`src/ann.py`), metadata filtering (`src/metadata.py`), metrics from scratch (`src/metrics.py`: nDCG@10, Recall@k, MRR@10). Scripts: `download_data.py`, `run_ablation.py`, `tune.py`, `sweep_weights.py`, `compare_rerankers.py`, `benchmark_ann.py`, `benchmark_metadata.py`, `cache_runs.py`. 11 teaching docs.

## Datasets
| | docs | queries | query style |
|---|---|---|---|
| SciFact | 5,183 | 300 | formal scientific claims |
| NFCorpus | 3,633 | 323 | real user searches on a nutrition site |

## Results (tuned on train/validation, reported on test)
| SciFact | nDCG@10 | Recall@50 | p50 latency |
|---|---|---|---|
| BM25 | 0.6653 | 0.8692 | 12 ms |
| Dense | 0.7077 | 0.9250 | 21 ms |
| Hybrid (k=10, w=0.5:1) | 0.7069 | **0.9517** | 33 ms |

| NFCorpus | nDCG@10 | Recall@50 |
|---|---|---|
| BM25 | 0.3078 | 0.2073 |
| Dense | 0.3408 | 0.2571 |
| Hybrid | **0.3562** | **0.2642** |

## The six findings
1. **Tuning on test inflated the headline by 2.2%** on SciFact (0.7221 leaked vs 0.7069 honest) and 0% on NFCorpus: leakage is a variance effect, not a fixed tax.
2. **RRF k=60 (the copied default) is a hyperparameter:** k=10 won on both datasets (0.7188 vs 0.7040 on SciFact).
3. **No default reranker:** MiniLM −0.025 on SciFact / +0.009 on NFCorpus; bge-reranker-base +0.025 / −0.048, and 6× slower. A reranker is a bet on query distribution.
4. **Recall@k is the ceiling:** a reranker can only reorder what it's given (95.2% on SciFact). "My reranker isn't helping" is usually a stage-one recall problem.
5. **Post-filtering metadata silently destroys recall:** with a 5% filter, top-20 post-filter returns 0.9 results vs 20 with pre-filtering.
6. **ANN isn't free speed:** HNSW is 4.6× faster only at 69% recall; at 99% recall it's 1.9× faster and both are sub-millisecond, irrelevant next to 21 ms embedding time. ANN pays off at millions of documents, not thousands.

## Strengths
- Scientific honesty: train/val/test protocol, reports negative results, shows the leaked number next to the honest one.
- Implements metrics from scratch and explains trade-offs with latency.
- Findings are directly useful in production RAG design and interviews.

## Limitations
- Small benchmarks (two BEIR sets, reranker comparison on 80 queries), so some deltas are within noise; no significance tests or confidence intervals.
- No automated tests; the results tables depend on running the scripts.
- Only 384-d small embedding models; no learned sparse (SPLADE) or larger embedders.

## Improved README summary (suggested)
> I built hybrid retrieval from scratch and measured each piece on SciFact and NFCorpus with leakage-free tuning. Hybrid helped on one corpus and only added recall on the other; the default RRF k=60 lost to k=10; the "better" reranker hurt one dataset by 0.048 nDCG; post-filtering metadata returned 0.9 results instead of 20; and HNSW wasn't worth it at this scale.

## Real brief
**Resume bullets**
- Built a from-scratch hybrid retrieval benchmark (BM25, dense, RRF, cross-encoder reranking, HNSW, metadata filters) on BEIR SciFact and NFCorpus with nDCG/Recall/MRR implemented from scratch and leakage-free train/val/test tuning.
- Showed tuning on test inflated nDCG@10 by 2.2%, tuned RRF k beat the standard k=60, reranker gains inverted by corpus (±0.05 nDCG), and post-filtering cut results from 20 to 0.9 at 5% selectivity.

**30-second pitch:** "Everyone says 'use hybrid search with a reranker'. I measured it. On scientific claims hybrid didn't improve nDCG at all, only recall; the bigger reranker helped one dataset and hurt the other; and the k=60 everyone copies for RRF lost to k=10. I also caught myself leaking the test set: it inflated my headline by 2.2%, so I rebuilt tuning properly."

**Likely interview questions:** Explain RRF and why scores can't simply be added. When does a cross-encoder hurt? How do you avoid test leakage? Pre- vs post-filtering in vector DBs? When is ANN worth it?
