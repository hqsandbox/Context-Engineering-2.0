# Context Engineering 2.0: *The Context of Context Engineering*

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/status-published-brightgreen" alt="Status: Published"></a>
  <a href="#"><img src="https://img.shields.io/badge/license-CC%20BY--NC--ND%204.0-lightgrey" alt="License"></a>
  <a href="https://arxiv.org/abs/[your_arxiv_id]"><img src="https://img.shields.io/badge/arXiv-[your_arxiv_id]-blue" alt="arXiv"></a>
  <a href="https://doi.org/[your_doi]"><img src="https://img.shields.io/badge/DOI-[your_doi]-green" alt="DOI"></a>
</p>

> Full paper and LaTeX sources are **now public!**
> - **arXiv**: https://arxiv.org/abs/[your_arxiv_id]
> - **Hugging Face Papers**:

This repository contains the complete materials for *“Context Engineering 2.0: The Context of Context Engineering”*, including:
- ✅ Full paper (PDF)
- ✅ LaTeX source code
- ✅ Figures, abstract, and key insights
- ✅ Reference resources and curated paper lists


---

## 🚀 TL;DR

<p align="center">
  <img src="./figure/overview.png" width="80%">
</p>

- We **formalize** “context” and “context engineering,” situating them within a **20+ year history** (from GUI-era context-aware systems to agentic LLM systems).  
- We **frame the evolution across eras**:  
  CE 1.0 *(primitive computing)* → 2.0 *(intelligent agents)* → 3.0 *(human-level)* → 4.0 *(superhuman)*.  
- **Core idea**: context engineering can be seen as a process of **entropy reduction** — transforming **high-entropy human/environmental signals** into **low-entropy machine-interpretable representations**.

<p align="center">
  <img src="./figure/curve.png" width="80%">
</p>

---

## 📑 Abstract (abridged)

Humans are shaped by the **ensemble of their interactions — their contexts**.  
With modern AI, context also includes **human–machine interactions**.  
How can machines better understand **situations and purposes**?  

This work:
- Revisits context engineering as a **long-evolving** discipline spanning over **20 years**, rather than a concept emerging only in the agent era.
- Provides **formal definitions** and a **historical–conceptual landscape**.  
- Examines **key design dimensions**: collection, storage, management, usage.  

---

## ✨ Key Contributions

- **Historical Perspective**: We place context engineering in a broader historical perspective, tracing its origins before modern intelligent agents. 
- **Theoretical Framework**: We present a systematic and broadly defined theoretical framework, including the essence of context engineering from an entropy reduction perspective and a four-stage evolutionary model reflecting its technical progress. 
- **Design Guidelines**: We propose general design considerations by comparing typical practices, providing guidance for future intelligent system development.

---

## 📐 Core Definitions

**Definition 1 (Entity and Characterization)**
Let $\mathcal{E}$ be the space of all entities (users, applications, objects, environments, etc.) and $\mathcal{F}$ be the space of all possible characterization information. Denote by $\mathcal{P}(\mathcal{F})$ the power set of $\mathcal{F}$. For any entity $e \in \mathcal{E}$, define the situational characterization function:

$$
\text{Char}: \mathcal{E} \rightarrow \mathcal{P}(\mathcal{F})
$$

where $\text{Char}(e)$ returns the set of information characterizing entity $e$.

