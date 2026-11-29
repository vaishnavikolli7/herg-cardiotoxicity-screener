# hERG Cardiotoxicity & Phytochemical Safety Screener

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vaishnavikolli7/herg-cardiotoxicity-screener/blob/main/hERG%20cardiotoxicity%20and%20phytochemical%20safety%20screener.ipynb)

Built on **Google Colab** using Python, RDKit & LightGBM.

SMILES-based screener to flag hERG liability for phytochemicals.

**Model:** LightGBM on 655 compounds
**Validation:** Scaffold-split | ROC-AUC 0.78 | MCC 0.51

### Results
| Compound | hERG Prob | Verdict |
| Terfenadine | 0.995 | Known Blocker |
| Berberine | 0.993 | High Risk (Out-of-Domain) |
| Withaferin A | 0.478 | Borderline |
| Quercetin | 0.017 | Safe |

> Note: Code was developed with AI-assisted coding on Google Colab. Problem framing, compound selection, validation design, and interpretation were done by the author.

Built for fun, validated like research.
