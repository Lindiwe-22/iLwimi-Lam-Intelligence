# iLwimi Lam Intelligence

**Exploring how artificial intelligence learns, processes, understands and communicates in IsiXhosa.**

> How well does AI understand IsiXhosa as it is actually spoken, written and used by people?

---

## 1. Project Overview

**iLwimi Lam Intelligence** is an exploratory AI and language technology project investigating how artificial intelligence models process, understand and generate IsiXhosa.

The project focuses on experimenting with existing multilingual and African-language models, evaluating their capabilities, identifying limitations and exploring ways to improve their understanding of IsiXhosa.

Rather than approaching IsiXhosa exclusively as a translation problem, this project investigates the underlying linguistic and contextual capabilities that enable AI systems to understand a language.

Areas of interest include:

- IsiXhosa tokenisation and linguistic representation.
- Morphology and grammatical structures.
- Natural IsiXhosa-English code-switching.
- Contextual and commonsense reasoning.
- Idioms, slang and evolving vocabulary.
- Conversational intent and pragmatic understanding.
- Model adaptation and evaluation.
- Digital accessibility and language technology.

The longer-term ambition is to develop and share reusable language technology that researchers, developers, organisations and innovators can incorporate into their own applications.

Potential applications include conversational assistants, language-learning platforms, audiobooks, digital accessibility tools, educational technology and multilingual communication systems.

## 2. Background and Motivation

### 2.1 The IsiXhosa language

IsiXhosa is one of South Africa's official languages and belongs to the Nguni language group. It uses the Latin writing system and is identified by the ISO 639-3 language code `xho`.

Despite having more than eight million first-language speakers, IsiXhosa is commonly classified as a low-resource language in Natural Language Processing (NLP) and computational linguistics.

In this context, *low-resource* does not refer to the number of speakers, cultural importance or vitality of the language. It describes the relative scarcity of digital text and speech corpora, labelled datasets, linguistic resources and computational tools available for developing and evaluating AI systems.

### 2.2 Linguistic complexity

IsiXhosa has linguistic characteristics that present interesting challenges for computational language processing.

**Agglutinative morphology**

IsiXhosa uses agglutination, meaning that grammatical information can be expressed through combinations of meaningful elements within a word. Prefixes, stems and suffixes contribute to grammatical structure and meaning.

**Noun-class system**

The language has an extensive noun-class system, with more than 15 noun classes commonly described in linguistic accounts. Noun classes influence agreement across different parts of a sentence.

**Verb morphology**

Verbs can contain multiple grammatical elements, including information relating to subjects, objects, tense, aspect, mood and other grammatical functions.

**Speech and phonetic characteristics**

Speech technologies must account for IsiXhosa's distinctive sound system, including consonant contrasts and sounds that may not be represented consistently by models predominantly developed around high-resource languages.

These characteristics raise important questions about how tokenisation, model architecture, training data and language adaptation influence AI performance.

### 2.3 The digital language divide

AI tools are increasingly integrated into education, business, communication and everyday digital services. However, many systems provide their strongest support for English and a relatively small number of widely represented languages.

This creates a digital accessibility challenge for people whose preferred languages are not adequately supported.

The South African AI policy discussion identifies the digital divide and historical socioeconomic inequalities as important considerations in ensuring that AI development and adoption benefit a broader population.

The development of language technology for isiXhosa is therefore not simply a technical exercise. It is also an opportunity to investigate how digital services can become more accessible, inclusive and representative of the people who use them.

## 3. Problem Statement

Despite the widespread use of IsiXhosa in everyday communication, its representation in digital language technology remains comparatively limited.

Existing language models and NLP systems may struggle with:

- Recognising and processing complex IsiXhosa word structures.
- Correctly interpreting grammatical relationships.
- Understanding informal and conversational IsiXhosa.
- Processing sentences that naturally combine IsiXhosa and English.
- Interpreting idiomatic expressions, slang and context-dependent meanings.
- Understanding implied meaning, conversational intent and everyday situations.
- Generating natural IsiXhosa rather than producing literal or awkward translations.

A system may produce a grammatically plausible translation without understanding the speaker's intended meaning.

This project investigates the difference between processing language and genuinely understanding communication in context.

## 4. Project Objectives

The project has the following objectives:

