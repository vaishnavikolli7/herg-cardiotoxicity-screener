# hERG Cardiotoxicity & Phytochemical Safety Screener

SMILES-based screener to flag hERG liability for phytochemicals.

**Model:** LightGBM on 655 compounds
**Validation:** Scaffold-split | ROC-AUC 0.78 | MCC 0.51

### Results
| Compound | hERG Prob | Verdict |
| Terfenadine | 0.995 | Known Blocker |
| Berberine | 0.993 | High Risk (Out-of-Domain) |
| Withaferin A | 0.478 | Borderline |
| Quercetin | 0.017 | Safe |

Built for fun, validated like research.
