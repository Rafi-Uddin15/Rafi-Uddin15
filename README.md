# Rafi Uddin

Machine learning and data analysis, Dhaka, Bangladesh.

I build small, reproducible studies: a clear question, a public dataset, an evaluation that
cannot leak, and results reported as measured, including when the answer is "no". Each
repository below has a package, tests, CI and a README whose numbers come from committed result
files.

## Research projects

| Project | Question | Finding |
| :--- | :--- | :--- |
| [dental-opg-ssl](https://github.com/Rafi-Uddin15/dental-opg-ssl) | Does semi-supervised learning (FixMatch, Mean Teacher) recover accuracy when only 20-50% of dental panoramic X-rays are labelled? | No: both match or trail the supervised baseline; more labels (macro-AUROC 0.59 at 20% to 0.72 at 100%) help, unlabelled images do not. |
| [fish-fry-counting](https://github.com/Rafi-Uddin15/fish-fry-counting) | How well do YOLO detectors count live and dead fish fry in a tank they have never seen? | The published split leaks near-identical frames; on unseen sessions counting error rises by about 30%. Live counts stay within 1.5%, and 99.7% of frames with a dead fry are flagged. |
| [youtube-comment-mining](https://github.com/Rafi-Uddin15/youtube-comment-mining) | Do negative YouTube comments get more likes than positive ones? | No, within the same video, on 834,778 comments from 3,958 videos; an earlier 3.2x figure came from a single comment. |
| [Healthcare-Claims-Risk-Engine](https://github.com/Rafi-Uddin15/Healthcare-Claims-Risk-Engine) | Do provider-network features find Medicare provider fraud better than claim aggregates? | No: aggregates reach PR-AUC about 0.70; network features carry signal alone but add under 0.005 on top. |
| [RetiNet-Pro](https://github.com/Rafi-Uddin15/RetiNet-Pro) | Diabetic retinopathy grading with a Swin Transformer V2 and Grad-CAM, in a local Streamlit app | Leakage-free 5-fold out-of-fold results on APTOS 2019: quadratic weighted kappa 0.907, 83.6% five-grade accuracy. |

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
- Portfolio: [rafi-uddin-portfolio.vercel.app](https://rafi-uddin-portfolio.vercel.app)
- Email: rafiuddinofficial@gmail.com