1. **Investigate existing models:** Explore multilingual, African-language and Nguni-language models that support or may be adapted for IsiXhosa.
2. **Understand language representation:** Examine how different models tokenise and represent isiXhosa text.
3. **Evaluate language understanding:** Test how effectively models interpret IsiXhosa grammar, context, meaning and intent.
4. **Investigate code-switching:** Examine how models process naturally mixed IsiXhosa-English communication.
5. **Explore commonsense reasoning:** Evaluate whether models can reason about everyday situations expressed in IsiXhosa.
6. **Experiment with model adaptation:** Investigate whether fine-tuning and other adaptation techniques improve model performance.
7. **Develop evaluation resources:** Build human-reviewed examples, test cases and benchmarks for assessing model capabilities.
8. **Explore reusable language technology:** Investigate ways to make suitable models, datasets, evaluation tools and interfaces available to other developers and organisations.
9. **Demonstrate practical applications:** Build applications that demonstrate the potential of improved IsiXhosa language understanding.

## 5. Research Questions

The project will be guided by the following questions.

### Language representation and tokenisation

- How do different language models tokenise IsiXhosa?
- Do existing tokenisers fragment IsiXhosa words more extensively than English words?
- How does tokenisation affect model performance?
- Can tokenisation approaches adapted to Nguni languages improve language processing?

### Linguistic understanding

- How effectively do existing models process IsiXhosa morphology and grammatical structures?
- Can models correctly interpret noun classes and agreement?
- What kinds of linguistic errors occur most frequently?

### Natural code-switching

- How effectively can models understand sentences containing both IsiXhosa and English?
- Can models identify language boundaries at the word or token level?
- Can they distinguish code-switching from borrowing and established loanwords?
- Does the presence of code-switching affect meaning, sentiment and intent classification?
- Can a model generate natural responses that preserve the speaker's preferred communication style?

### Contextual and commonsense reasoning

- Can models understand everyday situations described in isiXhosa?
- Can they distinguish literal meaning from implied meaning?
- Can they interpret idioms, humour, sarcasm and indirect requests?
- Does providing conversational context improve their understanding?

### Model adaptation

- Do African-language and Nguni-adapted models outperform general multilingual models on selected IsiXhosa tasks?
- Can fine-tuning improve performance on specific language-understanding tasks?
- What are the trade-offs between model size, inference cost and language performance?
- Can adapted models be made available for other developers to use?

## 6. Research Areas and Experiments

The repository will organise experiments into distinct research areas. These areas are intended to evolve as the project develops.

| Research area | Focus |
|---|---|
| Tokenisation Lab | Investigating how models break down and represent IsiXhosa words |
| Morphological Understanding | Examining noun classes, agreement and verb structures |
| Code-Switching Intelligence | Evaluating natural IsiXhosa-English communication |
| Commonsense Reasoning | Testing everyday knowledge and contextual understanding |
| Pragmatic Understanding | Investigating implied meaning, conversational intent and social context |
| Language Evolution | Exploring slang, borrowing and changing vocabulary |
| Model Evaluation | Comparing model capabilities, limitations and errors |
| Model Adaptation | Experimenting with fine-tuning and other adaptation techniques |
| Digital Accessibility | Exploring practical applications of improved language understanding |

### 6.1 Tokenisation and linguistic representation

An initial experiment will investigate how different tokenisers process IsiXhosa compared with English and potentially other Nguni languages.

This may include:

- Comparing subword tokenisation across models.
- Measuring tokens per orthographic word.
- Examining how frequently IsiXhosa words are fragmented.
- Investigating byte-level and subword tokenisation.
- Exploring whether tokenisation differences correlate with downstream performance.

An experimental measure, *IsiXhosa Token Fertility*, may be defined as the average number of tokens per orthographic word. This will be treated as a descriptive metric rather than an independent measure of linguistic quality.

### 6.2 Natural code-switching

Code-switching occurs when speakers move between languages within a conversation, sentence or phrase.

For example:

> "Ndiz'kufika later, I still need to finish my assignment."

This project will investigate how models understand naturally mixed IsiXhosa-English communication.

The experiments may cover:

- Token-level language identification.
- Code-switch boundary detection.
- Borrowing versus code-switching.
- Sentiment and intent classification.
- Meaning preservation.
- Context-aware response generation.

### 6.3 Commonsense and pragmatic reasoning

Commonsense reasoning concerns the ability to use everyday knowledge to interpret situations, causes, consequences and implied information.

Pragmatics concerns how meaning is communicated and interpreted in context, beyond the literal meaning of words.

