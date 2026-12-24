# Zhao Liu · 刘照

I build small, reproducible tests for multilingual retrieval and financial AI. I look for cases where a score improves but the decision is still wrong, or a number is right but the cited source is wrong.

[Try the FinTrace demo](https://liuzhao48252.github.io/fintrace-approval-checks/) · [ORCID](https://orcid.org/0009-0005-0777-8071) · [Chinese financial text](https://doi.org/10.2991/hsmet-19.2019.16) · [Agent selection preprint](https://doi.org/10.2139/ssrn.7758058)

## Two experiments to start with

**[Bilingual retrieval](https://github.com/liuzhao48252/bilingual-retrieval-evals)** · Ask for a rule that requires an escort, then reverse the question. In an [external run](https://github.com/webmachinelearning/built-in-ai-evals/issues/3#issuecomment-7875283465), the reference encoder moved in the requested direction on 19 of 20 pairs but ranked both rules correctly on only four. I wrote the synthetic examples and [compared the metrics](https://github.com/webmachinelearning/built-in-ai-evals/issues/3#issuecomment-7924872430). The repository includes a local ONNX runner and a replay of the published margins.

**[FinTrace HK](https://github.com/liuzhao48252/fintrace-approval-checks)** · Should a corrected filing go back to a reviewer, or is evidence still missing? A local Qwen2.5-3B run got 5/6 stop decisions and 3/6 exact routes right. In the [interactive demo](https://liuzhao48252.github.io/fintrace-approval-checks/), change the final two answers to HOLD and compare both scores. [Notebook](https://github.com/liuzhao48252/fintrace-approval-checks/blob/main/FinTrace.ipynb) · [Original scenario](https://github.com/finos-labs/ai-evals-framework/issues/41)

## Four more checks you can run

| Question | Material | From the project directory |
|---|---|---|
| [When do risk limits change the selected agent?](https://github.com/liuzhao48252/agent-risk-thresholds) | 21 configurations from two snapshots of the same benchmark | `python3 thresholds.py` |
| [Which expense supports this amount?](https://github.com/liuzhao48252/financial-evidence-evals) | Six deliberately constructed answers to an invented ledger | `python3 evidence.py` |
| [When should a name match be rejected?](https://github.com/liuzhao48252/entity-disambiguation-evals) | 84 fictional English and Chinese cases, five rule-based methods | `python3 entities.py --predictions` |
| [Can a bilingual notice cite an obsolete paragraph?](https://github.com/liuzhao48252/digit-itb-synthetic-notices) | Five synthetic notices, three validation modes | `python3 verify.py` with `jsonschema==4.26.0` |

## Contributions to other projects

- **Financial tables** · [RAG-Anything merged my patch](https://github.com/HKUDS/RAG-Anything/pull/574) for Traditional Chinese continuation markers. A balance sheet can continue across pages while a cash flow statement with matching columns stays separate.
- **Translation metrics** · I [reported a crash in LightEval](https://github.com/huggingface/lighteval/issues/1561) when a sample has multiple predictions. Two contributors proposed fixes in [#1562](https://github.com/huggingface/lighteval/pull/1562) and [#1567](https://github.com/huggingface/lighteval/pull/1567).
- **Evaluation state** · I [reported score accumulation in lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval/issues/1745) when OCRBench evaluations share a process.

I also work on data analysis and text detection. If you find a counterexample, share the revision, settings and a synthetic input in the relevant repository.

我关注跨语言文档核验和评测工具本身的可靠性。欢迎用合成案例复测，尤其是只改变一个字段就能改变判断的反例。请勿提交客户数据。
