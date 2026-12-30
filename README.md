[![Discord](https://img.shields.io/badge/Discord-7289DA?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/mw7xjJ7b7s)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/data-centric-ai-community)
[![Youtube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@datacentricai)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-YES-green.svg)](https://github.com/EthicalML/awesome-production-machine-learning/graphs/commit-activity)
![GitHub](https://img.shields.io/badge/Languages-MULTI-blue.svg)
![GitHub](https://img.shields.io/badge/License-MIT-lightgrey.svg)
[![GitHub](https://img.shields.io/twitter/follow/ydata_ai.svg?label=Follow)](https://twitter.com/YData_ai/)

# *Awesome* Data-Centric AI

**Data-Centric AI is the approach to AI development that considers the training dataset as the centerpiece of the solution instead of the model.**

This repository contains a curated list of awesome resources such as open-source libraries, tutorials, and articles that will help you understand the concepts, and start your journey on Data-Centric AI development.

We do value open collaboration and knowledge sharing, so we recommend not to limit yourself to this repository alone and check other amazing projects such as [Andrew Ng's Resources Hub](https://datacentricai.org/).


## 📊 Data Profiling

- [YData Profiling](https://github.com/ydataai/ydata-profiling) - YData Profiling supports both Pandas and Spark DataFrames, providing a fast and straightforward visual  data understanding.
- [SweetViz](https://github.com/fbdesignpro/sweetviz) - SweetViz is an open-source Python library that generates beautiful, high-density visualizations to kickstart EDA (Exploratory Data Analysis) with just two lines of code.
- [DataPrep.EDA](https://github.com/sfu-db/dataprep) - DataPrep.EDA  is an EDA (Exploratory Data Analysis) tool in Python that allows you to understand a Pandas/Dask DataFrame with a few lines of code in seconds.
- [AutoViz](https://github.com/AutoViML/AutoViz) - Automatically Visualize any dataset, any size with a single line of code.
- [Lux](https://github.com/lux-org/lux) - Lux is a Python library that facilitates fast and easy data exploration by automating the visualization and data analysis process.
- [Great Expectations](https://github.com/great-expectations/great_expectations) - Great Expectations helps data teams eliminate pipeline debt, through data testing, documentation, and profiling.
- [D-Tale](https://github.com/man-group/dtale) - Is an open-source python auto-visualization library that brings you an easy way to view & analyze Pandas data structures. It integrates seamlessly with ipython notebooks & python/ipython terminals.
- [Data Profiler](https://github.com/capitalone/DataProfiler) - The DataProfiler is a Python library designed to make data analysis, monitoring, and sensitive data detection easy.
- [whylogs](https://github.com/whylabs/whylogs) - whylogs is the open source standard for data logging. It uses data profiling techniques to create *whylogs profiles*, which can be used as logs to enable monitoring and observability for data pipelines and ML models

## 🔐 Synthetic Data

- [YData Synthetic](https://github.com/ydataai/ydata-synthetic) - Structured Synthetic Data Generators using Generative Adversarial Networks specifically for tabular and time-series data.
- [Synthpop](https://cran.r-project.org/web/packages/synthpop/index.html)  - A tool for producing synthetic versions of microdata containing confidential information so that they are safe to be released to users for exploratory analysis.
- [DataSynthesizer](https://github.com/DataResponsibly/DataSynthesizer) - DataSynthesizer generates synthetic data that simulates a given dataset. It applies Differential Privacy techniques to achieve a strong privacy guarantee.
- [SDV](https://github.com/sdv-dev/SDV) - The Synthetic Data Vault (SDV) is a Synthetic Data Generation ecosystem of libraries that allows users to easily learn single-table, multi-table, and time-series datasets to, later on, generate new Synthetic Data that has the same format and statistical properties as the original dataset.
- [Pomegranate](https://github.com/jmschrei/pomegranate) - Pomegranate is a package for building probabilistic models in Python that is implemented in Cython for speed. Most of these models can sample data. 
- [Gretel Synthetics](https://github.com/gretelai/gretel-synthetics) - Gretel Synthetics package allows developers to quickly get immersed with synthetic data generation through the use of neural networks.
- [Time-Series-Generator](https://github.com/Nike-Inc/timeseries-generator) - Time-Series-Generator allows developers to create synthetic timeseries datasets in a generic way that follows different trends.The goal here is to have non-sensitive data available to demo solutions and test the effectiveness of those solutions and/or algorithms.
- [Zpy](https://github.com/ZumoLabs/zpy/) -  Zpy solves the problem of lack of business specific datasets for computer vision based applications. Zpy uses Python and Blender (an open source 3D graphics toolset) to create synthetic datasets suitable for unique business cases.

## 🏷 Data Labelling

- [LabelImg](https://github.com/tzutalin/labelImg) - LabelImg is a graphical image annotation tool. It is written in Python and uses Qt for its graphical interface.
- [LabelMe](https://github.com/wkentaro/labelme) - LabelMe is an image polygonal annotation tool that uses Python and Qt.
- [TagAnamoly](https://github.com/Microsoft/TagAnomaly) - Anomaly detection labeling tool, specifically for multiple time series (one time series per category).
- [EchoML](https://github.com/ritazh/EchoML) - Play, visualize and annotate your audio files
- [LabelStudio](https://github.com/heartexlabs/label-studio) - Label Studio is an open-source data labeling tool. It lets you label data types like audio, text, images, videos, and time series with a simple and straightforward UI and export to various model formats.
- [LightlyStudio](https://github.com/lightly-ai/lightly-studio) - LightlyStudio is an open source tool for curating, annotating, and managing vision datasets (images and videos). It supports embedding-based auto-selection, annotation, and auto-labeling for bounding boxes, segmentation, and captions.
- [Awesome Open Source Data Annotation & Labeling Tools](https://github.com/zenml-io/awesome-open-data-annotation) - A list of the open-source tools available (sorted by task type) for anyone who wants to label data. Only actively maintained tools are listed.

## 🛠️ Data Preparation
- [DataFix](https://github.com/AI-sandbox/DataFix) - DataFix is a Python tool for detecting and correcting distribution shifts between a reference and a query dataset. It detects shifts, localizes the specific features responsible for the shift, and corrects them efficiently.
- [DataFlow](https://github.com/OpenDCAI/DataFlow) - LLM-ready data preparation system for turning raw PDFs, conversations, code, and databases into SFT, QA, and RAG-ready datasets.
- [dtflow](https://github.com/KenyonY/dtflow) - Terminal browser and CLI toolbox for LLM training data: inspect SFT/DPO/agent JSONL as conversations, filter with Python expressions, dedupe, convert between formats and export to training frameworks.

## 📚 Tutorials and Resources
Here you may find a list of hands-on tutorials and other materials we use on our [Medium](https://medium.com/data-centric-ai-community) blogs here: [Tutorials and Resources](https://github.com/Data-Centric-AI-Community/awesome-data-centric-ai/tree/master/medium).

- [Data-centric Artificial Intelligence: A Survey](https://arxiv.org/abs/2303.10158) - This survey is to help readers efficiently grasp a broad
picture of data-centric AI. It covers various aspects such as the needs, definitions, and challenges of data-centric AI, as well as techniques for training data development, inference data development, and data maintenance. Additionally, the survey organizes existing literature from the perspectives of automation and collaboration, tabulating and analyzing benchmarks for achieving data excellence. There is also a [short version](https://arxiv.org/abs/2301.04819).
- [WFGY 16 Problem Map](https://github.com/onestardao/WFGY/blob/main/ProblemMap/README.md) - Data and pipeline centric failure map for LLM and production RAG systems, providing a compact vocabulary and practical repair steps for sixteen common issues in retrieval, chunking, embeddings, vector stores, evaluation, and infra.
- [Groundset Data Inter-Annotator Agreement Calculator](https://groundsetdata.com/tools/inter-annotator-agreement-calculator) - Browser calculator for percent agreement and Cohen's kappa (two raters), Fleiss' kappa (three or more raters), and Krippendorff's alpha (nominal, ordinal and interval data, including missing ratings), with CSV/TSV loading, result download and share links; runs in the browser and sends or stores nothing.

## 🎓 Courses

- [MIT Introduction to Data-Centric AI](https://dcai.csail.mit.edu/) - This class covers algorithms to find and fix common issues in ML data and to construct better datasets, concentrating on data used in supervised learning tasks like classification. All material taught in this course is highly practical, focused on impactful aspects of real-world ML applications, rather than mathematical details of how particular models work. You can take this course to learn practical techniques not covered in most ML classes, which will help mitigate the “garbage in, garbage out” problem that plagues many real-world ML applications. [Website](https://dcai.csail.mit.edu/) | [Lecture Videos](https://www.youtube.com/watch?v=ayzOzZGHZy4&list=PLnSYPjg2dHQKdig0vVbN-ZnEU0yNJ1mo5) | [Lab Assignments](https://github.com/dcai-course/dcai-lab)

## 👾 An Open Invitation
We are open to collaboration! If you want to start contributing you only need to create a pull request with relevant resources. We would review each and every pull request.

If you found these resources useful, please feel free to check out our [Discord server.](https://discord.gg/mw7xjJ7b7s) We hope to say hi on the other side! 


## Benchmarks

- [REFUTE](https://huggingface.co/datasets/BGPT-OFFICIAL/refute) — Apache-2.0 benchmark for scientific critique & epistemic calibration on recent (2025–2026) science summaries; separates critique skill from calibrated truthfulness (falsification, limitations, overclaims, missing-evidence refusal, calibration, planted-flaw detection). [Leaderboard](https://huggingface.co/spaces/BGPT-OFFICIAL/refute-leaderboard) · [Report](https://huggingface.co/datasets/BGPT-OFFICIAL/refute/blob/main/TECHNICAL_REPORT.md) · [Integrators](https://huggingface.co/datasets/BGPT-OFFICIAL/refute/blob/main/INTEGRATORS.md)
