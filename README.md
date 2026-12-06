# Soubhik Das

**AI evaluation & reliability engineer — measuring when models fail, not just how often they pass.**

I build small, reproducible evaluation harnesses that probe AI systems under distribution shift, perturbation and selection bias, and report uncertainty honestly (confidence intervals, paired designs, calibration, deflated metrics). Eight years shipping AI/ML products; focus on RAG, LLM systems and applied evals.

## Evaluation labs (live, run in your browser, no backend)

| Domain | Project | What it measures |
|---|---|---|
| Vision-language models | [VLM Robustness Lab](https://soubhik-theallrounder.github.io/vlm-robustness-lab/) · [code](https://github.com/soubhik-theallrounder/vlm-robustness-lab) | Real CLIP inference in-browser on controlled scenes; accuracy vs. blur, noise, low light, occlusion, pixelation; paired design with Wilson 95% CIs |
| Healthcare ML | [Clinical Risk Model Auditor](https://soubhik-theallrounder.github.io/clinical-risk-auditor/) · [code](https://github.com/soubhik-theallrounder/clinical-risk-auditor) | AUROC vs. calibration under covariate, measurement and prevalence shift; decision-curve net benefit; recalibration |
| Quantitative finance | [Backtest Overfitting Lab](https://soubhik-theallrounder.github.io/backtest-overfitting-lab/) · [code](https://github.com/soubhik-theallrounder/backtest-overfitting-lab) | Deflated Sharpe Ratio and Probability of Backtest Overfitting (CSCV) on simulated markets |

All data is simulated or synthetic; the point is the methodology.

## Principles
- Report intervals, not point estimates.
- Control the variable you change; pair samples.
- Separate ranking quality from calibration.
- Make every result reproducible from a seed.

## Contact
[LinkedIn](https://www.linkedin.com/in/soubhikdas-thedeveloper) · soubhik11das@gmail.com · Pune, India (open to remote / relocation)
