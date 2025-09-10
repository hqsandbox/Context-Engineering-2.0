# Context Engineering 2.0: *The Context of Context Engineering*

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/status-preprint-orange" alt="Status: Preprint"></a>
  <a href="#"><img src="https://img.shields.io/badge/license-CC%20BY--NC--ND%204.0-lightgrey" alt="License"></a>
  <a href="#"><img src="https://img.shields.io/badge/arXiv-pending-blue" alt="arXiv Pending"></a>
  <a href="#"><img src="https://img.shields.io/badge/DOI-coming_soon-green" alt="DOI Coming Soon"></a>
</p>

> Full paper and LaTeX sources are **not public** before formal release.

This repository provides a **public-facing overview** of the work *“Context Engineering 2.0: The Context of Context Engineering.”*  

- ✅ Selected figures  
- ✅ Concise summary  
- ❌ No implementation details, proofs, or full methodology  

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

**Theoretical Contributions**

* **Evolutionary Framework**: A four-stage model of context engineering grounded in levels of machine intelligence.
* **Entropy-Reduction Perspective**: A formalization of context engineering as a process of reducing informational entropy.
* **Broader Definition**: A comprehensive reconceptualization of context engineering as a paradigm that unifies historical practices, formal models, and future-oriented design.

**Methodological Contributions**

* **Systematic Problem Identification**: Systematic categorization of the core problem domains in context engineering.
* **Evolutionary Analysis Method**: A historical comparative approach that reveals the underlying logic and drivers of technological evolution.

**Practical Contributions**

* **Cross-Era Design Insights**: Principles distilled from comparing solutions across computing eras, highlighting design patterns that transcend time.
* **Future-Oriented Guidance**: Directions for the next stage of development, informed by evolutionary regularities and trajectories.

---

## 📐 Core Definitions

### Foundational
**Entity and Characterization**  
\[
\text{Char}: \mathcal{E} \rightarrow \mathcal{P}(\mathcal{F})
\]  

**Interaction**  
Observable engagement between user and application (explicit or implicit).  

---

### Context
\[
C = \bigcup_{e \in \mathcal{E}_{\text{rel}}} \text{Char}(e)
\]  
→ *“Any information that characterizes entities relevant to the interaction.”*  

---

### Context Engineering
\[
\text{CE}: (C, \mathcal{T}) \rightarrow f_{context}
\]  

Flexible composition of context operations:  
\[
f_{context}(C) = \mathcal{F}(\phi_1, \phi_2, \ldots, \phi_n)(C)
\]  

---

## 🔒 Public Contents Policy
- Full LaTeX sources & complete paper: **not public yet**.  
- This README intentionally includes only **summaries & figures** to preserve novelty.  

---
