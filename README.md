# What Crosses the Bridge? LLMs for Cross-Domain Recommendation

A curated list of studies on **large language models (LLMs) for cross-domain recommendation (CDR)**, organized by **what the LLM passes from the source domain to the target domain**. It accompanies the survey:

> **What Crosses the Bridge? A Survey on Large Language Models for Cross-Domain Recommendation**  
> Meryem El Fatimi, Ibrahim Rahhal, Ouassim Karrakchou, and Mohammed Boulmalf  
> TICLab, International University of Rabat (UIR)  
> Paper: *link will be added when the preprint is available*

The list covers **66 LLM-based CDR studies**, **24 pretrained-language-model (PLM) precursors**, related surveys, and the public datasets they use. Studies first made available between January 2022 and 15 November 2026 were screened; see the paper for the inclusion criteria.

<p align="center"><img src="assets/taxonomy.png" width="95%" alt="Taxonomy of LLM-based cross-domain bridges"></p>

## The taxonomy in brief

A *bridge* is what makes source and target information comparable and carries source knowledge to the target. We group LLM-based bridges into four families by what the LLM passes to the target domain:

- **A. Direct LLM-Mediated Bridges**: the LLM makes the recommendation decision itself, reading source-domain evidence at prediction time.
- **B. Semantic Representation Bridges**: the LLM encodes existing content into vectors that relate the domains.
- **C. Persistent Artifact Bridges**: the LLM writes content (item knowledge, user profiles, or interactions) that the target model then uses.
- **D. Parameter-Level Bridges**: source knowledge is retained in model weights that are reused, merged, or routed in the target.

Each table gives the study, its venue, and **what crosses to the target domain**. A study appears once, under its primary bridge.

## Contents

