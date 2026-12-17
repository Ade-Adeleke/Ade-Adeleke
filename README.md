## Hi, I'm Moshood 👋

AI/ML engineer in London. I build LLM applications (retrieval, agents, tool use) and the
evaluation around them, so you can tell whether they actually work.

I started out in computer vision and deep learning, then moved into language models. Lately most
of my time goes to one question: **when an LLM grades another LLM's output, should you believe
the score?**

### What I'm building: judge-checker

[![PyPI](https://img.shields.io/pypi/v/judge-checker)](https://pypi.org/project/judge-checker/)
[![Licence](https://img.shields.io/badge/licence-Apache--2.0-blue)](https://github.com/Ade-Adeleke/judge-checker/blob/main/LICENSE)

> Every eval tool asks an LLM for a score. **[judge-checker](https://github.com/Ade-Adeleke/judge-checker)** tells you whether to believe it.

LLM-as-a-judge is the default way to score LLM apps, but the judges are rarely checked against
people, and a judge's raw pass rate is a biased estimate of real quality. judge-checker is an
open-source Python package that:

- **checks a judge against human labels**: Cohen's and weighted kappa, Krippendorff's alpha,
  confusion matrices, and how well your human annotators agree with each other, all with
  confidence intervals;
- **corrects the pass rate** for the judge's measured mistakes (following Lee et al., 2025),
  and tells you how many more human labels would tighten the estimate;
- **measures consistency**: how often the judge changes its verdict when asked the same thing
  again;
- **runs your judge for you**: describe it in a YAML file (any model through LiteLLM) and get a
  shareable "judge card" from one command, with a call budget and a cache so you never pay for
  the same call twice.

```bash
pip install judge-checker
judge-checker example
judge-checker validate --labels labels.jsonl --verdicts verdicts.jsonl
```

Every number comes with its uncertainty, every method cites its paper, and the statistics are
tested against reference implementations. v0.1 is on PyPI; correction, consistency and the
`estimate` command are on `main` and coming in v0.2. Next up: bias probes (position, length,
self-preference) and adapters for Inspect, DeepEval, Promptfoo and MLflow.

### Other things I've built

**LLM applications**
- [MultiAgent](https://github.com/Ade-Adeleke/MultiAgent): routes support questions to specialised
  RAG agents (LangChain), with Langfuse tracing and automated quality scoring.
- [SmartShopperAI](https://github.com/Ade-Adeleke/SmartShopperAI): a two-agent shopping assistant
  that combines product retrieval with order handling through function calling.
- [FAQBot](https://github.com/Ade-Adeleke/FAQBot): a retrieval-augmented FAQ assistant
  (OpenAI embeddings, FAISS) with automated quality checks.
- [RaydaHelpdesk](https://github.com/Ade-Adeleke/RaydaHelpdesk): a help desk that classifies
  requests, retrieves knowledge and drafts replies, served as an API in Docker.
- [CustomerOrderBot](https://github.com/Ade-Adeleke/CustomerOrderBot) and
  [mcp-ecommerce-server-poc](https://github.com/Ade-Adeleke/mcp-ecommerce-server-poc): chatbots
  that read live product and order data through Model Context Protocol (MCP) servers.
- [customer-support-helper](https://github.com/Ade-Adeleke/customer-support-helper): structured
  JSON answers with prompt engineering, safety moderation, and cost and latency tracking.

**Computer vision and deep learning**
- [Image-Captioning](https://github.com/Ade-Adeleke/Image-Captioning): a neural network that writes
  captions for images.
- [Facial-Keypoint-Detection](https://github.com/Ade-Adeleke/Facial-Keypoint-Detection) and
  [Liveliness-Detection-Model](https://github.com/Ade-Adeleke/Liveliness-Detection-Model):
  facial keypoints, and telling real images from spoofs.
- [Landmark-Detection-Robot-Tracking](https://github.com/Ade-Adeleke/Landmark-Detection-Robot-Tracking):
  SLAM (simultaneous localisation and mapping) for a robot in a 2D world.

### Tools I use

**Languages and ML**<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)

**LLM apps**<br>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white) ![LiteLLM](https://img.shields.io/badge/LiteLLM-4B5563) ![OpenAI](https://img.shields.io/badge/OpenAI-412991) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?logo=meta&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?logo=modelcontextprotocol&logoColor=white)

**Evaluation and observability**<br>
![judge-checker](https://img.shields.io/badge/judge--checker-2E7D32) ![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A)

**Serving and data**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white) ![pydantic](https://img.shields.io/badge/pydantic-E92063?logo=pydantic&logoColor=white)

### Get in touch

Open an issue or a discussion on [judge-checker](https://github.com/Ade-Adeleke/judge-checker),
especially if you run LLM judges and want to know whether they can be trusted.
