# Zhao Liu · 刘照

I work on multilingual document checks and the reliability of AI evaluation. My starting point is a small change that should alter a decision, such as a filing that keeps the same end date but changes the reporting period.

[ORCID](https://orcid.org/0009-0005-0777-8071) · [Research on Chinese financial text](https://doi.org/10.2991/hsmet-19.2019.16)

## Two checks you can run

| Question | Example | Run from the repository root |
| --- | --- | --- |
| Does a corrected filing require review, or is evidence still missing? | [FinTrace HK](https://github.com/liuzhao48252/fintrace-approval-checks) · Six synthetic events. A recorded run gets 5/6 binary decisions and 3/6 exact routes right. | `python3 score.py` · standard library |
| Can a structurally valid notice point to an obsolete paragraph? | [English and French notices](https://github.com/liuzhao48252/digit-itb-synthetic-notices) · Five inputs checked against structure, a current catalog and a historical one. | `python3 verify.py` · requires `jsonschema==4.26.0` |

## Software development

My software work includes data analysis, model evaluation and text detection. The examples here use synthetic data so other people can inspect every input and expected result.

## Work in public projects

- **Translation metrics** · I [reported a crash in LightEval](https://github.com/huggingface/lighteval/issues/1561) when a sample contains multiple predictions. Two contributors proposed fixes in [#1562](https://github.com/huggingface/lighteval/pull/1562) and [#1567](https://github.com/huggingface/lighteval/pull/1567).
- **Financial tables** · I [proposed a check in RAG-Anything](https://github.com/HKUDS/RAG-Anything/pull/574) for Traditional Chinese continuation markers. A continuation of a balance sheet should join the preceding table. A cash flow statement with matching columns should stay separate.

If you reproduce a result or find a counterexample, please include the repository revision and a synthetic input in the relevant issue tracker.

我关注跨语言文档核验和评测工具本身的可靠性。欢迎用不含客户信息的合成案例复测，尤其是只改变一个字段就能改变判断的反例。
