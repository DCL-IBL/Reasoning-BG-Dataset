# Reasoning-BG-Dataset

## Objectives of the project IfGPT
The **Reasoning-BG Benchmark** is developed within the project **IfGPT: Infrastructure for Fine-tuning Pre-trained Large Language Models** which aims to establish a freely accessible infrastructure for the selection and pre-processing of large datasets for Bulgarian as well as tailored data for particular industries and fine-tuning suitable freely available large language models for specific purposes.


## Overview
This benchmark is a specialized dataset designed to assess general reading comprehension in Bulgarian.

## Dataset Composition
Texts: 232 high-quality Bulgarian texts covering 9 diverse domains, including Natural Sciences, History, Literary Studies, and Philosophy.
Questions: A total of 2,320 four-option multiple-choice questions.
Task Types: The questions target core cognitive processes such as information retrieval, interpretation and integration of ideas, and evaluation and reflection on content.

## Methodology: Hybrid Human-AI Pipeline
The benchmark was developed using a sophisticated two-stage hybrid approach:
Automated Generation: Initial questions were generated using the Gemma-3-27B-IT model, utilizing specific prompts to create both "simple" (factual) and "complex" (inferential/logical) tasks.
Human Expert Validation: Every text and question underwent a rigorous two-stage review by human experts. This ensured grammatical precision, factual consistency, and pedagogical alignment with the PISA framework.

## Question Taxonomy
Questions are categorized into seven functional groups to facilitate systematic analysis:
Extractive: Factual, Vocabulary and Interpretation.
Abstractive: Causal, Significance, Comparisons and Relations.
Logical: Conditional, Inference.

## Technical Structure
Text Format: Plain text (.txt).
Question Format: Tab-separated values (.tsv), including the question, four options, and the correct answer.
Metadata: Rich metadata in .json format for each text, including title, author, domain, keywords, and complexity metrics (number of paragraphs, sentences, and words).

## Baseline Performance
Pilot experiments involving state-of-the-art LLMs (e.g., Gemma 3, Qwen 2.5, and BgGPT) show that top-performing models achieve between 87% and 93% accuracy.

## Applications

LLM Evaluation: A tool for benchmarking reading comprehension and logical reasoning of Large Language Models in Bulgarian. 


## License

Creative Commons Attribution 4.0 International (CC-BY-4.0)
__________________________________________

This work is part of the project **Infrastructure for Fine-tuning Pre-trained Large Language Models**, Grant Agreement No. ПВУ – 55 from 12.12.2024 /BG-RRP-2.017-0030-C01/.

https://ifgpt.dcl.bas.bg/en/
