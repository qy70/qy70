<p align="center">
  <img src="https://raw.githubusercontent.com/qy70/qy-workspace/main/assets/brand/brand-icon.png" alt="QY" width="76" height="76">
</p>

<h1 align="center">Jiahua Wang · Qianyu</h1>

<p align="center">
  <strong>AI Systems &amp; Product Engineer</strong><br>
  I build tools that let people review AI work, correct it and verify the result.
</p>

<p align="center">
  <a href="https://ssrqy.cn/en/"><img src="https://img.shields.io/badge/Website-ssrqy.cn-27272a?style=flat-square" alt="Website ssrqy.cn"></a>
  <a href="https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.2"><img src="https://img.shields.io/badge/Flagship-QY_Workspace-2f6fed?style=flat-square" alt="QY Workspace beta"></a>
  <a href="mailto:qy20040625@gmail.com"><img src="https://img.shields.io/badge/Email-qy20040625%40gmail.com-27272a?style=flat-square" alt="Email"></a>
</p>

---

## [QY Workspace](https://github.com/qy70/qy-workspace) · Human approval and retries

[**Watch the 93-second recording**](https://ssrqy.cn/en/projects/agents/#agents-walkthrough) · [Mac public beta and release notes](https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.2)

A fictional maintenance ticket starts with a prepared draft. Watch a reviewer override the decision in an isolated English workspace, then see the same request replayed once without repeating the action. The approval and sequential retry run locally.

[Review a duplicate lead in your browser](https://ssrqy.cn/en/projects/operations/#lead-review) · Two teams submit the same contact. Check the evidence, assign one owner and replay the second submission.

## Two examples you can run

Use Node.js 18 or later. Both examples run offline with synthetic data, without package installation or API keys.

| Example | What to verify |
| --- | --- |
| [Commission ledger](https://github.com/qy70/qianyu-workbench#run-the-ledger-locally) | A cross-month refund leaves $6 to recover. A retry adds zero entries and leaves the balance unchanged. |
| [Memory retrieval](https://github.com/qy70/ta-long-memory#reproduce-the-retrieval-example) | Inspect the context selected for a coffee shop question. Then see how retrieval stops when the required rules exceed the budget. |

<p align="center">
  <a href="https://github.com/qy70/qy-workspace">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qy70/qy-workspace/main/assets/screenshots/workspace-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/qy70/qy-workspace/main/assets/screenshots/workspace-light.png">
      <img src="https://raw.githubusercontent.com/qy70/qy-workspace/main/assets/screenshots/workspace-dark.png" alt="QY Workspace project dashboard" width="96%">
    </picture>
  </a>
</p>

## Projects and source availability

| Project | What it does | What's public |
| --- | --- | --- |
| [QY Workspace](https://github.com/qy70/qy-workspace) | Assign work to local AI tools and approve the results. | Apple Silicon beta, docs and schemas; proprietary core |
| [Ta (祂)](https://github.com/qy70/ta-long-memory) | Recall and correct memories across conversations. | MIT retrieval and tool-gating modules; full app source is private |
| [Qianyu Workbench](https://github.com/qy70/qianyu-workbench) | Review AI drafts and settle commissions without model arithmetic. | MIT BigInt ledger engine; desktop app and private integrations are closed |
| [Qianyu QQ Agent (千鱼)](https://github.com/qy70/qianyu) | Run and manage a Windows QQ bot locally. | GPL-3.0 program source; assets and third-party components have separate terms |

---

<p align="center">
  <a href="https://ssrqy.cn/">ssrqy.cn (中文)</a> &nbsp;·&nbsp; <a href="https://ssrqy.cn/en/">ssrqy.cn/en (English)</a> &nbsp;·&nbsp; <a href="mailto:qy20040625@gmail.com">qy20040625@gmail.com</a>
</p>