- [A. Direct LLM-Mediated Bridges](#a-direct-llm-mediated-bridges)
  - [A1. Prior-Driven](#a1-prior-driven)
  - [A2. Supervision-Adapted](#a2-supervision-adapted)
- [B. Semantic Representation Bridges](#b-semantic-representation-bridges)
  - [B1. Item-Level Representations](#b1-item-level-representations)
  - [B2. User-Level Representations](#b2-user-level-representations)
  - [B3. Shared Semantic Spaces](#b3-shared-semantic-spaces)
- [C. Persistent Artifact Bridges](#c-persistent-artifact-bridges)
  - [C1. Item-Knowledge Artifacts](#c1-item-knowledge-artifacts)
  - [C2. User-State Artifacts](#c2-user-state-artifacts)
  - [C3. Interaction Artifacts](#c3-interaction-artifacts)
- [D. Parameter-Level Bridges](#d-parameter-level-bridges)
  - [D1. Initialization and Reuse](#d1-initialization-and-reuse)
  - [D2. Merging](#d2-merging)
  - [D3. Routing](#d3-routing)
- [PLM precursors](#plm-precursors)
- [Related surveys](#related-surveys)
- [Datasets](#datasets)
- [Citation](#citation)
- [Contributing](#contributing)

## A. Direct LLM-Mediated Bridges

### A1. Prior-Driven

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| LLM4CDR | [Uncovering Cross-Domain Recommendation Ability of Large Language Models](https://doi.org/10.1145/3701716.3717850) | WWW Companion | 2025 | Re-ranking judged by a prompted LLM from the source purchase history |
| CDR-Meets-LLMs | [Cross-Domain Recommendation Meets Large Language Models](https://arxiv.org/abs/2411.19862v1) | arXiv | 2024 | Rating or ranking judged by a prompted LLM from source ratings |
| ICL-CTR | [Leveraging In-Context Learning to Transfer Cross-Domain Knowledge in Click-Through Rate Prediction](https://doi.org/10.1109/SIU66497.2025.11112006) | IEEE SIU | 2025 | Like-probability from a frozen LLM prompted with rated movies and books |

### A2. Supervision-Adapted

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| Petruzzelli et al. | [Instructing and Prompting Large Language Models for Explainable Cross-domain Recommendations](https://doi.org/10.1145/3640457.3688137) | RecSys | 2024 | Preference judgment and explanation from an instruction-tuned LLM |
| CD-LLMCARS | [CD-LLMCARS: Cross Domain Fine-Tuned Large Language Model for Context-Aware Recommender Systems](https://doi.org/10.1109/OJCS.2024.3509221) | IEEE Open Journal of the Computer Society | 2025 | Yes/no relevance of a target candidate judged by a LoRA-tuned LLM |
| URLLM | [Exploring User Retrieval Integration towards Large Language Models for Cross-Domain Sequential Recommendation](https://arxiv.org/abs/2406.03085) | arXiv | 2024 | Recommendation generated from the user's and retrieved similar users' histories |
| DiMA | [DiMA: Distinguishing Resident and Tourist Preferences via Multi-Modal LLM Alignment for Out-of-Town Cross-Domain Recommendation](https://doi.org/10.1609/aaai.v40i19.38663) | AAAI | 2026 | Re-ranking by a distilled LLM that separates resident and tourist preferences |

## B. Semantic Representation Bridges

### B1. Item-Level Representations

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| LLM4CDSR | [Bridge the Domains: Large Language Models Enhanced Cross-domain Sequential Recommendation](https://doi.org/10.1145/3726302.3729911) | SIGIR | 2025 | LLM item embeddings; a profile embedding supervises the user representation |
| LLM-RecG | [LLM-RecG: A Semantic Bias-Aware Framework for Zero-Shot Sequential Recommendation](https://doi.org/10.1145/3705328.3748077) | RecSys | 2025 | LLM item embeddings projected into a source-trained space |
| SAGERec | [Similarity-Aware Generalization Framework for Zero-Shot Cross-Domain Sequential Recommendation](https://doi.org/10.1016/j.neucom.2026.134241) | Neurocomputing | 2026 | LLM item embeddings selectively aligned to the source space |
| BASG | [BASG: A Behavior-Augmented Semantic Generalization Framework for Zero-Shot Cross-Domain Sequential Recommendation](https://doi.org/10.3390/bdcc10100344) | Big Data and Cognitive Computing | 2026 | Item semantics mapped to source-trained behavioral properties |
| MGRP-CDR | [Beyond pairwise user transfer: Multimodal group-level relational preference modeling for cross-domain recommendation](https://doi.org/10.1016/j.eswa.2026.133780) | Expert Systems with Applications | 2027 | Multimodal item semantics fused before relational transfer |
| RGCD-Rep | [Bridging Short Videos and Live Streams: Reasoning-Guided Multimodal LLMs for Cross-Domain Representation Learning](https://arxiv.org/abs/2606.04448) | arXiv | 2026 | Multimodal item representation grounded in shared-user behavior |
| GMC | [Generative Multi-Target Cross-Domain Recommendation](https://arxiv.org/abs/2507.12871) | arXiv | 2025 | Shared semantic codes learned from item text |
| GenCDSR | [Empowering Cross-Domain Sequential Recommendation with Hybrid Tokenization and Serial-Parallel Decoding](https://doi.org/10.1145/3773078.3831777) | RecSys | 2026 | Semantic codes with shared and domain-specific segments |
| RecBase | [RecBase: Generative Foundation Model Pretraining for Zero-Shot Recommendation](https://doi.org/10.18653/v1/2025.emnlp-main.786) | EMNLP | 2025 | Concept codes from LLM embeddings, read by a pretrained recommender |
| TextBridgeGNN | [TextBridgeGNN: Pre-training Graph Neural Network for Cross-Domain Recommendation via Text-Guided Transfer](https://arxiv.org/abs/2601.02366v2) | arXiv | 2026 | Text-similarity edges linking separate domain graphs |
| CMRec | [Cross-Country Code-Mixing for Generative Recommendation](https://doi.org/10.1145/3799682.3839862) | CIKM | 2026 | Code-mixed semantic tokens shared by countries with disjoint IDs |
| LLM-CFCDR | [Large Language Model Semantic-Guided Counterfactual Data Augmentation for Cross-Domain Sequential Recommendation](https://doi.org/10.1109/ACCESS.2026.3728247) | IEEE Access | 2026 | LLM item embeddings linked across domains in a similarity graph |

### B2. User-Level Representations

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| DuELRec | [A Dual-Expert Strategy Integrating LLMs to Mitigate Negative Transfer in Cross-Domain Sequential Recommendation](https://doi.org/10.1145/3799682.3840999) | CIKM | 2026 | Gated semantic-collaborative item representations |
| LLM-Rec | [One Model for All: Large Language Models Are Domain-Agnostic Recommendation Systems](https://doi.org/10.1145/3705727) | ACM TOIS | 2025 | User vector encoded from a mixed-domain title sequence |
| HUM | [Heterogeneous User Modeling for LLM-based Recommendation](https://arxiv.org/abs/2507.04626) | RecSys | 2025 | User vector encoded from a mixed-domain history |
| BST-CDSR | [Bridging Behavior and Semantics for Time-aware Cross-Domain Sequential Recommendation](https://doi.org/10.1145/3805712.3809733) | SIGIR | 2026 | Time-aware semantic preference state of the mixed sequence |
| KLLMRec | [Adaptive knowledge-augmented multi-domain recommendation with large language models](https://doi.org/10.1016/j.inffus.2025.103619) | Information Fusion | 2026 | Domain-shared user features as LLM tokens |
| Quantizing Intent | [Quantizing Intent: Cross-Domain Semantic IDs from Organic Activity for Industrial Ranking](https://arxiv.org/abs/2606.01396) | arXiv | 2026 | Discrete user codes derived from LLM embeddings |
| MuSiC | [Leveraging Multimodal Data and Side Users for Diffusion Cross-Domain Recommendation](https://doi.org/10.1145/3746027.3754555) | ACM MM | 2025 | Source semantic user vector conditioning a diffusion model |

### B3. Shared Semantic Spaces

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| Uni-CTR | [A Unified Framework for Multi-Domain CTR Prediction via Large Language Models](https://doi.org/10.1145/3698878) | ACM TOIS | 2025 | Shared LLM representation of textualized recommendation instances |
| UFIN | [UFIN: Universal Feature Interaction Network for Multi-Domain Click-Through Rate Prediction](https://arxiv.org/abs/2311.15493) | arXiv | 2023 | Universal embeddings of textualized fields |

## C. Persistent Artifact Bridges

### C1. Item-Knowledge Artifacts

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| TA-DTCDR | [Tag-augmented Dual-target Cross-domain Recommendation](https://doi.org/10.1145/3705328.3748067) | RecSys | 2025 | LLM tags as shared nodes in a user-item-tag graph |
| SemaCDR | [SemaCDR: LLM-Powered Transferable Semantics for Cross-Domain Sequential Recommendation](https://doi.org/10.1145/3774904.3792651) | WWW | 2026 | LLM-written schema: genre, theme, audience, tone |
| TEMA-LLM | [Tag-Enriched Multi-Attention with Large Language Models for Cross-Domain Sequential Recommendation](https://arxiv.org/abs/2510.09224) | IEEE Transactions on Consumer Electronics | 2025 | Domain-aware tags attached to items |
| CDR-KG | [Research on the Self Evolution Construction and Interpretable Recommendation of Cross Domain Knowledge Graph for E-Commerce Products Based on Multimodal Large Language Model](https://www.aemjournal.org/index.php/AEM/article/view/3995) | Advanced Electromagnetics | 2026 | Product relations in a self-evolving graph |
| LLM-HG CDR | [LLM-Enhanced Hypergraph Learning for Review-Based Cross-Domain Recommendation](https://proceedings.mlr.press/v318/ahmadian26a.html) | Canadian AI | 2026 | Review aspects and sentiment as hypergraph nodes |
| LLM-EMF | [LLM-Enhanced Multimodal Fusion for Cross-Domain Sequential Recommendation](https://doi.org/10.1016/j.eswa.2026.132228) | Expert Systems with Applications | 2026 | LLM-enriched descriptions fused with images |

### C2. User-State Artifacts

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| SPHERE | [Breaking the Information Silo: Semantic Personas for Cross-Domain Recommendation](https://arxiv.org/abs/2606.01783v1) | arXiv | 2026 | Personas in a shared trait taxonomy, used to retrieve similar source users |
| LLM4MSR | [LLM4MSR: An LLM-Enhanced Paradigm for Multi-Scenario Recommendation](https://doi.org/10.1145/3627673.3679743) | CIKM | 2024 | Cached LLM states after writing cross-scenario interest summaries |
| PerCDR | [When Semantics Fall Short: Persona-Guided Cross-Domain Sequential Recommendation with Large Language Models](https://arxiv.org/abs/2610.25221) | arXiv | 2026 | Personas that guide a shared sequence encoder |
| AgentCF++ | [AgentCF++: Memory-enhanced LLM-based Agents for Popularity-aware Cross-domain Recommendations](https://doi.org/10.1145/3726302.3730161) | SIGIR | 2025 | Preferences in agent memory, fused per target |
| Cross-Domain News | [Learning User Interests via Reasoning and Distillation for Cross-Domain News Recommendation](https://arxiv.org/abs/2602.15005) | arXiv | 2026 | Interest queries executed by a news retrieval system |
| AIR | [Atomic Intent Reasoning: Bringing LLM Semantics to Industrial Cross-Domain Recommendations](https://doi.org/10.1145/3770855.3818320) | KDD | 2026 | Atomic intents composed into a user intent tree at serving time |
| SUBCDR | [Enhancing Dual-Target Cross-Domain Recommendation via Similar User Bridging](https://doi.org/10.1145/3746252.3761356) | CIKM | 2025 | Interest profiles that link similar users across domains |
| LIPA | [From reviews to preference profiles: LLM-based transfer for cross-domain recommendation](https://doi.org/10.1016/j.eij.2026.100981) | Egyptian Informatics Journal | 2026 | User profiles matched against target item profiles |
| LeCDSR | [LeCDSR: Large language model enhanced cross-domain sequential recommendation](https://doi.org/10.1016/j.inffus.2025.103762) | Information Fusion | 2026 | Cross-domain user profile conditioning sequence augmentation |
| LLDCDR | [LLM-Grounded Diffusion for Cross-Domain Recommendation](https://doi.org/10.1145/3746027.3755347) | ACM MM | 2025 | Multi-aspect preference texts guiding diffusion |
| PicCDR | [Enhancing Cross-Domain Recommendation with Plug-In Contrastive Representations from Large Language Models](https://doi.org/10.1145/3726302.3729967) | SIGIR | 2025 | Common and domain-specific preference texts as a regularizer |
| Multi-TAP | [Multi-TAP: Multi-criteria Target Adaptive Persona Modeling for Cross-domain Recommendation](https://doi.org/10.1145/3770855.3818138) | KDD | 2026 | Criterion-specific personas absorbed by a target-side representation |
| FedSCOPE | [FedSCOPE: Federated Cross-Domain Sequential Recommendation with Decoupled Contrastive Learning and Privacy-Preserving Semantic Enhancement](https://doi.org/10.1038/s41598-026-38628-y) | Scientific Reports | 2026 | LLM attributes fused into federated user and item representations |
| BGAFlow | [Bézier-Guided Adaptive Flow for Cross-domain Sequential Recommendation](https://arxiv.org/abs/2610.30825) | arXiv | 2026 | Profiles that set each user’s transfer path |
| UniGCRec | [UniGCRec: Unified User-Item Quantization for Generative Cross-Domain Recommendation](https://doi.org/10.1145/3770855.3818132) | KDD | 2026 | User code prefix from LLM profiles and gated collaborative signals |
| LCHIL | [LLM-powered Contrastive Hierarchical Interest Learning for Cross-Platform Information Recommendation](https://doi.org/10.1016/j.im.2026.104404) | Information & Management | 2026 | Hierarchical interests from LLM profiles of linked accounts |
| LLM-PRIT | [Bridge the Unseen Gap: Enhancing Non-overlapping Cross-domain CTR Prediction via Profile Retrieval](https://doi.org/10.1145/3773078.3831834) | RecSys | 2026 | Source records retrieved through LLM-written profiles |
| LLMeta | [Learning and Adapting Domain-Generalized Knowledge for Dual-Target Cross-Domain Recommendation via LLM-Enhanced Meta-Learning](https://doi.org/10.1007/s11280-026-01420-z) | World Wide Web Journal | 2026 | LLM-extracted common profile knowledge in a dual-target graph model |

### C3. Interaction Artifacts

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| LLMCDSR | [LLMCDSR: Enhancing Cross-Domain Sequential Recommendation with Large Language Models](https://doi.org/10.1145/3715099) | ACM TOIS | 2025 | Grounded pseudo items inserted into single-domain sequences |
| BiTrans-CDSR | [BiTrans-CDSR: Bidirectional Knowledge Transfer for Cross-Domain Sequential Recommendation via Joint User-Item Overlap Modeling](https://doi.org/10.1016/j.knosys.2026.115282) | Knowledge-Based Systems | 2026 | Pseudo items from user- and item-side generation in both directions |
| LLM-EDT | [LLM-EDT: Large Language Models Enhanced Cross-domain Sequential Recommendation with Dual-phase Training](https://doi.org/10.1145/3805712.3809748) | SIGIR | 2026 | Filtered generated items placed in augmented sequences |
| FedTriCTR-LLM | [Federated Cross-Domain CTR Prediction with Triple-View Contrastive Learning and LLM Augmentation](https://doi.org/10.1016/j.ipm.2025.104485) | Information Processing & Management | 2026 | Generated interactions, attributes, and profiles in a federated setting |
| Lasso | [Lasso: Large Language Model-based User Simulator for Cross-Domain Recommendation](https://doi.org/10.1145/3705328.3748048) | RecSys | 2025 | Simulated target interactions for cold-start users |
| LGCD | [From Clues to Generation: Language-Guided Conditional Diffusion for Cross-Domain Recommendation](https://doi.org/10.1145/3805712.3809563) | SIGIR | 2026 | Pseudo-overlapping sequences that supervise a diffusion model |

## D. Parameter-Level Bridges

### D1. Initialization and Reuse

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| CPRec | [Large Language Model Empowered Recommendation Meets All-domain Continual Pre-Training](https://arxiv.org/abs/2504.08949) | arXiv | 2025 | Continually pretrained LLM state used to initialize target models |
| UPSR | [Thoroughly Modeling Multi-domain Pre-trained Recommendation as Language](https://arxiv.org/abs/2310.13540) | arXiv | 2023 | Source-trained T5 weights reused for the target |

### D2. Merging

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| WeaveRec | [WeaveRec: An LLM-Based Cross-Domain Sequential Recommendation Framework with Model Merging](https://doi.org/10.1145/3774904.3792365) | WWW | 2026 | Merged target-only and source-target LoRAs |
| RecCocktail | [RecCocktail: A Generalizable and Efficient Framework for LLM-Based Recommendation](https://doi.org/10.1609/aaai.v40i17.38504) | AAAI | 2026 | General LoRA merged with a target LoRA |
| MMGRid | [MMGRid: Navigating Temporal-aware and Cross-domain Generative Recommendation via Model Merging](https://arxiv.org/abs/2601.15930) | arXiv | 2026 | Task vectors of domain-specific recommenders |
| SharpRec | [Sharpness-aware Model Merging with Salience Recovery for LLM-based Cross-Domain Sequential Recommendation](https://doi.org/10.1145/3770855.3817945) | KDD | 2026 | Merged domain LoRAs with restored salience |
| FeDecider | [FeDecider: An LLM-Based Framework for Federated Cross-Domain Recommendation](https://doi.org/10.1145/3774904.3792294) | WWW | 2026 | Normalized LoRA directions shared by clients |

### D3. Routing

| Method | Paper | Venue | Year | What crosses to the target |
|---|---|---|---|---|
| GenCDR | [From IDs to Semantics: A Generative Framework for Cross-Domain Recommendation with Adaptive Semantic Tokenization](https://arxiv.org/abs/2511.08006) | AAAI | 2026 | Universal LoRA experts routed with domain adapters |

## PLM precursors

Methods whose bridge rests on a smaller pretrained language model (e.g., BERT, Longformer, or T5) rather than an LLM. The survey uses them as a comparison set; the last column gives the bridge subtype they correspond to.

| Method | Paper | Venue | Year | Bridge |
|---|---|---|---|---|
| UniSRec | [Towards Universal Sequence Representation Learning for Recommender Systems](https://doi.org/10.1145/3534678.3539381) | KDD | 2022 | B1 |
| ZESRec | [Zero-Shot Recommender Systems](https://arxiv.org/abs/2105.08318v2) | ICLR Workshop (DGM4HSD) | 2022 | B1 |
| CoWPiRec | [Collaborative Word-based Pre-trained Item Representation for Transferable Recommendation](https://arxiv.org/abs/2311.10501) | ICDM | 2023 | B1 |
| Proxy-Aware CDSR | [Proxy-Aware Cross-Domain Sequential Recommendation](https://njuhugn.github.io/paper-conet/Proxy-Aware%20Cross-Domain%20Sequential%20Recommendation-Xiao-ijcnn23.pdf) | IJCNN | 2023 | B1 |
| Recformer | [Text Is All You Need: Learning Language Representations for Sequential Recommendation](https://doi.org/10.1145/3580305.3599519) | KDD | 2023 | D1 |
| VQ-Rec | [Learning Vector-Quantized Item Representation for Transferable Sequential Recommenders](https://doi.org/10.1145/3543507.3583434) | WWW | 2023 | B1 |
| LoID | [Enhancing Content-based Recommendation via Large Language Model](https://arxiv.org/abs/2404.00236) | CIKM | 2024 | D2 |
| PFCR | [Prompt-enhanced Federated Content Representation Learning for Cross-domain Recommendation](https://doi.org/10.1145/3589334.3645337) | WWW | 2024 | B1 |
| PMMRec | [Multi-Modality is All You Need for Transferable Recommender Systems](https://arxiv.org/abs/2312.09602) | ICDE | 2024 | D1 |
| TransRec | [TransRec: Learning Transferable Recommendation from Mixture-of-Modality Feedback](https://doi.org/10.1007/978-981-97-7235-3_13) | APWeb-WAIM | 2024 | D1 |
| DT-FedSDC | [DT-FedSDC: A Dual-Target Federated Framework with Semantic Enhancement and Disentangled Contrastive Learning for Cross-Domain Recommendation](https://doi.org/10.1145/3746252.3761270) | CIKM | 2025 | B1 |
| FFMSR | [Federated Semantic Learning for Privacy-preserving Cross-domain Recommendation](https://doi.org/10.1145/3728359) | ACM TOIS | 2025 | B3 |
| Multi-LLM User Alignment | [Self-Supervised User Embedding Alignment for Cross-Domain Recommendations via Multi-LLM Co-Training](https://doi.org/10.1109/AANN66429.2025.11257683) | AANN | 2025 | B2 |
| RecGPT | [RecGPT: A Foundation Model for Sequential Recommendation](https://aclanthology.org/2025.emnlp-main.513/) | EMNLP | 2025 | B1 |
| ROMA | [ROMA: Recommendation-Oriented Language Model Adaptation Using Multi-Modal Multi-Domain Item Sequences](https://doi.org/10.1145/3711896.3737262) | KDD | 2025 | D3 |
| SCAP | [Semantic-enhanced Co-attention Prompt Learning for Non-overlapping Cross-Domain Recommendation](https://arxiv.org/abs/2505.19085) | arXiv | 2025 | D1 |
| X-Cross | [X-Cross: Dynamic Integration of Language Models for Cross-Domain Sequential Recommendation](https://doi.org/10.1145/3726302.3730117) | SIGIR | 2025 | D3 |
| ATLAS | [ATLAS: Learning to Recommend Across Unseen Domains](https://arxiv.org/abs/2608.03899) | arXiv | 2026 | B1 |
| FedCGR | [FedCGR: Federated Cross-Domain Generative Recommendation](https://arxiv.org/abs/2608.10929) | arXiv | 2026 | B1 |
| FedCRF | [FedCRF: A Federated Cross-domain Recommendation Method with Semantic-driven Deep Knowledge Fusion](https://arxiv.org/abs/2604.17681) | arXiv | 2026 | B3 |
| PPA++ | [PPA++: Preference Prototype-Aware Learning with Large Language Model for Universal Cross-Domain Recommendation](https://doi.org/10.1007/s41019-025-00322-w) | Data Science and Engineering | 2026 | B1 |
| SD-CDR | [An Adaptive Cross-Domain Recommendation Framework for Structurally Disjoint Domains via Semantic Representation and Similar-User Knowledge Transfer](https://doi.org/10.3390/app16199755) | Applied Sciences | 2026 | B2 |
| SF-UBM | [Federated User Behavior Modeling for Privacy-Preserving LLM Recommendation](https://arxiv.org/abs/2604.14833) | arXiv | 2026 | B3 |
| TransFR | [TransFR: Transferable Federated Recommendation with Adapter Tuning on Pre-trained Language Models](https://arxiv.org/abs/2402.01124) | AAAI | 2026 | B1 |

## Related surveys

| Paper | Venue | Year |
|---|---|---|
| [Cross-Domain Recommendation: Challenges, Progress, and Prospects](https://doi.org/10.24963/ijcai.2021/639) | IJCAI | 2021 |
| [A Survey on Cross-domain Recommendation: Taxonomies, Methods, and Future Directions](https://doi.org/10.1145/3548455) | ACM TOIS | 2023 |
| [A Survey on Cross-Domain Sequential Recommendation](https://doi.org/10.24963/ijcai.2024/884) | IJCAI | 2024 |
| [A Comprehensive Survey on Cross-Domain Recommendation: Taxonomy, Progress, and Prospects](https://arxiv.org/abs/2503.14110v1) | arXiv | 2025 |
| [A Survey on Large Language Models for Recommendation](https://doi.org/10.1007/s11280-024-01291-2) | World Wide Web Journal | 2024 |
| [How Can Recommender Systems Benefit from Large Language Models: A Survey](https://doi.org/10.1145/3678004) | ACM TOIS | 2025 |
| [A Survey on Generative Recommendation: Data, Model, and Tasks](https://arxiv.org/abs/2510.27157v2) | arXiv | 2025 |
| [Cold-Start Recommendation towards the Era of Large Language Models (LLMs): A Comprehensive Survey and Roadmap](https://arxiv.org/abs/2501.01945v2) | arXiv | 2025 |

## Datasets

Public datasets used by the reviewed studies. Several studies also use industrial data that are not released.

| Dataset | Domains | Link |
|---|---|---|
| Amazon Reviews | Product categories (Books, Movies & TV, CDs & Vinyl, Food, Kitchen, Clothing, Sports, Electronics, ...) | [data 2014](https://cseweb.ucsd.edu/~jmcauley/datasets/amazon/links.html) / [paper](https://doi.org/10.1145/2766462.2767755) · [data 2018](https://cseweb.ucsd.edu/~jmcauley/datasets/amazon_v2/) / [paper](https://doi.org/10.18653/v1/D19-1018) · [data 2023](https://amazon-reviews-2023.github.io/) / [paper](https://arxiv.org/abs/2403.03952) |
| MovieLens | Movies; genres as domains | [data](https://grouplens.org/datasets/movielens/) / [paper](https://doi.org/10.1145/2827872) |
| Steam | Video games | [data](https://mcauleylab.ucsd.edu/public_datasets/data/datasets.html#steam_data) / [paper](https://doi.org/10.1109/ICDM.2018.00035) |
| Douban | Books, movies, music | [paper](https://doi.org/10.1145/3357384.3357992) |
| Goodreads | Books; genres as domains | [data](https://mcauleylab.ucsd.edu/public_datasets/gdrive/goodreads/UCSD%20Book%20Graph.html) / [paper](https://doi.org/10.1145/3240323.3240369) |
| Book-Crossing | Books (paired with MovieLens-1M) | [paper](https://doi.org/10.1145/1060745.1060754) |
| Yelp | Local businesses; cities as domains | [data](https://www.yelp.com/dataset) |
| Foursquare | Points of interest; cities as domains | [data](https://sites.google.com/site/yangdingqi/home/foursquare-dataset) |
| KuaiSAR | Search and recommendation in a short-video app | [data](https://kuaisar.github.io/) / [paper](https://arxiv.org/abs/2306.07705) |
| XMarket | Amazon marketplaces in different countries | [data](https://xmrec.github.io/) / [paper](https://doi.org/10.1145/3459637.3482493) |
| Amazon-M2 | Shopping sessions in six locales | [paper](https://papers.nips.cc/paper_files/paper/2023/hash/193df57a2366d032fb18dcac0698d09a-Abstract-Datasets_and_Benchmarks.html) |

## Citation

If this list helps your work, please cite the survey (details will be updated on publication):

```bibtex
@article{elfatimi2026crosses,
  title   = {What Crosses the Bridge? A Survey on Large Language Models for Cross-Domain Recommendation},
  author  = {El Fatimi, Meryem and Rahhal, Ibrahim and Karrakchou, Ouassim and Boulmalf, Mohammed},
  journal = {Preprint},
  year    = {2026}
}
```

## Contributing

Missing a paper or spotted an error? Open an issue or a pull request with the title, venue, link, and, if you can, what crosses to the target domain. We update the list as new work appears.

*Last updated: November 2026.*
