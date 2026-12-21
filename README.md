# Machine Unlearning: From Zero-Shot CNNs to Vision Transformers (LASER)

[Project Page](https://mahanthyalla.in/Unlearn/) · [LASER Preprint (PDF)](https://mahanthyalla.in/Unlearn/laser.pdf) · [Interactive Papers List](https://mahanthyalla.in/Unlearn/papers.html) · [CNN Unlearning Project](https://mahanthyalla.in/ZeroShotUnlearning/) · [Portfolio](https://mahanthyalla.in/)

---

## What Is Machine Unlearning?

Machine unlearning is the problem of removing the influence of specific training data or an entire class from an already-trained model, without paying the cost of retraining from scratch. Privacy regulations like GDPR and India's DPDPA, copyright takedowns, and safety fixes all create situations where a deployed model needs to forget selected concepts on demand.

## The Zero-Shot Problem Statement

In practice, you often don't have the original training dataset anymore. Storage limits, privacy rules, or licensing constraints mean there is no forget set and no retain set available at deletion time.

In this **zero-shot (data-free)** setting, you only get two things:

1. The pretrained model weights.
2. The target class index (or set of classes) to erase.

Without retain samples to anchor the weights, naive gradient ascent quickly wrecks accuracy on the remaining classes. The goal is to drive forget accuracy to 0% while keeping accuracy on every other class intact and keeping membership-inference (MIA) leakage low.

## Where I Started: Zero-Shot Unlearning in CNNs

This research started as an IISc course project on zero-shot class unlearning in pretrained CNNs, tested from **LeNet-5** (MNIST) and **KarpathyNet** (CIFAR-10) up to **AlexNet** and **ResNet-50** (ImageNet). By synthesizing **class impressions** straight from the weights and applying a **tail-layer differential loss** (ascent on forget impressions, descent on retain impressions), we drove forget accuracy to ~0% while preserving retain accuracy, without touching a single real training image.

- Project Page: https://mahanthyalla.in/ZeroShotUnlearning/
- White Paper (PDF): https://mahanthyalla.in/ZeroShotUnlearning/WhitePaper_ZeroShotUnlearning.pdf
- Code: https://github.com/Mahanth-Maha/ZeroShotUnlearning

## M.Tech Thesis: LASER for Vision Transformers

CNNs keep most class-specific features in late convolutional layers. Vision Transformers (ViTs) mix patch tokens globally through self-attention, so class information is spread across the network and CNN-style tail edits don't transfer directly.

For my M.Tech (AI) thesis at the **Vision & AI Lab (VAL), IISc Bengaluru** (Feb 2025 to May 2026, advised by Prof. R. Venkatesh Babu), I developed **LASER (Layer-Aware Selective Erasure via Residual editing)**:

- **Strictly zero-shot:** Needs no training, forget, or retain data.
- **Layer-aware scoring:** Scores candidate Transformer blocks in the last 30% of the network using forget accuracy, retain accuracy, and membership-inference (MIA) AUC.
- **Low-rank (LoRA) residual edits:** Picks the best subset of up to 3 layers and applies compact low-rank residual edits.

### Key Results

- **ImageNet-1k (ViT-B/16):** **0.00%** forget accuracy, **80.01%** retain accuracy (**-0.19 pp** drop), and **0.30** mean MIA AUC.
- **Speed (1 GPU):** A single-layer edit finishes in **32 min (560x faster than retraining)**; the full multi-layer pipeline takes a median **2.2 h (136x faster**, range 105x to 171x).
- **Generality:** Works unchanged across **6 ViT/DeiT models (6M to 307M params)**, matching data-dependent baselines (SCRUB, SalUn) on retain accuracy while running **60x to 140x faster**.

> **Preprint & Code:** Read the preprint at https://mahanthyalla.in/Unlearn/laser.pdf (NeurIPS 2026 submission, withdrawn, as full 1,000-class validation requires ~2,200 A6000 GPU-hours). The LASER code repository (`github.com/Mahanth-Maha/LASER`) is currently private.

---

## Literature: Groundbreaking Machine Unlearning Papers

Prefer a searchable, filterable view? Open the interactive list at https://mahanthyalla.in/Unlearn/papers.html.

1. Gert & Poggio, 2000 – Incremental and Decremental Support Vector Machine Learning (NeurIPS)
   
   - https://papers.nips.cc/paper_files/paper/2000/hash/155fa09596c7e18e50b58eb7e0c6ccb4-Abstract.html

2. Karasuyama & Ichiro, 2009 – Multiple incremental decremental learning of support vector machines (NeurIPS)
   
   - https://dl.acm.org/doi/10.5555/2984093.2984196
   - https://proceedings.neurips.cc/paper_files/paper/2009/file/fc221309746013ac554571fbd180e1c8-Paper.pdf

3. Cao & Yang, 2015 – Towards Making Systems Forget with Machine Unlearning (IEEE S&P) 
   
   - First formal definition of unlearning sets the groundwork for everything.
     - https://www.ieee-security.org/TC/SP2015/papers-archived/6949a463.pdf 

4. Ginart et al., 2019 – Making AI Forget You: Data Deletion in Machine Learning (NeurIPS)
   
   - First scalable algorithm for data deletion in ML pipelines.
   - https://arxiv.org/abs/1907.05012
   - https://papers.nips.cc/paper_files/paper/2019/hash/cb79f8fa58b91d3af6c9c991f63962d3-Abstract.html

5. Ginart et al., 2020 – Certified Data Removal from Machine Learning Models (ICML)
   
   - First certified removal guarantees for linear models    Introduced rigorous deletion certificates and theoretical foundations
   - https://arxiv.org/abs/1911.03030
   - https://icml.cc/virtual/2020/poster/5895

6. Nguyen,et al., 2020 – Variational bayesian unlearning  (NeurIPS)
   
   - https://arxiv.org/abs/2010.12883
   - https://dl.acm.org/doi/10.5555/3495724.3497068
   - https://proceedings.neurips.cc/paper/2020/file/b8a6550662b363eb34145965d64d0cfb-Paper.pdf

7. Bourtoule et al., 2020 – Machine Unlearning [SISA Training] (IEEE S&P)
   
   - Most cited baseline; partition-retrain strategy that’s easy to present.
   - https://arxiv.org/pdf/1912.03817

8. Nasser , 2021 - Coded Machine Unlearning (IEEE)
   
   - https://ieeexplore.ieee.org/abstract/document/9458237

9. Golatkar et al., 2020 – Eternal Sunshine of the Spotless Net (NeurIPS)
   
   - Selective class forgetting in CNNs, benchmark reference work.
   - https://arxiv.org/abs/1911.04933
   - https://www.youtube.com/watch?v=OijT2gL7gyA 
   - https://openaccess.thecvf.com/content_CVPR_2020/papers/Golatkar_Eternal_Sunshine_of_the_Spotless_Net_Selective_Forgetting_in_Deep_CVPR_2020_paper.pdf
   - https://openaccess.thecvf.com/content_CVPR_2020/supplemental/Golatkar_Eternal_Sunshine_of_CVPR_2020_supplemental.pdf

10. Golatkar et al., 2020 – Forgetting Outside the Box (ECCV)
    
    - Forgetting from black-box model access — practical relevance.
    - https://arxiv.org/abs/2003.02960
    - https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123740375.pdf

11. Golatkar et al., 2021 – Mixed-Privacy Forgetting in Deep Networks (CVPR)
    
    - https://arxiv.org/abs/2012.13431

12. Laura et al., 2021 – Amnesiac Machine Learning (AAAI)
    
    - Statistical guarantees and multiple retraining-free methods.
    - https://arxiv.org/abs/2010.10981
    - https://cdn.aaai.org/ojs/17371/17371-13-20865-1-2-20210518.pdf

13. Sekhari et al., 2021 – Remember What You Want to Forget (NeurIPS)
    
    - Efficient removal while retaining accuracy — optimization-based.
    - https://neurips.cc/virtual/2021/poster/26644
    - https://arxiv.org/abs/2103.03279

14. Izzo et al., 2021 – Approximate Data Deletion in Machine Learning (ICLR)
    
    - Approximate but efficient data deletion framework.
    - https://arxiv.org/abs/2002.10077
    - https://par.nsf.gov/servlets/purl/10224695

15. Neel et al., 2021 – Descent-to-Delete : Gradient-Based Methods for Machine Unlearning (ICML)
    
    - First gradient-based unlearning method, important for scalability.
    - https://arxiv.org/abs/2007.02923

16. Chundawat et al., 2023 – Zero Shot Machine Unlearning (IEEE TIFS)
    
    - Highlights efficiency — useful transition paper toward "without data".
    - https://arxiv.org/abs/2201.05629
    - https://www.researchgate.net/publication/369890983_Zero-Shot_Machine_Unlearning
    - https://ieeexplore.ieee.org/document/10097553

17. Chundawat et al., 2023 - Fast Yet Effective Machine Unlearning (ARXIV)
    
    - https://arxiv.org/abs/2111.08947

18. Foster et al., 2022 – Fast Machine Unlearning (AISTATS)
    
    - One of the fastest retraining-efficient approaches.
    - https://arxiv.org/abs/2308.07707

## Deeper Nets - ViT's/GAN's/Diffusion's

20. Nguyen et al., 2024 – Forget-Me-Not: Efficient Unlearning for ViTs (CVPR)
    
    - Directly relevant to Vision Transformers
    - https://arxiv.org/abs/2303.17591
    - https://github.com/SHI-Labs/Forget-Me-Not 

21. Label-Agnostic Forgetting: A Supervision-Free Unlearning in Deep Models
    
    - https://arxiv.org/abs/2404.00506v2

22. MEMOIR: Lifelong Model Editing with Minimal Overwrite and Informed Retention for LLMs
    
    - https://arxiv.org/abs/2506.07899v1

23. Graceful Forgetting in Generative Language Models
    
    - https://arxiv.org/abs/2505.19715v1

## From VAL LAB  , IISc

18. Adapt then Unlearn: Exploring Parameter Space Semantics for Unlearning in Generative Adversarial Networks
    - `CODE` : https://anonymous.4open.science/r/Unlearning_GAN_Via_Few_Shot_Adaptation/README.md
    - https://arxiv.org/abs/2309.14054
    - https://openreview.net/forum?id=jAHEBivObO

# Surveys :

- 2022 A Survey of Machine Unlearning
  
  - https://arxiv.org/abs/2209.02299

- 2023 A Review on Machine Unlearning
  
  - https://link.springer.com/article/10.1007/s42979-023-01767-4

- 2023 Machine Unlearning: A Survey
  
  - https://dl.acm.org/doi/10.1145/3603620
  - http://dx.doi.org/10.48550/arXiv.2306.03558
  - https://www.researchgate.net/publication/37-1347520_Machine_Unlearning_A_Survey

- 2023 Machine Unlearning of Features and Labels
  
  - https://www.ndss-symposium.org/wp-content/uploads/2023/02/ndss2023_s87_paper.pdf

- 2024 Machine Unlearning: A Comprehensive Survey
  
  - https://arxiv.org/abs/2405.07406v2

- 2025 A survey on machine unlearning: Techniques and new emerged privacy - risks
  
  - https://www.sciencedirect.com/science/article/pii/S2214212625000481

- 2025 Digital forgetting in large language models: a survey of unlearning - methods
  
  - https://link.springer.com/article/10.1007/s10462-024-11078-6

### MORE::

* https://www.kaggle.com/code/tamlhp/machine-unlearning-the-right-to-be-forgotten/notebook

* Not All Wrong is Bad: Using Adversarial Examples for Unlearning
  
  - https://openreview.net/forum?id=BkrIQPREkn 

# Internaltional Conference on Machine Learning (ICML)

## 2020 ICML

* 2020 Certified Data Removal from Machine Learning Models
  
  - https://icml.cc/virtual/2020/poster/5895

## 2021 ICML

* 2021 Machine Unlearning for Random Forests ; (Jonathan Brophy, Daniel Lowd)
  
  - https://arxiv.org/abs/2009.05567

## 2022 ICML

(1 paper on Skin - Debiasing in the Context of Melanoma Classification)

## 2023 ICML

* 2023 Fast Federated Machine Unlearning with Nonlinear Functional Theory
  
  - https://icml.cc/virtual/2023/poster/23542 

* 2023 Forget Unlearning: Towards True Data-Deletion in Machine Learning
  
  - https://icml.cc/virtual/2023/poster/23753

* 2023 From Adaptive Query Release to Machine Unlearning
  
  - https://icml.cc/virtual/2023/poster/23690

## 2024 ICML

* 2024 In-Context Unlearning: Language Models as Few-Shot Unlearners 
  
  - http://icml.cc/virtual/2024/poster/34503

* 2024 The WMDP Benchmark: Measuring and Reducing Malicious Use with Unlearning
  
  - https://proceedings.mlr.press/v235/li24bc.html

* 2024 To Each (Textual Sequence) Its Own: Improving Memorized-Data Unlearning in Large Language Models
  
  - https://icml.cc/virtual/2024/poster/34529

* 2024 Towards Certified Unlearning for Deep Neural Networks
  
  - http://icml.cc/virtual/2024/poster/35136

* 2024 Verification of Machine Unlearning is Fragile
  
  - https://icml.cc/virtual/2024/poster/34147

## 2025 ICML

* 2025 A Certified Unlearning Approach without Access to Source Data
  
  - https://icml.cc/virtual/2025/poster/46268 

* 2025 Certified Unlearning for Neural Networks
  - https://icml.cc/virtual/2025/poster/46518

* 2025 Exploring Criteria of Loss Reweighting to Enhance LLM Unlearning
  
  - https://icml.cc/virtual/2025/poster/44163

* 2025 Fast Exact Unlearning for In-Context Learning Data for LLMs
  
  - https://icml.cc/virtual/2025/poster/45148

* 2025 Flexible, Efficient, and Stable Adversarial Attacks on Machine Unlearning
  
  - https://icml.cc/virtual/2025/poster/44738

* 2025 GRU: Mitigating the Trade-off between Unlearning and Retention for LLMs
  
  - https://icml.cc/virtual/2025/poster/45967

* 2025 Knowledge Swapping via Learning and Unlearning
  
  - https://icml.cc/virtual/2025/poster/46135   

* 2025 Machine Unlearning for Generative AI
  
  - https://icml.cc/virtual/2025/workshop/39956

* 2025 Not All Wrong is Bad: Using Adversarial Examples for Unlearning
  
  - https://icml.cc/virtual/2025/poster/46097

* 2025 SEMU: Singular Value Decomposition for Efficient Machine Unlearning
  
    http://icml.cc/virtual/2025/poster/44285

* 2025 System-Aware Unlearning Algorithms: Use Lesser, Forget Faster
  
  - https://icml.cc/virtual/2025/poster/45985

* 2025 Targeted Unlearning with Single Layer Unlearning Gradient
  
  - https://icml.cc/virtual/2025/poster/46379

* 2025 Towards LLM Unlearning Resilient to Relearning Attacks: A Sharpness-Aware Minimization Perspective and Beyond
  
  - https://icml.cc/virtual/2025/poster/43469

* 2025 Underestimated Privacy Risks for Minority Populations in Large Language Model Unlearning
  
  - https://icml.cc/virtual/2025/poster/45477

# NeurIPS - Neural Information Processing Systems

## 2019 NeurIPS

- 2019 – Making AI Forget You: Data Deletion in Machine Learning (NeurIPS) First scalable algorithm for data deletion in ML pipelines. 
  
  - https://arxiv.org/abs/1907.05012 
  - https://papers.nips.cc/paper_files/paper/2019/hash/cb79f8fa58b91d3af6c9c991f63962d3-Abstract.html

## 2020 NeurIPS

- 2020 Variational Bayesian Unlearning
  
  - https://neurips.cc/virtual/2020/poster/18547

## 2021 NeurIPS

- Adaptive Machine Unlearning
  
  - https://neurips.cc/virtual/2021/poster/26381

- Remember What You Want to Forget: Algorithms for Machine Unlearning
  
  - https://neurips.cc/virtual/2021/poster/26644

## 2022 NeurIPS

- QUARK: Controllable Text Generation with Reinforced Unlearning
  
  - https://neurips.cc/virtual/2022/poster/52999

- Prompt Certified Machine Unlearning with Randomized Gradient Smoothing and Quantization
  
  - https://neurips.cc/virtual/2022/poster/52899

- Adversarial Unlearning: Reducing Confidence Along Adversarial Directions
  
  - https://neurips.cc/virtual/2022/poster/54512

## 2023 NeurIPS

- Model Sparsity Can Simplify Machine Unlearning
  
  - https://neurips.cc/virtual/2023/poster/73048

- Hidden Poison: Machine Unlearning Enables Camouflaged Poisoning Attacks
  
  - https://neurips.cc/virtual/2023/poster/72092

- UltraRE: Enhancing RecEraser for Recommendation Unlearning via Error Decomposition
  
  - https://neurips.cc/virtual/2023/poster/72617

- Shared Adversarial Unlearning: Backdoor Mitigation by Unlearning Shared Adversarial Examples
  
  - https://neurips.cc/virtual/2023/poster/69874

- What Can We Learn from Unlearnable Datasets?
  
  - https://neurips.cc/virtual/2023/poster/69956

- Towards Unbounded Machine Unlearning
  
  - https://neurips.cc/virtual/2023/poster/71789

- Fast Model DeBias with Machine Unlearning
  
  - https://neurips.cc/virtual/2023/poster/72485

- Certified Minimax Unlearning with Generalization Rates and Deletion Capacity
  
  - https://neurips.cc/virtual/2023/poster/72765

## 2024 NeurIPS

- Large Language Model Unlearning
  
  - https://nips.cc/virtual/2024/poster/96383

- RWKU: Benchmarking Real-World Knowledge Unlearning for Large Language Models
  
  - https://nips.cc/virtual/2024/poster/97449

- Certified Machine Unlearning via Noisy Stochastic Gradient Descent
  
  - https://nips.cc/virtual/2024/poster/94094

- Unlearnable 3D Point Clouds: Class-wise Transformation Is All You Need
  
  - https://nips.cc/virtual/2024/poster/95089

- Direct Unlearning Optimization for Robust and Safe Text-to-Image Models
  
  - https://nips.cc/virtual/2024/poster/94956

- Ferrari: Federated Feature Unlearning via Optimizing Feature Sensitivity
  
  - https://nips.cc/virtual/2024/poster/94662

- WAGLE: Strategic Weight Attribution for Effective and Modular Unlearning in Large Language Models
  
  - https://nips.cc/virtual/2024/poster/94863

- Unified Gradient-Based Machine Unlearning with Remain Geometry Enhancement
  
  - https://nips.cc/virtual/2024/poster/94324

- UnSeg: One Universal Unlearnable Example Generator is Enough against All  Image Segmentation
  
  - https://nips.cc/virtual/2024/poster/94443

- Reversing the Forget-Retain Objectives: An Efficient LLM Unlearning Framework from Logit Difference
  
  - https://nips.cc/virtual/2024/poster/93326

- Unveiling and Mitigating Backdoor Vulnerabilities based on Unlearning Weight Changes and Backdoor Activeness
  
  - https://nips.cc/virtual/2024/poster/95499

- Large Language Model Unlearning via Embedding-Corrupted Prompts
  
  - https://nips.cc/virtual/2024/poster/94295

- UnlearnCanvas: Stylized Image Dataset for Enhanced Machine Unlearning - Evaluation in Diffusion Models
  
  - https://nips.cc/virtual/2024/poster/97469

- What makes unlearning hard and what to do about it
  
  - https://nips.cc/virtual/2024/poster/95259

- Langevin Unlearning: A New Perspective of Noisy Gradient Descent for Machine Unlearning
  
  - https://nips.cc/virtual/2024/poster/96754

- Data Attribution for Text-to-Image Models by Unlearning Synthesized Images
  
  - https://nips.cc/virtual/2024/poster/93886

- Soft Prompt Threats: Attacking Safety Alignment and Unlearning in Open-Source LLMs through the Embedding Space
  
  - https://nips.cc/virtual/2024/poster/96148

- Boosting Alignment for Post-Unlearning Text-to-Image Generative Models
  
  - https://nips.cc/virtual/2024/poster/96330   

- Single Image Unlearning: Efficient Machine Unlearning in Multimodal Large Language Models
  
  - https://nips.cc/virtual/2024/poster/94704

- CURE4Rec: A Benchmark for Recommendation Unlearning with Deeper Influence
  
  - https://nips.cc/virtual/2024/poster/97491

- Reconstruction Attacks on Machine Unlearning: Simple Models are Vulnerable
  
  - https://nips.cc/virtual/2024/poster/94032

# ICLR

## 2022 ICLR

- Adversarial Unlearning of Backdoors via Implicit Hypergradient
  
  - https://iclr.cc/virtual/2022/poster/6180

## 2023 ICLR

- GNNDelete: A General Strategy for Unlearning in Graph Neural Networks
  
  - https://iclr.cc/virtual/2023/poster/11746

- Machine Unlearning of Federated Clusters
  
  - https://iclr.cc/virtual/2023/poster/11362

## 2024 ICLR

- Label-Agnostic Forgetting: A Supervision-Free Unlearning in Deep Models
  
  - https://iclr.cc/virtual/2024/poster/18610

- Machine Unlearning for Image-to-Image Generative Models
  
  - https://iclr.cc/virtual/2024/poster/19288

- SalUn: Empowering Machine Unlearning via Gradient-based Weight Saliency in Both Image Classification and Generation
  
  - https://iclr.cc/virtual/2024/poster/18130

## 2025 ICLR

- Benchmarking Vision Language Model Unlearning via Fictitious Facial Identity Dataset
  - https://iclr.cc/virtual/2025/poster/31229

- Towards Robust and Parameter-Efficient Knowledge Unlearning for LLMs
  
  - https://iclr.cc/virtual/2025/poster/31216

- MUSE: Machine Unlearning Six-Way Evaluation for Language Models
  
  - https://iclr.cc/virtual/2025/poster/29559

- Hessian-Free Online Certified Unlearning
  
  - https://iclr.cc/virtual/2025/poster/30533

- Machine Unlearning Fails to Remove Data Poisoning Attacks
  
  - https://iclr.cc/virtual/2025/poster/30218

- On Large Language Model Continual Unlearning
  
  - https://iclr.cc/virtual/2025/poster/30382

- DynFrs: An Efficient Framework for Machine Unlearning in Random Forest
  
  - https://iclr.cc/virtual/2025/poster/28390

- Chain-of-Thought Provably Enables Learning the (Otherwise) Unlearnable
  
  - https://iclr.cc/virtual/2025/poster/29898

- Scalable and Certifiable Graph Unlearning: Overcoming the Approximation Error Barrier
  
  - https://iclr.cc/virtual/2025/poster/28301

- Selective Unlearning via Representation Erasure Using Domain Adversarial Training
  
  - https://iclr.cc/virtual/2025/poster/30023

- Unified Parameter-Efficient Unlearning for LLMs
  
  - https://iclr.cc/virtual/2025/poster/27670

- Adversarial Machine Unlearning
  
  - https://iclr.cc/virtual/2025/poster/28088

- Unlearning or Obfuscating? Jogging the Memory of Unlearned LLMs via Benign Relearning
  
  - https://iclr.cc/virtual/2025/poster/28883

- LLM Unlearning via Loss Adjustment with Only Forget Data
  
  - https://iclr.cc/virtual/2025/poster/30903

- Controllable Unlearning for Image-to-Image Generative Models via $\epsilon$-Constrained Optimization
  
  - https://iclr.cc/virtual/2025/poster/30696

- Unlearning-based Neural Interpretations
  
  - https://iclr.cc/virtual/2025/poster/29768

- The Utility and Complexity of In- and Out-of-Distribution Machine Unlearning
  
  - https://iclr.cc/virtual/2025/poster/30223

- Unlearn and Burn: Adversarial Machine Unlearning Requests Destroy Model Accuracy
  
  - https://iclr.cc/virtual/2025/poster/30919

- Rethinking LLM Unlearning Objectives: A Gradient Perspective and Go Beyond
  
  - https://iclr.cc/virtual/2025/poster/28734

- Data Unlearning in Diffusion Models
  
  - https://iclr.cc/virtual/2025/poster/29573

- Adversarial Mixup Unlearning
  
  - https://iclr.cc/virtual/2025/poster/30273

- Catastrophic Failure of LLM Unlearning via Quantization
  
  - https://iclr.cc/virtual/2025/poster/28528

- Towards Effective Evaluations and Comparisons for LLM Unlearning Methods
  
  - https://iclr.cc/virtual/2025/poster/27842

- How Far Are We from True Unlearnability?
  
  - https://iclr.cc/virtual/2025/poster/30194

- Score Forgetting Distillation: A Swift, Data-Free Method for Machine Unlearning in Diffusion Models
  
  - https://iclr.cc/virtual/2025/poster/28804

- Machine Unlearning via Simulated Oracle Matching
  
  - https://iclr.cc/virtual/2025/poster/31050

- Provable unlearning in topic modeling and downstream tasks
  
  - https://iclr.cc/virtual/2025/poster/28973

- A Probabilistic Perspective on Unlearning and Alignment for Large Language Models
  
  - https://iclr.cc/virtual/2025/poster/30975

- A Closer Look at Machine Unlearning for Large Language Models
  
  - https://iclr.cc/virtual/2025/poster/29714

- Towards Scalable Exact Machine Unlearning Using Parameter-Efficient Fine-Tuning
  
  - https://iclr.cc/virtual/2025/poster/28344

# CVPR

## 2022 CVPR

- Deep Unlearning via Randomized Conditionally Independent Hessians
  
  - https://arxiv.org/abs/2204.07655

## 2023 CVPR

- Scissorhands: Exploiting the Persistence of Importance Hypothesis for LLM KV Cache Compression at Test Time
  
  - https://proceedings.neurips.cc/paper_files/paper/2023/hash/a452a7c6c463e4ae8fbdc614c6e983e6-Abstract-Conference.html
  - https://arxiv.org/abs/2401.06187
  - https://dl.acm.org/doi/10.5555/3666122.3668401

- ERM-KTP: Knowledge-Level Machine Unlearning via Knowledge Transfer
  
  - https://cvpr.thecvf.com/virtual/2023/poster/21423

- CUDA: Convolution-Based Unlearnable Datasets
  
  - https://cvpr.thecvf.com/virtual/2023/poster/21010

- Boundary Unlearning: Rapid Forgetting of Deep Networks via Shifting the Decision Boundary
  
  - https://cvpr.thecvf.com/virtual/2023/poster/21757

- Unlearnable Clusters: Towards Label-Agnostic Unlearnable Examples
  
  - https://cvpr.thecvf.com/virtual/2023/poster/22998

## 2024 CVPR

- Generative Unlearning for Any Identity
  
  - https://cvpr.thecvf.com/virtual/2024/poster/29938

- Forget-Me-Not: Learning to Forget in Text-to-Image Diffusion Models
  
  - https://openaccess.thecvf.com/content/CVPR2024W/MMFM/html/Zhang_Forget-Me-Not_Learning_to_Forget_in_Text-to-Image_Diffusion_Models_CVPRW_2024_paper.html

- Continual Forgetting for Pre-trained Vision Models
  
  - https://cvpr.thecvf.com/virtual/2024/poster/31873

## 2025 CVPR

- Unlearning through Knowledge Overwriting: Reversible Federated Unlearning via Selective Sparse Adapter
  
  - https://cvpr.thecvf.com/virtual/2025/poster/35107

- Decoupled Distillation to Erase: A General Unlearning Method for Any Class-centric Tasks
  
  - https://cvpr.thecvf.com/virtual/2025/poster/33956

- NoT: Federated Unlearning via Weight Negation
  
  - https://cvpr.thecvf.com/virtual/2025/poster/34029

- Towards Source-Free Machine Unlearning
  
  - https://cvpr.thecvf.com/virtual/2025/poster/34266

- The Illusion of Unlearning: The Unstable Nature of Machine Unlearning in Text-to-Image Diffusion Models
  
  - https://cvpr.thecvf.com/virtual/2025/poster/33746

- LoTUS: Large-Scale Machine Unlearning with a Taste of Uncertainty
  
  - https://cvpr.thecvf.com/virtual/2025/poster/33292

# AAAI

# ICCV

## 2025 ICCV

- Holistic Unlearning Benchmark: A Multi-Faceted Evaluation for Text-to-Image Diffusion Model Unlearning
  
  - https://saemi410.github.io/HUB/

- Reminiscence Attack on Residuals: Exploiting Approximate Machine Unlearning for Privacy
  
  - https://arxiv.org/abs/2507.20573

- Forgetting Through Transforming: Enabling Federated Unlearning via Class-Aware Representation Transformation
  
  - https://arxiv.org/abs/2410.06848

- Robust Machine Unlearning for Quantized Neural Networks via Adaptive Gradient Reweighting with Similar Labels
  
  - https://arxiv.org/abs/2503.13917

- SAUCE: Selective Concept Unlearning in Vision-Language Models with Sparse Autoencoders
  
  - https://arxiv.org/abs/2503.14530

- ZIUM: Zero-Shot Intent-Aware Adversarial Attack on Unlearned Model
  
  - https://arxiv.org/abs/2507.21985

- MUNBa: Machine Unlearning via Nash Bargaining
  
  - https://arxiv.org/abs/2411.15537

- Invisible Watermarks, Visible Gains: Steering Machine Unlearning with Bi-Level Watermarking Design
  
  - https://arxiv.org/abs/2508.10065

- Learning to Unlearn while Retaining: Combating Gradient Conflicts in Machine Unlearning
  
  - https://arxiv.org/abs/2503.06339