The project will investigate whether models can interpret everyday scenarios, idiomatic expressions, indirect requests, humour and context-dependent statements in IsiXhosa.

A possible experiment will compare model responses to equivalent scenarios presented in English, IsiXhosa and natural IsiXhosa-English code-switching.

### 6.4 Language evolution

Languages continuously evolve through borrowing, informal communication, new expressions and changing social contexts.

This research area will investigate how IsiXhosa is used in contemporary digital communication, with particular interest in slang, borrowed vocabulary and emerging expressions.

Any corpus developed for this purpose will need appropriate consent, licensing and representation safeguards.

## 7. Existing Research and Language Technology Ecosystem

This project builds on existing research, datasets, language resources and African-language AI initiatives. Understanding this ecosystem is important to avoid duplicating existing work and to identify opportunities for collaboration and further development.

### 7.1 Research and language resources

**NGLUEni — Nguni Language Understanding Evaluation**

NGLUEni is a benchmark initiative covering IsiXhosa, IsiZulu, IsiNdebele and Siswati. Its research includes multiple language-understanding tasks and datasets, as well as Nguni-adapted models such as Nguni-XLMR and Nguni-ByT5.

It provides a particularly relevant starting point for investigating the benefits of adapting multilingual models to Nguni languages.

- [NGLUEni research paper](https://aclanthology.org/2024.lrec-main.1071/)
- [NGLUEni project repository](https://github.com/francois-meyer/nglueni)

**SA-Knowledge**

A dataset containing South African language resources, including IsiXhosa, IsiZulu, Sepedi, Sesotho and English. Its government-domain material and associated language resources may provide useful opportunities for further investigation.

- [SA-Knowledge on Hugging Face](https://huggingface.co/datasets/sello-ralethe/SA-Knowledge)

**Mzansi Text**

A dataset hosted by the University of Cape Town's NLP group.

- [Mzansi Text on Hugging Face](https://huggingface.co/datasets/uctnlp/mzansi-text)

Its language coverage, composition, licence and suitability for the project's experiments will be assessed before use.

**T2X IsiXhosa dataset**

A dataset containing English WebNLG material translated into IsiXhosa. It may be useful for exploring data-to-text generation and structured language generation.

- [T2X on Hugging Face](https://huggingface.co/datasets/uctnlp/t2x)

**AfroCS-xs**

Research introducing a human-validated synthetic code-switched dataset covering Afrikaans, Sesotho, Yoruba, IsiZulu and English.

Although IsiXhosa is not included in the dataset's language coverage, its methodology may inform the development of IsiXhosa code-switching experiments.

- [AfroCS-xs research paper](https://aclanthology.org/2025.acl-long.1601.pdf)

**SAfriSenti**

Research relevant to sentiment analysis in South African languages.

- [SAfriSenti research](https://pmc.ncbi.nlm.nih.gov/articles/PMC12140235/)

**South African code-switching research**

- [South African code-switch detection research](https://2025.sacair.org.za/wp-content/uploads/2025/12/vol_II_main_30.pdf#page=128)

### 7.2 South African language technology infrastructure

**South African Centre for Digital Language Resources (SADiLaR)**

SADiLaR is an important part of South Africa's digital language-resource ecosystem.

Its work includes digitisation and language technology resources. The language technology domain covers areas such as:

- Machine translation.
- Automatic speech recognition.
- Text-to-speech.
- Speech-to-speech translation.
- Interactive communication systems.
- Grammar and spelling checkers.
- Electronic dictionaries.
- Other text-processing applications.

SADiLaR's resources and repository will be investigated as potential sources of datasets, research material and language technology tools.

- [SADiLaR Repository](https://repo.sadilar.org/home)

### 7.3 African-language AI models and initiatives

The following initiatives provide useful points of comparison for understanding the existing African-language AI landscape.

**MzansiLM**

MzansiLM has been described as a small decoder-only baseline intended to provide a foundation for future model development and comparison.

Its capabilities, language coverage, model availability and licence will be investigated.

**Vambo AI and MORENA**

Vambo AI is a South African technology company developing African-language AI solutions. Its MORENA model is presented as a foundation for further model development and fine-tuning.

This makes it a potential candidate for investigating African-language model adaptation and evaluation.

- [Vambo AI](https://vambo.ai/)

**Bolthale AI**

Bolthale AI is a South African startup developing AI-powered natural language processing tools to help organisations communicate with customers in languages they understand.

Its work illustrates the commercial and practical applications of African-language NLP.

- [Bolthale AI](https://botlhale.ai/)

**JuaFlow**

A model platform that can be explored when identifying existing models and potential experimentation opportunities.

- [JuaFlow model catalogue](https://juaflow.com/models)

### 7.4 Practical applications in higher education

The University of Johannesburg's MoUJi virtual assistant provides an example of how language technology and conversational AI can be used in higher education.

Originally introduced as a chatbot, MoUJi has evolved towards an intelligent virtual assistant capable of interpreting intent, using context and responding conversationally to student queries.

Its development illustrates the importance of trusted information, contextual understanding and responsible AI deployment.

It also raises an interesting question for this project:

*How could similar conversational systems become more accessible to students who prefer communicating in IsiXhosa?*

A source link for the MoUJi material should be added to this repository's references.

## 8. South African AI Policy and Industry Context

### 8.1 National AI policy

South Africa's national AI policy development reflects the growing importance of artificial intelligence to the country's economic and social development.

The government's policy material identifies opportunities for AI in areas such as:

- Healthcare.
- Education.
- Agriculture.
- Public safety.
- Economic development.
- Innovation and job creation.

It also recognises the importance of ensuring that AI benefits citizens, particularly underserved communities, young people, women, persons with disabilities, small businesses, researchers and public institutions.

The policy context provides a useful foundation for investigating how local language technology can contribute to more inclusive digital services.

- [South African Government AI policy document](https://www.gov.za/sites/default/files/gcis_document/202604/54477gen3880.pdf)

### 8.2 Digital inclusion and access

The digital divide remains a significant challenge to equitable AI adoption.

Access to technology, connectivity, digital literacy and relevant language resources all influence whether communities can benefit from digital services.

For IsiXhosa language technology, accessibility should be considered beyond translation alone. Systems should also be evaluated for their ability to understand natural communication, provide relevant information and support different forms of interaction.

### 8.3 Local AI development and skills

Developing and maintaining AI systems requires more than access to models. It also requires local technical expertise, operational knowledge, infrastructure and the ability to maintain systems after deployment.

Local AI capacity can reduce dependence on external expertise and help ensure that technology is adapted to local languages, infrastructure conditions and user needs.

- [Vodacom, University of Johannesburg and AWS: Building South African AI operational skills](https://xml.co.za/vodacom-uj-aws-build-sa-ai-operational-skills/)

### 8.4 South African AI ecosystem

The South African startup ecosystem provides additional context for understanding local AI development and commercial opportunities.

StartupBlink's South African AI startup directory identifies organisations working in the local artificial intelligence ecosystem.

- [StartupBlink — South African AI startups](https://www.startupblink.com/top-startups/south-africa/software-data/artificial-intelligence)

## 9. Copyright, Data Governance and Responsible AI

The development and adaptation of language models requires careful consideration of the data used for training, fine-tuning, evaluation and deployment.

This is particularly important for a project that intends to work with locally relevant language data.

### 9.1 Copyright and model training

The *Bartz v. Anthropic* litigation in the United States provides an important comparative reference point for discussions about copyright and generative AI training.

However, US court decisions are not automatically binding in South Africa.

South African copyright law currently operates under the Copyright Act 98 of 1978, which provides specific exceptions, including fair dealing for certain purposes. The treatment of AI training data under South African law requires careful legal consideration.

The potential implications of copyright reform and proposed fair-use provisions are relevant to local AI developers.

Three important considerations emerge:

1. **Lawful data sourcing:** Understanding whether datasets and other training materials can legally be used.
2. **Output risk:** Considering whether generated outputs may reproduce protected material or create other legal risks.
3. **Contracts:** Understanding the licences, permissions and contractual obligations associated with models, datasets and third-party services.

This project will prioritise transparent data sourcing, appropriate licensing, attribution and responsible use of language resources.

- [South Africa AI and data protection discussion](https://www.africadataprotection.org/South-Africa-AI.pdf)
- [AI Factor — Edition 76](https://aifactor.co.za/editions/edition-76)

*This section provides research context, not legal advice. The legal status of relevant legislation, proposed amendments and court decisions should be checked before datasets or models are used commercially.*

### 9.2 Data governance principles

The project intends to follow these principles:

- Use datasets with identifiable sources and licences.
- Record dataset provenance and any preprocessing performed.
- Respect consent and privacy requirements.
- Avoid collecting personal information unnecessarily.
- Document the limitations and potential biases of datasets.
- Distinguish synthetic data from naturally occurring language.
- Maintain traceability for model experiments and dataset versions.
- Evaluate model outputs for inappropriate, misleading or culturally insensitive responses.

## 10. Datasets and Research Resources to Investigate

The following resources are candidates for further inspection. Their inclusion does not imply approval for training or commercial use.

| Resource | Potential relevance | Status |
|---|---|---|
| [NGLUEni](https://github.com/francois-meyer/nglueni) | Nguni language evaluation and adapted models | Research resource |
| [SA-Knowledge](https://huggingface.co/datasets/sello-ralethe/SA-Knowledge) | South African language corpora and knowledge resources | To assess |
| [Mzansi Text](https://huggingface.co/datasets/uctnlp/mzansi-text) | South African language text data | To assess |
| [T2X](https://huggingface.co/datasets/uctnlp/t2x) | IsiXhosa data-to-text generation | To assess |
| [Mendeley dataset](https://data.mendeley.com/datasets/3p5v7g3bgw/1) | Potential supporting research data | To inspect |
| [SADiLaR Repository](https://repo.sadilar.org/home) | Digital language resources and tools | To explore |
| [AfroCS-xs](https://aclanthology.org/2025.acl-long.1601.pdf) | Code-switching methodology and comparative research | Methodological reference |

Before using any resource, the project will examine:

- Language coverage.
- Dataset size and composition.
- Data collection methodology.
- Annotation quality.
- Licence and usage restrictions.
- Whether the data is natural, translated or synthetic.
- Suitability for the intended NLP task.
- Potential privacy and representational concerns.

The Mendeley dataset is included as a possible supporting resource, but its contents and relevance to the project's research questions have not yet been established.

## 11. Proposed Technical Direction

The project will prioritise experimentation with existing models and adaptation techniques rather than attempting to train a large foundation model from scratch.

Potential technologies and approaches include:

| Area | Technologies and approaches |
|---|---|
| Programming | Python |
| Deep learning | PyTorch |
| Model experimentation | Hugging Face Transformers |
| Tokenisation | Hugging Face Tokenizers |
| Language models | XLM-R, Nguni-XLMR, Nguni-ByT5, Qwen and other suitable models |
| Model adaptation | Fine-tuning, transfer learning and LoRA |
| NLP evaluation | Classification metrics, human evaluation and task-specific benchmarks |
| Data analysis | Pandas, NumPy and visualisation libraries |
| Application development | Streamlit, FastAPI and potentially React |
| Experiment tracking | MLflow or equivalent tools |
| Version control | Git and GitHub |

The final technology stack will depend on the experiments, model licences, available hardware and application requirements.

## 12. Potential Project Outputs

The project may produce several types of reusable resources.

**Research and experimentation**

- Documented notebooks.
- Model comparison experiments.
- Tokenisation analyses.
- Code-switching experiments.
- Language-understanding evaluations.
- Model adaptation experiments.

**Datasets and evaluation resources**

- Human-reviewed IsiXhosa test cases.
- Code-switching annotations.
- Evaluation benchmarks.
- Documented dataset preparation workflows.

**Language technology**

- Adapted language models, where appropriate.
- Model inference interfaces.
- Reusable APIs.
- Evaluation tools and utilities.

**Applications**

- Interactive language-understanding demonstrations.
- Digital accessibility tools.
- Conversational interfaces.
- Language-learning and educational applications.

### A reusable language technology approach

An important long-term possibility is to make suitable models and tools available to other organisations and innovators.

The project does not need to own every application built using its technology.

For example, an organisation could use an available model or API to develop:

- IsiXhosa audiobooks.
- Language-learning applications.
- Educational assistants.
- Multilingual customer-support systems.
- Speech and accessibility tools.
- Conversational interfaces.

This creates an opportunity to contribute reusable technology to a broader language ecosystem, rather than limiting the project to a single end-user product.

## 13. Development Roadmap

The following roadmap represents the proposed development sequence. It will be updated as experiments are completed and priorities become clearer.

- [ ] Establish the research and technical foundations.
- [ ] Review existing IsiXhosa and Nguni language models.
- [ ] Inspect available datasets and their licences.
- [ ] Build an initial tokenisation comparison notebook.
- [ ] Investigate morphological representation.
- [ ] Develop an initial code-switching dataset.
- [ ] Establish baseline language-identification experiments.
- [ ] Evaluate existing models on IsiXhosa understanding tasks.
- [ ] Investigate commonsense and pragmatic reasoning.
- [ ] Experiment with adapting suitable pretrained models.
- [ ] Compare baseline and adapted model performance.
- [ ] Develop an interactive evaluation application.
- [ ] Explore reusable model interfaces and APIs.
- [ ] Document findings and publish suitable resources.

## 14. Repository Structure

The repository will contain separate directories for experiments, applications and supporting documentation.

```text
iLwimi-Lam-Intelligence/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── project-overview.md
│   ├── research-background.md
│   └── data-sources.md
│
├── 01-tokenisation-lab/
│   ├── README.md
│   ├── notebooks/
│   └── src/
│
├── 02-code-switching/
│   ├── README.md
│   ├── data/
│   ├── notebooks/
│   └── src/
│
├── 03-model-evaluation/
│   ├── README.md
│   ├── benchmarks/
│   └── src/
│
├── 04-language-evolution/
│   ├── README.md
│   ├── data/
│   └── notebooks/
│
└── 05-application/
    ├── README.md
    ├── frontend/
    └── backend/
```

This is a proposed structure. Directories will be introduced as the corresponding work begins.

## 15. Project Principles

The project will be guided by the following principles:

- **Language-first:** Treat IsiXhosa as a language with its own linguistic structures, not simply as translated English.
- **Experimentation before assumptions:** Establish baselines and evaluate existing models before attempting adaptation.
- **Evidence-based development:** Document experiments, results, limitations and reproducibility.
- **Responsible data use:** Respect licensing, consent, privacy and data provenance.
- **Human-centred evaluation:** Include competent IsiXhosa speakers in evaluating meaning, grammar, context and naturalness.
- **Practical accessibility:** Investigate how language technology can improve access to digital services.
- **Reusable contributions:** Where appropriate, make models, tools and research resources available to others.

## 16. References and Further Reading

### Research papers and academic resources

- [NGLUEni — Nguni Language Understanding Evaluation (2024)](https://aclanthology.org/2024.lrec-main.1071/)
- [AfroCS-xs — Code-Switched Dataset Research (2025)](https://aclanthology.org/2025.acl-long.1601.pdf)
- [SAfriSenti Research](https://pmc.ncbi.nlm.nih.gov/articles/PMC12140235/)
- [Artificial Intelligence in South African Higher Education: Survey Data of Master's Level Students](https://www.sciencedirect.com/science/article/pii/S2352340925005402)
- [South African Code-Switch Detection Research](https://2025.sacair.org.za/wp-content/uploads/2025/12/vol_II_main_30.pdf#page=128)

### Government and policy resources

- [South African Government — National AI Policy Document](https://www.gov.za/sites/default/files/gcis_document/202604/54477gen3880.pdf)
- [South Africa AI and Data Protection](https://www.africadataprotection.org/South-Africa-AI.pdf)
- [SARS — AI and Public Sector Transformation](https://www.sars.gov.za/media-release/sars-supports-president-ramaphosas-call-to-turn-ai-ambition-into-action/)

### Language technology organisations and platforms

- [SADiLaR](https://repo.sadilar.org/home)
- [Masakhane Community](https://github.com/masakhane-io/masakhane-community)
- [NGLUEni GitHub Repository](https://github.com/francois-meyer/nglueni)
- [African LLM Datasets](https://github.com/The-African-Research-Collective/african-llm-datasets)
- [DSFSI Datasets Registry](https://github.com/dsfsi/dsfsi-datasets)

### Industry and ecosystem resources

- [Vambo AI](https://vambo.ai/)
- [Bolthale AI](https://botlhale.ai/)
- [JuaFlow Models](https://juaflow.com/models)
- [StartupBlink — South African AI Startups](https://www.startupblink.com/top-startups/south-africa/software-data/artificial-intelligence)
- [AI Factor — Edition 76](https://aifactor.co.za/editions/edition-76)
- [Vodacom, UJ and AWS — South African AI Operational Skills](https://xml.co.za/vodacom-uj-aws-build-sa-ai-operational-skills/)

---

## Project Status

**Status:** Research and experimentation phase.

This repository is a work in progress. Its experiments, datasets, technical architecture and applications will evolve as the project develops.

The objective is not simply to make AI translate isiXhosa. It is to investigate how AI can better understand, interpret and communicate in a language as it is naturally used by its speakers.
