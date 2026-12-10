<p><img src="assets/harbor-cover.webp" width="100%" alt="Jilin Yu. A harbor scene with a magnifying lens trained on a workboat."></p>

When a model answers a question about an image, I want to know **where it looked**. I’m a master’s student at **Tsinghua University** in Shenzhen. I build agents that use tools to inspect images and retrieval systems that trace an answer back to a passage, chart, or table.

[✉ Email](mailto:yujl24@mails.tsinghua.edu.cn) &nbsp;·&nbsp; [🤗 Hugging Face](https://huggingface.co/yujl24)

## 🧭 SAGE <sub>· AAAI 2027</sub>

*Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning*

We trained 4B and 9B orchestrators to decide when an image needs a closer look. The orchestrator gives a subagent a task and a visual skill for carrying it out. The subagent sends back a short report, sometimes with the image crop that answers the question.

**[Paper](https://arxiv.org/abs/2612.11154)** · [Code](https://github.com/VoyageWang/SAGE) · Models [4B](https://huggingface.co/yujl24/SAGE-4B) / [9B](https://huggingface.co/yujl24/SAGE-9B) · [Training data](https://huggingface.co/datasets/yujl24/SAGE-SFT-8K)

<details>
<summary><strong>See one run</strong> · What color is the lettering on the boat?</summary>

The subagent uses the <code>region_crop_read</code> skill to enlarge the lettering on the hull. It sends the crop back to the orchestrator, which answers <strong>red</strong>.

<p><a href="https://github.com/VoyageWang/SAGE/blob/main/assets/delegation-example.png"><img width="480" alt="The SAGE paper’s boat example, from the original harbor photo to the close-up of the red lettering." src="https://raw.githubusercontent.com/VoyageWang/SAGE/a4a752124080d1a01e4c381fb935da9f0df928f5/assets/delegation-example.png"></a></p>
</details>

## 🛠 On my workbench

**[MiniFrontier](https://github.com/576469377/MiniFrontier)** &nbsp;·&nbsp; [Run the CPU example ↗](https://github.com/576469377/MiniFrontier#快速开始)<br>
Train a tiny vision-language model from scratch with PyTorch, save a checkpoint, and pick up where you left off.

**[Doc RAG Evidence](https://github.com/576469377/doc-rag-evidence)** &nbsp;·&nbsp; [Compare retrievers ↗](https://github.com/576469377/doc-rag-evidence#检索模式对比)<br>
Ask about a chart or table in a PDF and follow the citations back to the document. Four retrievers can search the text or the page images.

<details>
<summary>Tools &amp; repositories</summary>

<code>Python</code> <code>JavaScript</code> <code>Java</code> <code>Git</code>

[Explore my other repositories ↗](https://github.com/576469377?tab=repositories)
</details>
