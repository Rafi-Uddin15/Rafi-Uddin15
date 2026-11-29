# Rafi Uddin

Machine learning researcher, Dhaka, Bangladesh. Applying for MSc programmes in AI and machine
learning.

I design rigorous machine-learning studies: a sharp question, a public dataset, leakage-proof
evaluation and results that hold up under scrutiny. Each repository below is a tested Python
package with CI, and every number in its README comes from committed result files.

## Research projects

| Project | Question | Finding |
| :--- | :--- | :--- |
| [dental-opg-ssl](https://github.com/Rafi-Uddin15/dental-opg-ssl) | Does semi-supervised learning (FixMatch, Mean Teacher) recover accuracy when only 20-50% of dental panoramic X-rays are labelled? | Labelled data drives the gains (macro-AUROC 0.59 at 20% to 0.72 at 100% labels); at this scale annotation budget matters more than unlabelled images. |
| [fish-fry-counting](https://github.com/Rafi-Uddin15/fish-fry-counting) | How well do YOLO detectors count live and dead fish fry in a tank they have never seen? | Evaluated on whole unseen tank sessions: mAP50 0.950, live counts within 1.5%, and 99.7% of frames containing a dead fry flagged. |
| [youtube-comment-mining](https://github.com/Rafi-Uddin15/youtube-comment-mining) | Do negative YouTube comments get more likes than positive ones? | No measurable within-video effect across 834,778 comments on 3,958 videos; the earlier 3.2x figure traced back to a single outlier comment. |
| [Healthcare-Claims-Risk-Engine](https://github.com/Rafi-Uddin15/Healthcare-Claims-Risk-Engine) | Do provider-network features find Medicare provider fraud better than claim aggregates? | Network features are informative but redundant: claim aggregates already capture their signal, reaching PR-AUC 0.70. |
| [RetiNet-Pro](https://github.com/Rafi-Uddin15/RetiNet-Pro) | Diabetic retinopathy grading with a Swin Transformer V2 and Grad-CAM, in a local Streamlit app | Out-of-fold results on APTOS 2019: quadratic weighted kappa 0.907, 83.6% five-grade accuracy, 99.1% sensitivity for any retinopathy. |

## Publication

**Interpretable Illness-Category Classification from Drug Attributes Using XGBoost with SHAP
Explanations: A Study on the Pharma-Safe Index Dataset.**
B. Hoque, R. Uddin, K. Shams, M. M. Hossain, F. Tasnim, M. R. A. Rashid, R. ul Islam,
M. S. H. Khan. *2025 International Conference on Quantum Photonics, Artificial Intelligence, and
Networking (QPAIN)*, IEEE, July 2025.
[doi:10.1109/QPAIN66474.2025.11172160](https://doi.org/10.1109/QPAIN66474.2025.11172160)

Six classifiers compared on Indonesian pharmaceutical data; XGBoost reached 99.52% accuracy, with
SHAP values used to explain its predictions.

## Other projects

- [autodesks-agent](https://github.com/Rafi-Uddin15/autodesks-agent): a LangGraph multi-agent
  customer-support demo (router, billing and tech agents, review loop) with a FastAPI backend and
  Streamlit chat; the billing and server tools are mock functions.
- [Air-Quality-Advisor](https://github.com/Rafi-Uddin15/Air-Quality-Advisor): an Arduino
  (MQ-135, DHT11) logger with a Streamlit dashboard and rule-based ventilation advice.

## Tools

Python (PyTorch, scikit-learn, XGBoost, pandas), SQL, Docker, Git and GitHub Actions.

## Contact

- LinkedIn: [linkedin.com/in/rafi-uddin-io](https://www.linkedin.com/in/rafi-uddin-io/)
- Google Scholar: [profile](https://scholar.google.com/citations?user=QxcDcOwAAAAJ&hl=en)
- Portfolio: [rafi-uddin.vercel.app](https://rafi-uddin.vercel.app)
- Email: rafiuddinofficial@gmail.com
