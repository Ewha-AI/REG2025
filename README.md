# REG2025: REport Generation in Pathology using Pan-Asia Giga-pixel WSIs

<div align="center">
  <img src="./MICCAI2025_gallery/REG2025_banner.png" width="100%" />
</div>

<div align="center">

[![Paper](https://img.shields.io/badge/arXiv-2609.00866-b31b1b.svg)](https://arxiv.org/abs/2609.00866)
[![Challenge](https://img.shields.io/badge/MICCAI-2025-blue)](https://reg2025.grand-challenge.org/)
[![License](https://img.shields.io/badge/Dataset%20License-CC%20BY--NC--SA%204.0-lightgrey)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

</div>

## Overview

**REG2025** is an international computational pathology benchmark established through the MICCAI 2025 Challenge for automated pathology report generation from whole-slide images (WSIs).

This project aims to advance clinically grounded pathology report generation by systematically evaluating vision-language models (VLMs) and multimodal learning approaches. It provides a large-scale, clinically curated, multi-institutional WSI–report dataset and a composite evaluation framework that assesses both linguistic quality and clinically relevant diagnostic content.

## Dataset

The REG2025 dataset comprises **10,494 WSI–report pairs** collected from five medical institutions across South Korea, Japan, India, Türkiye, and Germany.

- **Organs:** Breast, bladder, cervix, colorectum, lung, prostate, and stomach.
- **Diagnostic categories:** Malignant, premalignant, benign, and non-neoplastic entities.
- **Image format:** De-identified H&E-stained WSIs at 20× magnification, provided in TIFF format.
- **Report standardization:** College of American Pathologists (CAP) guidelines and the WHO Classification of Tumours.
- **License:** CC BY-NC-SA 4.0.

| Dataset Split | Number of Cases |
|:---|---:|
| Training | 8,494 |
| Test Phase 1 | 1,000 |
| Test Phase 2 | 1,000 |
| **Total** | **10,494** |

Test Phase 2 includes 500 Pan-Asian and 500 European samples to assess cross-regional generalization.

For further details and data access, please visit the [official REG2025 Challenge website](https://reg2025.grand-challenge.org/).

## Evaluation

REG2025 employs a composite evaluation framework that integrates conventional natural language generation metrics with clinically relevant metrics.

- **ROUGE:** Textual overlap between generated and reference reports.
- **BLEU:** N-gram correspondence between generated and reference reports.
- **KEY Score:** Jaccard similarity between extracted clinical keyword sets.
- **EMB Score:** Semantic similarity based on biomedical language model embeddings.

The overall REG Ranking Score is calculated as:

$$
\text{Ranking Score} =
0.15(\text{ROUGE}+\text{BLEU})
+0.4\,\text{KEY}
+0.3\,\text{EMB}
$$

The final challenge score is computed as:

$$
\text{Final Score} =
0.2\,\text{Phase 1 Score}
+0.8\,\text{Phase 2 Score}
$$

## Challenge Results

The REG2025 Challenge attracted **389 participants from 40 countries**, with 24 teams submitting results across the challenge phases.

The challenge provides a systematic comparison of diverse computational pathology approaches, including vision-language foundation models, multiple-instance learning, hierarchical diagnostic models, retrieval-augmented generation, and cross-modal Transformers.

- [Official Challenge Website](https://reg2025.grand-challenge.org/)
- [Leaderboard](./leaderboard)
- [Paper](https://arxiv.org/abs/2609.00866)

## Citation

If you find the REG2025 dataset, benchmark, or evaluation framework useful in your research, please cite our paper:

```bibtex
@misc{lee2026benchmarkingvisionlanguagemodelsautomated,
      title={Benchmarking Vision-Language Models for Automated Pathology Diagnosis and Report Generation}, 
      author={Yumi Lee and Harim Oh and Hyoryung Kim and Minji Kim and Eunsu Kim and Hyeseong Lee and Junya Fukuoka and Andrey Bychkov and Jijgee Munkhdelger and Rajiv Kumar Kaushal and Ayushi Sahay and Rajni Yadav and Bharathi Prabakaran and Sulen Sarioglu and Serdar Balcı and Ilknur Turkmen and Yuri Tolkach and Christian Harder and Julian Westerdorf and Reinhard Buettner and Audun Ljone Henriksen and Sepp De Raedt and Byung Hyun Lee and Sungjin Lim and Joohoon Lee and Gwanghyun Kim and Se Young Chun and Suryakant Singh and Saarthak Kapse and Prateek Prasanna and Kyung A Kim and Yousun Kang and Sehwan Yoo and Sungman Hong and Shubham Innani and Michael Feldman and Spyridon Bakas and Ujjwal Baid and Prasad Dutande and Suhas Gajare and Bhakti Baheti and Serkan Sökmen and Ece Tuğba Cebeci and Ahmet Halıcı and Musa Balcı and Kardelen Peçenek and Srividhya Sainath and Kyongseok Jang and Messi H. J. Lee and Noorul Wahab and Bodong Du and Jiaming Zhang and Qixiang Zhang and Jang-Hwan Choi and Sangjeong Ahn},
      year={2026},
      eprint={2609.00866},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2609.00866},
}
```

## Contact

For questions regarding the dataset, evaluation framework,
or challenge, please contact: eumi@ewha.ac.kr
