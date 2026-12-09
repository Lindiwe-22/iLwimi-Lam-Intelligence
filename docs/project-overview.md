# Project Overview

## iLwimi Lam Intelligence

**Investigating, evaluating and improving how AI understands and works with IsiXhosa.**

## 1. Introduction

iLwimi Lam Intelligence is an applied research and engineering project exploring how artificial intelligence models process, interpret and generate IsiXhosa.

The project investigates the challenges that arise when existing language models encounter a language with rich morphology, complex grammatical structures, code-switching, context-dependent meaning and comparatively limited digital language resources.

Rather than attempting to train a large language model from scratch, the project will experiment with existing models, datasets and language technologies. It will evaluate their capabilities, identify weaknesses and investigate whether targeted adaptation can improve their performance.

The research will inform the development of practical language technology that can eventually be reused by developers, organisations and other applications.

## 2. Vision

To contribute to an ecosystem in which IsiXhosa is not merely translated by artificial intelligence, but meaningfully understood, represented and supported by it.

The longer-term vision is to develop reusable language resources, evaluation methods, adapted models and applications that make IsiXhosa technology more accessible.

## 3. The problem

Many widely used language models are developed and evaluated primarily using languages with substantial digital representation, particularly English.

This creates several challenges for languages such as IsiXhosa:

- **Limited representation:** There is comparatively less digitised, labelled and openly available IsiXhosa language data for training and evaluation.
- **Morphological complexity:** A single IsiXhosa word can encode information that would require several words in English.
- **Tokenisation inefficiency:** Subword tokenisers developed around other languages may fragment IsiXhosa words into many smaller units.
- **Code-switching:** Everyday communication frequently combines IsiXhosa and English, creating challenges for language identification and contextual interpretation.
- **Context and pragmatics:** Literal translation does not necessarily preserve implied meaning, humour, indirect requests or conversational intent.
- **Evaluation limitations:** A model producing fluent-looking IsiXhosa does not necessarily understand the meaning of what it generates.

These challenges motivate a closer investigation of how existing models handle IsiXhosa and what can be done to improve their capabilities.

## 4. Project objectives

The project has six primary objectives:

1. Investigate how different language models tokenise and represent IsiXhosa.
2. Evaluate how well existing models understand IsiXhosa across different linguistic and conversational tasks.
3. Investigate model performance on natural IsiXhosa-English code-switching.
4. Explore context-dependent meaning, pragmatics, slang and language variation.
5. Experiment with adapting existing models using suitable datasets and training techniques.
6. Develop an interactive application that demonstrates model behaviour, comparisons and improvements.

## 5. Research questions

The project will investigate the following questions:

- How do different language models tokenise IsiXhosa?
- Does tokenisation efficiency affect a model's ability to understand and generate IsiXhosa?
- How accurately can models identify and interpret IsiXhosa-English code-switching?
- Can models distinguish between literal meaning and intended conversational meaning?
- How well do models handle morphology, slang, idioms and context-dependent expressions?
- Can targeted fine-tuning or other adaptation techniques improve performance?
- How should IsiXhosa language models be evaluated beyond basic translation quality?

These questions may evolve as experiments reveal additional research opportunities.

## 6. Project components

The project is organised into interconnected research and engineering components.

### 6.1 Tokenisation Lab

Investigates how different models break IsiXhosa text into tokens.

Areas of investigation:
- Subword tokenisation.
- Word fragmentation.
- Token fertility.
- Differences between IsiXhosa and English tokenisation.
- Effects of tokenisation on model efficiency and downstream tasks.

### 6.2 Code-Switching Intelligence

Investigates how models process sentences that naturally combine IsiXhosa and English.

Areas of investigation:
- Token-level language identification.
- Code-switch boundary detection.
- Borrowing versus code-switching.
- Meaning preservation.
- Contextual interpretation.
- Natural mixed-language generation.

### 6.3 Model Evaluation and Adaptation

Establishes a structured way to compare existing models and investigate improvements.

Areas of investigation:
- Baseline model evaluation.
- Cross-lingual classification.
- Sentiment and intent classification.
- Question answering.
- Contextual understanding.
- Fine-tuning and parameter-efficient adaptation.
- Error analysis and benchmark development.

### 6.4 Language Evolution Observatory

Explores how contemporary IsiXhosa is used in digital communication.

Potential areas:
- Slang and emerging expressions.
- Borrowed words.
- Changing meanings.
- Generational and contextual language variation.
- Language mixing.

This component will require careful attention to consent, privacy and responsible collection of language data.

### 6.5 Applied Language Technology

Translates research findings into an interactive demonstration and, eventually, reusable language technology.

Potential capabilities:
- Enter an IsiXhosa or mixed-language sentence.
- Inspect how different models interpret it.
- Compare model-generated explanations.
- Examine tokenisation.
- Identify possible language-switch boundaries.
- Evaluate alternative phrasings.
- Demonstrate improvements from adapted models.

The initial application is an experimental platform, not a claim that the project already has a production-ready IsiXhosa assistant.

## 7. Technical approach

The project will follow an iterative experimental approach:

1. **Research:** Review existing language models, datasets, research papers and language technologies.
2. **Data assessment:** Inspect available datasets for language coverage, quality, licensing and suitability.
3. **Baseline experiments:** Evaluate existing models before adaptation.
4. **Error analysis:** Identify recurring weaknesses and failure patterns.
5. **Adaptation:** Experiment with appropriate techniques such as fine-tuning and parameter-efficient fine-tuning.
6. **Evaluation:** Compare adapted models against their original baselines.
7. **Application:** Integrate selected experiments into an interactive demonstration.
8. **Documentation:** Record methods, results, limitations and reproducible experiments.

## 8. Expected outputs

Potential project outputs include:

- A documented collection of IsiXhosa NLP experiments.
- Tokenisation comparisons across language models.
- An IsiXhosa and code-switching evaluation benchmark.
- Curated experimental datasets, where licensing and consent permit.
- Baseline and adapted model comparisons.
- Reproducible training and evaluation pipelines.
- An interactive model evaluation application.
- Technical documentation and research findings.
- Reusable resources that other developers can build upon.

## 9. Project principles

The project will follow these principles:

- **Language respect:** Prioritise natural, meaningful IsiXhosa rather than treating direct English translation as the only measure of quality.
- **Evidence-based development:** Evaluate models systematically instead of relying on isolated demonstrations.
- **Reproducibility:** Document datasets, model versions, configurations and experimental results.
- **Responsible data use:** Respect dataset licences, consent, privacy and data provenance.
- **Transparency:** Distinguish measured results from assumptions and future intentions.
- **Practical application:** Connect research findings to useful language technology.

## 10. Scope and limitations

The initial project focuses on IsiXhosa, with English included where necessary for comparison and code-switching experiments.

The project does not initially aim to:
- Train a foundation model from scratch.
- Solve every IsiXhosa NLP task.
- Represent every dialect, regional variety or social language variation.
- Claim human-level understanding.
- Deploy an unrestricted system that automatically translates or modifies other applications.

These may be considered in later phases if the research and available resources support them.

## 11. Development status

This repository is an evolving research and engineering project.

The research foundation and initial resource register are being documented. Implementation will proceed through small, reproducible experiments, beginning with dataset inspection and baseline model evaluation.

See:
- [Research Background](research-background.md)
- [Data Sources](data-sources.md)