For example, when a user types “Search related documentation for me” in the [Gemini CLI](https://github.com/google-gemini/gemini-cli), the relevant entities $e$ can include the user, the Gemini CLI application, the terminal environment, external tools, memory modules, and backend model services. Here, $\text{Char}(e)$ can describe the user (e.g., the input prompt), the application (e.g., system instructions or configuration), the environment (e.g., current working directory), external tools (e.g., available plugins), short-term or long-term memory modules (e.g., session history or stored knowledge), and the model service (e.g., supported capabilities or response format).

**Definition 2 (Interaction)**
An interaction refers to any observable engagement between a user and an application, encompassing both explicit actions (e.g., clicks, commands) and implicit behaviors (e.g., attention patterns, environmental adjustments) that may influence or be influenced by the computational system.

In the Gemini CLI example, the explicit interaction is the user's command input, while implicit aspects can include terminal state, previously retrieved context, usage of memory modules, or tool invocation status.

**Definition 3 (Context)**
For a given user-application interaction, Context is defined as:

$$
C = \bigcup_{e \in \mathcal{E}_{\text{rel}}} \text{Char}(e)
$$

where $\mathcal{E}_{\text{rel}} \subseteq \mathcal{E}$ is the set of entities considered relevant to the interaction.

This captures context as **“any information that can be used to characterize the situation of entities that are considered relevant to the interaction between a user and an application”**.
In the same example, $\mathcal{E}_{\text{rel}}$ can include the user, the Gemini CLI application, the terminal environment, external tools, memory modules, and backend model services. The general context $C$ is then the aggregation of these characterizations.

**Definition 4 (Context Engineering)**
Context engineering is the systematic process of designing and optimizing context collection, storage, management, and usage to enhance machine understanding and their task performance. Formally, it can be defined as:

$$
\text{CE}: (C, \mathcal{T}) \rightarrow f_{\text{context}}
$$

where $C$ denotes the raw contextual information as defined in Equation (2), $\mathcal{T}$ represents the target task or application domain, and $f_{\text{context}}$ is the resulting context processing function that transforms and optimizes context representations for improved task performance.
$f_{\text{context}}$ encompasses a flexible composition of context processing operations:

$$
f_{\text{context}}(C) = \mathcal{F}(\phi_1, \phi_2, \ldots, \phi_n)(C)
$$

where $\mathcal{F}$ represents a composition function that combines various context engineering operations ${\phi_i}$.

---

## 🌐 Related Blogs

- [Manus | Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)

- [Anthropic | How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)

- [Anthropic | Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

- [Anthropic | Building agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)

- [Anthropic | Writing effective tools for agents — with agents](https://www.anthropic.com/engineering/writing-tools-for-agents)

- [Anthropic | How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)

- [Anthropic | Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

- [Cognition | Don’t Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents)

- [Letta | Anatomy of a Context Window: A Guide to Context Engineering](https://www.letta.com/blog/guide-to-context-engineering)

- [Letta | Agent Memory: How to Build Agents that Learn and Remember](https://www.letta.com/blog/agent-memory)

- [Letta | Memory Blocks: The Key to Agentic Context Management](https://www.letta.com/blog/memory-blocks)

- [Letta | RAG is not Agent Memory](https://www.letta.com/blog/rag-vs-agent-memory)

- [LangChain | The rise of "context engineering"](https://blog.langchain.com/the-rise-of-context-engineering/)

- [LangChain | Context Engineering](https://github.com/langchain-ai/context_engineering)

- [LangChain | Agent Middleware](https://blog.langchain.com/agent-middleware/)

- [LangChain | Context Engineering for Agents](https://blog.langchain.com/context-engineering-for-agents/)

- [Github | Context Engineering Resources](https://github.com/davidkimai/Context-Engineering)

- [Github | 12 Factor Agents: Principles for building reliable LLM applications](https://github.com/humanlayer/12-factor-agents)

- [Context Engineering for Agents](https://rlancemartin.github.io/2025/06/23/context_engineering/)

- [Context Engineering Guide](https://www.promptingguide.ai/guides/context-engineering-guide)

- [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://research.trychroma.com/context-rot)

- [How to Fix Your Context](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html)

- [What is Context Engineering and How It Differs from Prompt Engineering](https://www.iamdave.ai/blog/what-is-context-engineering-and-how-it-differs-from-prompt-engineering)

- [Context Engineering with Agents using LangGraph: A Guide for Modern AI Development](https://medium.com/ai-artistry/context-engineering-with-agents-using-langgraph-a-guide-for-modern-ai-development-7434ffec3aa8)

- [Context Engineering Skills](https://www.decodingai.com/p/context-engineering-2025s-1-skill)

- [Context Engineering - What it is, and techniques to consider](https://www.llamaindex.ai/blog/context-engineering-what-it-is-and-techniques-to-consider?utm_source=socials&utm_medium=li_social#knowledge-base-or-tool-selection)


## 🎤 Talks & Discussions

- [Andrej Karpathy on X: "+1 for "context engineering" over "prompt engineering"](https://x.com/karpathy/status/1937902205765607626?ref=blog.langchain.com)

- [Tobi Lutke tweet](https://x.com/tobi/status/1935533422589399127)

- [Free ~14 minute talk on Context Engineering tips & tricks](https://x.com/addyosmani/status/1966752236249202743)
 
- [Windsurf: Windsurf’s context retrieval](https://x.com/_mohansolo/status/1899630246862966837?ref=blog.langchain.com)

- [CodeRabbit: Context Engineering](https://x.com/ai_for_success/status/1966874686283018565)

- [Context engineering, clearly explained!](https://x.com/akshay_pachaar/status/1970493414795079904)

- [Context Engineering for PMs](https://x.com/PawelHuryn/status/1949925078562721863)

- [How to build a context engineering workflow](https://x.com/_avichawla/status/1966228573414633743)

- [Context Engineering for Agents - Lance Martin, LangChain](https://www.youtube.com/watch?v=_IlTcWciEC4)

- [Context Engineering with DSPy - the fully hands-on Basics to Pro course](https://www.youtube.com/watch?v=5Bym0ffALaU)

## 📚 Papers

### Era 1.0

<ul>
<li>
  <i><b>Towards a Better Understanding of Context and Context-Awareness</b></i>, Dey et al.,
  <a href="https://link.springer.com/chapter/10.1007/3-540-48157-5_29" target="_blank">
    <img src="https://img.shields.io/badge/Springer-2001-yellowgreen" alt="Springer Badge">
  </a>
  <a href="https://www.academia.edu/13330419/A_conceptual_framework_and_a_toolkit_for_supporting_the_rapid_prototyping_of_context_" target="_blank">
    <img src="https://img.shields.io/badge/Academia_PDF-2001-blue" alt="Academia PDF Badge">
  </a>
</li>
<li>
  <i><b>A Conceptual Framework and a Toolkit for Supporting the Rapid Prototyping of Context-Aware Applications</b></i>, Dey et al.,
  <a href="https://doi.org/10.1207/S15327051HCI16234_02" target="_blank">
    <img src="https://img.shields.io/badge/Journal-2001-brightgreen" alt="Journal Badge">
  </a>
</li>
<li>
  <i><b>Context-Aware Computing Applications</b></i>, Schilit et al.,
  <a href="https://ieeexplore.ieee.org/abstract/document/4624429" target="_blank">
    <img src="https://img.shields.io/badge/IEEE-1994-blue" alt="IEEE Badge">
  </a>
</li>
<li>
  <i><b>The Computer for the 21st Century</b></i>, Weiser et al.,
  <a href="https://www.semanticscholar.org/paper/The-computer-for-the-21st-Century-Weiser/4329d5be8e6988e4516c2884ba26498ed1ee6b24" target="_blank">
    <img src="https://img.shields.io/badge/Scholar-1991-lightgrey" alt="Scholar Badge">
  </a>
</li>
<li>
  <i><b>The active badge location system</b></i>, Want et al.,
  <a href="https://dl.acm.org/doi/10.1145/128756.128759" target="_blank">
    <img src="https://img.shields.io/badge/ACM-1992-orange" alt="ACM Badge">
  </a>
</li>
<li>
  <i><b>ContextAdapter: Dynamic cross-system context translation for heterogeneous agents</b></i>, Zhang et al.,
  <a href="https://ieeexplore.ieee.org/document/xxxxxxx" target="_blank">
    <img src="https://img.shields.io/badge/IEEE-2020-blue" alt="IEEE Badge">
  </a>
</li>

<li>
  <i><b>Towards a better understanding of context and context-awareness</b></i>, Abowd et al.,
  <a href="https://link.springer.com/chapter/10.1007/3-540-48157-5_29" target="_blank">
    <img src="https://img.shields.io/badge/Springer-1999-yellowgreen" alt="Springer Badge">
  </a>
</li>

<li>
  <i><b>Pervasive computing: Vision and challenges</b></i>, Satyanarayanan et al.,
  <a href="https://doi.org/10.1109/98.943998" target="_blank">
    <img src="https://img.shields.io/badge/IEEE-2001-blue" alt="IEEE Badge">
  </a>
</li>

<li>
  <i><b>A survey of mobile phone sensing</b></i>, Lane et al.,
  <a href="https://doi.org/10.1109/MCOM.2010.5560598" target="_blank">
    <img src="https://img.shields.io/badge/IEEE-2010-blue" alt="IEEE Badge">
  </a>
</li>

<li>
  <i><b>Sensing meets mobile social networks: The design, implementation and evaluation of the cenceme application</b></i>, Miluzzo et al.,
  <a href="https://dl.acm.org/doi/10.1145/1460412.1460445" target="_blank">
    <img src="https://img.shields.io/badge/ACM-2008-orange" alt="ACM Badge">
  </a>
</li>
</ul>

### Era 2.0

<ul>
<li>
  <i><b>Pre-train, Prompt, and Predict: A Systematic Survey of Prompting Methods in Natural Language Processing</b></i>, Liu et al.,
  <a href="https://dl.acm.org/doi/full/10.1145/3560815" target="_blank">
    <img src="https://img.shields.io/badge/ACM-2023-orange" alt="ACM Badge">
  </a>
</li>
<li><i><b>A Survey of Context Engineering for Large
Language Models</b></i>, Mei et al.,<a href="https://arxiv.org/abs/2507.13334" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.07-red" alt="arXiv Badge"></a>
    <a href="https://github.com/Meirtz/Awesome-Context-Engineering" target="_blank">
  		<img src="https://img.shields.io/github/stars/Meirtz/Awesome-Context-Engineering.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li><i><b>MemGPT: Towards LLMs as Operating Systems</b></i>, Packer et al., <a href="https://arxiv.org/abs/2310.08560" target="_blank"><img src="https://img.shields.io/badge/arXiv-2024.02-red" alt="arXiv Badge"></a>
    <a href="https://research.memgpt.ai" target="_blank">
  		<img src="https://img.shields.io/github/stars/letta-ai/letta.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li><i><b>MEM0: Building Production-Ready AI Agents with Scalable Long-Term Memory</b></i>, Chhikara et al., <a href="https://arxiv.org/abs/2504.19413" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.04-red" alt="arXiv Badge"></a>
    <a href="https://mem0.ai/research" target="_blank">
  		<img src="https://img.shields.io/github/stars/mem0ai/mem0.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li><i><b>MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents</b></i>, Zhou et al., <a href="https://arxiv.org/abs/2506.15841" target="_blank"><img src="https://img.shields.io/badge/arXiv-2025.06-red" alt="arXiv Badge"></a>
    <a href="https://github.com/mannaandpoem/openmanus" target="_blank">
  		<img src="https://img.shields.io/github/stars/mannaandpoem/openmanus.svg?style=social" alt="GitHub stars">
    </a>
</li>
<li>
  <i><b>Memos: A memory os for ai system</b></i>, Li et al.,
  <a href="https://arxiv.org/abs/2507.03724" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Exit: Context-aware extractive compression for enhancing retrieval-augmented generation</b></i>, Hwang et al.,
  <a href="https://arxiv.org/abs/2412.12559" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2024-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Prompt compression with context-aware sentence encoding for fast and improved LLM inference</b></i>, Liskavets et al.,
  <a href="https://arxiv.org/abs/2409.01227" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2024-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>LLM4Tag: Automatic tagging system for information retrieval via large language models</b></i>, Tang et al.,
  <a href="https://arxiv.org/abs/2502.13481" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>LIFT: Improving long context understanding of large language models through long input fine-tuning</b></i>, Mao et al.,
  <a href="https://arxiv.org/html/2502.14644v3" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>GILL: Generative image-to-language and language-to-image pretraining for unified vision-language understanding and generation</b></i>, Shen et al.,
  <a href="https://arxiv.org/abs/2305.18245" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2023-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>PromptCap: Prompt-guided zero-shot image captioning</b></i>, Wang et al.,
  <a href="https://openaccess.thecvf.com/content/CVPR2024/html/Wang_PromptCap_Prompt-guided_Zero-shot_Image_Captioning_CVPR_2024_paper.html" target="_blank">
    <img src="https://img.shields.io/badge/CVPR-2024-purple" alt="CVPR Badge">
  </a>
</li>

<li>
  <i><b>Kosmos-2: Grounded language-image-action models for vision, language, and action</b></i>, Huang et al.,
  <a href="https://arxiv.org/abs/2307.17319" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2023-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Perceiver: General perception with iterative attention</b></i>, Jaegle et al.,
  <a href="https://arxiv.org/abs/2103.03206" target="_blank">
    <img src="https://img.shields.io/badge/ICML-2021-purple" alt="ICML Badge">
  </a>
</li>

<li>
  <i><b>RA-CM3: Retrieval-augmented contextual multimodal models</b></i>, Wang et al.,
  <a href="https://arxiv.org/abs/2305.11379" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2023-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>MemGPT-Vision: Salience-guided memory for multimodal agents</b></i>, Xu et al.,
  <a href="https://arxiv.org/abs/2503.04567" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>UI-TARS: Pioneering automated GUI interaction with native agents</b></i>, Qin et al.,
  <a href="https://arxiv.org/abs/2501.12326" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Learning to synergize memory and reasoning for efficient long-horizon agents</b></i>, Xu et al.,
  <a href="https://arxiv.org/abs/2506.15841" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>AutoGPT++: Enhanced prompt chaining for multi-agent collaboration</b></i>, Wang et al.,
  <a href="https://www.jair.org/index.php/jair/article/view/2025" target="_blank">
    <img src="https://img.shields.io/badge/Journal-2025-green" alt="Journal Badge">
  </a>
</li>

<li>
  <i><b>ChatDev: Collaborative software development with LLM agents</b></i>, Li et al.,
  <a href="https://openreview.net/forum?id=ChatDev2024" target="_blank">
    <img src="https://img.shields.io/badge/NeurIPS-2024-purple" alt="NeurIPS Badge">
  </a>
</li>

<li>
  <i><b>MEMOS: An operating system for memory-augmented generation in large language models</b></i>, Han et al.,
  <a href="https://arxiv.org/abs/2505.22101" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>A-Mem: Agentic memory for LLM agents</b></i>, Chen et al.,
  <a href="https://arxiv.org/abs/2502.12110" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2024-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>ContextAdapter: Dynamic cross-system context translation for heterogeneous agents</b></i>, Zhang et al.,
  <a href="https://ieeexplore.ieee.org/document/xxxxxxx" target="_blank">
    <img src="https://img.shields.io/badge/IEEE-2025-blue" alt="IEEE Badge">
  </a>
</li>

<li>
  <i><b>SharedRep: A standardized context representation for multi-platform AI integration</b></i>, Garcia et al.,
  <a href="https://ijcai.org/proceedings/2024/xxxx" target="_blank">
    <img src="https://img.shields.io/badge/IJCAI-2024-purple" alt="IJCAI Badge">
  </a>
</li>
<li>
  <i><b>CAIM: Development and evaluation of a cognitive AI memory</b></i>, Westhäuser et al.,
  <a href="https://arxiv.org/html/2505.13044v1" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Pretraining context compressor for large language models</b></i>, Dai et al.,
  <a href="https://aclanthology.org/2025.acl-long.1394/" target="_blank">
    <img src="https://img.shields.io/badge/ACL-2025-purple" alt="ACL Badge">
  </a>
</li>

<li>
  <i><b>Prompt compression with context-aware sentence encoding for fast and improved LLM inference</b></i>, Liskavets et al.,
  <a href="https://arxiv.org/abs/2409.01227" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2024-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Kosmos-3: Scaling cross-modal alignment with temporal fusion layers</b></i>, Li et al.,
  <a href="https://arxiv.org/abs/2504.00987" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>BLIP: Bootstrapping language-image pre-training for unified vision-language understanding and generation</b></i>, Li et al.,
  <a href="https://arxiv.org/abs/2201.12086" target="_blank">
    <img src="https://img.shields.io/badge/ICML-2022-purple" alt="ICML Badge">
  </a>
</li>

<li>
  <i><b>Flamingo: A visual language model for few-shot learning</b></i>, Alayrac et al.,
  <a href="https://arxiv.org/abs/2204.14198" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2022-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>High-fidelity memory transformer for long-term context storage</b></i>, Li et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/NeurIPS-2024-purple" alt="NeurIPS Badge">
  </a>
</li>

<li>
  <i><b>Hierarchical memory transformer for context-aware AI</b></i>, Zhao et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/Neural-2025-purple" alt="Neural Badge">
  </a>
</li>

<li>
  <i><b>Multidimensional context summarization in AI assistants</b></i>, Lee et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/ICAI-2025-purple" alt="ICAI Badge">
  </a>
</li>

<li>
  <i><b>Hierarchical context summaries for conversational systems</b></i>, Kumar et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/AAAI-2024-purple" alt="AAAI Badge">
  </a>
</li>

<li>
  <i><b>Effective schema extraction for large-scale context management</b></i>, Wang et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/ACM-2025-orange" alt="ACM Badge">
  </a>
</li>

<li>
  <i><b>Schema-aware context representation for multi-agent systems</b></i>, Nguyen et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/IJCAI-2025-purple" alt="IJCAI Badge">
  </a>
</li>

<li>
  <i><b>Hierarchical memory techniques for large-scale conversational AI</b></i>, Singh et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/ICLR-2025-purple" alt="ICLR Badge">
  </a>
</li>

<li>
  <i><b>Autogpt: Autonomous agents with iterative prompting</b></i>, Torres et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/AI_Systems-2024-green" alt="AI_Systems Badge">
  </a>
</li>

<li>
  <i><b>Chatdev++: Scalable multi-agent software development with prompt context embedding</b></i>, Liu et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/ACM-2025-orange" alt="ACM Badge">
  </a>
</li>

<li>
  <i><b>Blackboard++: Topic-segmented shared memory for scalable multi-agent systems</b></i>, Sun et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/IJCAI-2025-purple" alt="IJCAI Badge">
  </a>
</li>

<li>
  <i><b>Blackboard memory for multi-agent coordination</b></i>, Kim et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/AAAI-2024-purple" alt="AAAI Badge">
  </a>
</li>

<li>
  <i><b>Task memory engine: Spatial memory for robust multi-step LLM agents</b></i>, Ye et al.,
  <a href="https://arxiv.org/abs/2505.19436" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>G-memory: Tracing hierarchical memory for multi-agent systems</b></i>, Zhang et al.,
  <a href="https://arxiv.org/abs/2506.07398" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Databridge: Adapter-based context integration across AI systems</b></i>, Kim et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/AAAI-2024-purple" alt="AAAI Badge">
  </a>
</li>

<li>
  <i><b>Unicontext: Unified context representation for interoperable AI systems</b></i>, Li et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/AI_Journal-2025-green" alt="AI_Journal Badge">
  </a>
</li>

<li>
  <i><b>Json-context: Standardized schema for cross-agent communication</b></i>, Wang et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/Journal-2025-green" alt="Journal Badge">
  </a>
</li>

<li>
  <i><b>ContextAPI: A unified API for cross-system context exchange</b></i>, Patel et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/ACM-2024-orange" alt="ACM Badge">
  </a>
</li>

<li>
  <i><b>Natural language context exchange for human-AI collaboration</b></i>, Chen et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/ACM-2025-orange" alt="ACM Badge">
  </a>
</li>

<li>
  <i><b>Summarizing context for cross-agent communication</b></i>, Smith et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/EMNLP-2024-purple" alt="EMNLP Badge">
  </a>
</li>

<li>
  <i><b>VecContext: Semantic vector representations for context sharing in AI systems</b></i>, Xu et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/Neural-2025-green" alt="Neural Badge">
  </a>
</li>

<li>
  <i><b>Semantic vectors for multi-system context interoperability</b></i>, Huang et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/NeurIPS-2024-purple" alt="NeurIPS Badge">
  </a>
</li>

<li>
  <i><b>Long-term memory: The foundation of AI self-evolution</b></i>, Jin et al.,
  <a href="https://arxiv.org/abs/2410.15665" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2024-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Personalized AI agents through conversational memory</b></i>, Wei et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/Nature_Machine_Intelligence-2025-green" alt="Nature Machine Intelligence Badge">
  </a>
</li>

<li>
  <i><b>Large language models empower personalized valuation in auction</b></i>, Sun et al.,
  <a href="https://arxiv.org/abs/2410.15817" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2024-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Interactive preference elicitation for conversational AI systems</b></i>, Liu et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/CHI-2025-green" alt="CHI Badge">
  </a>
</li>

<li>
  <i><b>Tree of thoughts: Deliberate problem solving with large language models</b></i>, Yao et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/ICLR-2025-purple" alt="ICLR Badge">
  </a>
</li>

<li>
  <i><b>Proactive assistance in code development: Detecting user struggles</b></i>, Kim et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/ICSE-2025-blue" alt="ICSE Badge">
  </a>
</li>

<li>
  <i><b>Flexible brain–computer interfaces</b></i>, Tang et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/Nature_Electronics-2023-green" alt="Nature Electronics Badge">
  </a>
</li>

<li>
  <i><b>A memristor-based adaptive neuromorphic decoder for brain–computer interfaces</b></i>, Liu et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/Nature_Electronics-2025-green" alt="Nature Electronics Badge">
  </a>
</li>

<li>
  <i><b>Non-invasive brain-computer interfaces: state of the art and trends</b></i>, Edelman et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/IEEE-2024-blue" alt="IEEE Badge">
  </a>
</li>

<li>
  <i><b>Affective brain–computer interfaces (abcis): A tutorial</b></i>, Wu et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/IEEE-2023-blue" alt="IEEE Badge">
  </a>
</li>

<li>
  <i><b>Retrieval augmented generation (rag) and beyond: A comprehensive survey on how to make your llms use external data more wisely</b></i>, Zhao et al.,
  <a href="https://arxiv.org/abs/2409.14924" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2024-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Evolution and prospects of foundation models: From large language models to large multimodal models</b></i>, Chen et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/Computers-2024-blue" alt="Computers Badge">
  </a>
</li>

<li>
  <i><b>Survey on explainable AI: From approaches, limitations and applications aspects</b></i>, Yang et al.,
  <a href="#" target="_blank">
    <img src="https://img.shields.io/badge/Human-Centric_Intelligent_Systems-2023-green" alt="HCIS Badge">
  </a>
</li>

<li>
  <i><b>Large language models and knowledge graphs: Opportunities and challenges</b></i>, Pan et al.,
  <a href="https://arxiv.org/abs/2308.06374" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2023-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Mamba: Linear-time sequence modeling with selective state spaces</b></i>, Gu et al.,
  <a href="https://arxiv.org/abs/2312.00752" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2023-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>LongMamba: Enhancing Mamba for long context tasks</b></i>, Ye et al.,
  <a href="https://arxiv.org/abs/2504.16053" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2025-red" alt="arXiv Badge">
  </a>
</li>

<li>
  <i><b>Locost: Long context, sparse transformers</b></i>, Le Bronnec et al.,
  <a href="https://arxiv.org/abs/2405.07950" target="_blank">
    <img src="https://img.shields.io/badge/arXiv-2024-red" alt="arXiv Badge">
  </a>
</li>
</ul>

## 🔒 Public Contents Policy
- **The full LaTeX sources and complete paper are now public.**
- You are welcome to read, share, and cite the work.
- Community feedback, issues, and PRs for corrections or improvements to the source are encouraged.  

---
