# Research Background

## 1. Introduction

Natural language processing (NLP) enables computers to process, analyse and generate human language. Recent advances in deep learning and large language models have significantly improved NLP capabilities, particularly for languages with substantial digital representation.

However, these advances have not benefited all languages equally.

iLwimi Lam Intelligence investigates this imbalance through the lens of IsiXhosa. It explores the linguistic characteristics of the language, the challenges of representing it computationally, existing research and the opportunities for improving language model performance.

## 2. IsiXhosa as a computational language

IsiXhosa is a Southern Bantu language belonging to the Nguni language group. It is spoken primarily in South Africa and uses the Latin writing system.

Its ISO 639-3 language code is `xho`.

Several linguistic characteristics are particularly relevant to computational language processing.

### 2.1 Agglutinative morphology

IsiXhosa is an agglutinative language. This means that grammatical information is frequently expressed through prefixes, suffixes and other elements attached to a word stem.

A single written word may encode information about:
- The subject.
- The tense or aspect.
- The object.
- Negation.
- The verb stem.
- Other grammatical relationships.

This creates challenges for NLP systems that are primarily developed around languages with different morphological structures.

### 2.2 Noun classes

IsiXhosa has an extensive noun-class system. Noun classes influence agreement across different parts of a sentence, including adjectives, verbs and pronouns.

A language model must learn these relationships to generate grammatically coherent sentences and correctly interpret references.

### 2.3 Orthography and pronunciation

IsiXhosa uses a standardised Latin-based orthography and includes click consonants represented by letters such as `c`, `q` and `x`.

These characteristics are relevant to text processing, pronunciation modelling, automatic speech recognition (ASR) and text-to-speech (TTS).

### 2.4 Language variation

Everyday language use includes regional variation, informal expressions, slang, borrowing and code-switching.

A model trained primarily on formal written text may struggle to interpret how speakers communicate in everyday settings.

## 3. The low-resource NLP challenge

A language is often described as low-resource in NLP when there is insufficient digital data, labelled training material, evaluation benchmarks or language-specific computational tooling.

This description refers to the availability of resources for computational research. It does not imply that a language has few speakers, limited cultural value or limited expressive capacity.

For IsiXhosa, the challenge includes:

- Limited availability of large, high-quality digital text corpora.
- Limited labelled datasets for specialised NLP tasks.
- Uneven representation across domains and registers.
- Limited evaluation resources for complex linguistic phenomena.
- Challenges in adapting models whose original training data is dominated by other languages.

The project will investigate how these limitations affect model performance and whether existing resources can be combined or adapted to address particular gaps.

## 4. Relevant NLP concepts

### 4.1 Tokenisation

Tokenisation is the process of dividing text into smaller units that a model can process.

Depending on the model, these units may be words, subwords, characters or other token representations.

Many modern language models use subword tokenisation. This allows models to process unfamiliar words by splitting them into smaller known units.

For IsiXhosa, this raises an important question: how efficiently do models represent morphologically complex words?

A useful measurement is **token fertility**: the average number of tokens used to represent a word.

The project will compare tokenisation behaviour across models and investigate whether excessive fragmentation is associated with poorer performance.

### 4.2 Cross-lingual learning

Cross-lingual learning investigates whether knowledge acquired from one language can support processing in another.

For example, a multilingual model may learn linguistic patterns from English and use some of that knowledge when processing IsiXhosa.

This can make pretrained multilingual models useful starting points. However, shared representations do not guarantee equal performance across languages.

### 4.3 Cross-lingual classification

Cross-lingual classification involves training or evaluating a model across different languages.

Possible applications include:
- Sentiment classification.
- Topic classification.
- Intent detection.
- Language identification.

An experiment could compare a model's ability to classify equivalent English and IsiXhosa examples.

### 4.4 Code-switching

Code-switching occurs when speakers alternate between languages within a conversation, sentence or phrase.

For example:

> Ndizakufika later, I still need to finish my assignment.

A model may need to identify the languages used, recognise switching boundaries and interpret the sentence as one coherent expression.

The distinction between borrowing and code-switching is also important. A borrowed word may have become integrated into everyday language rather than functioning as a temporary switch into another language.

### 4.5 Pragmatics

Pragmatics concerns how meaning is communicated and interpreted in context.

The literal meaning of a sentence does not always communicate the speaker's full intention.

Consider an indirect request:

> It's cold in here.

Depending on the situation, the speaker may simply be describing the temperature or indirectly asking someone to close a window.

A language model that only processes literal wording may miss the intended meaning.

For IsiXhosa, this creates opportunities to investigate:
- Indirect requests.
- Implied meaning.
- Humour and sarcasm.
- Idioms and figurative expressions.
- Social and conversational context.

### 4.6 Commonsense reasoning

Commonsense reasoning refers to the ability to use everyday knowledge to interpret situations, causes, consequences and unstated information.

A model may correctly translate individual words but still fail to understand what is happening in a scenario.

The project can test whether models understand everyday situations expressed in IsiXhosa, English and naturally mixed language.

### 4.7 Model adaptation

Model adaptation involves modifying an existing pretrained model to improve its performance on a particular language, domain or task.

Potential techniques include:

- Continued pretraining on relevant language data.
- Supervised fine-tuning.
- Parameter-efficient fine-tuning, such as LoRA.
- Task-specific classification heads.
- Carefully designed prompt-based evaluation.

The appropriate method will depend on the model architecture, dataset size, licensing conditions and computational resources.

## 5. Existing research and language technology

The project builds on existing African language NLP research rather than treating IsiXhosa language technology as an unexplored field.

### 5.1 SADiLaR

The South African Centre for Digital Language Resources (SADiLaR) supports the development and use of digital language resources in South Africa.

Its language technology work covers areas such as:
- Machine translation.
- Automatic speech recognition.
- Text-to-speech.
- Speech-to-speech translation.
- Interactive communication systems.
- Grammar and spelling checkers.
- Electronic dictionaries.
- Text-based applications.

SADiLaR is an important resource and research ecosystem for this project.

Resource repository: https://repo.sadilar.org/home

### 5.2 Masakhane

Masakhane is a community-driven initiative focused on NLP research for African languages.

Its work and community resources provide useful context for building language technology through collaborative research and open development.

Repository: https://github.com/masakhane-io/masakhane-community

### 5.3 NGLUEni

NGLUEni is particularly relevant because it investigates language understanding across the Nguni language family.

The work covers IsiXhosa, isiZulu, isiNdebele and Siswati, with multiple tasks and datasets. It also introduces adapted model resources, including Nguni-XLMR and Nguni-ByT5.

It provides a useful foundation for studying multilingual and cross-lingual approaches to Nguni language processing.

- Paper: https://aclanthology.org/2024.lrec-main.1071/
- Research record: https://pubs.cs.uct.ac.za/id/eprint/1669/
- Code: https://github.com/francois-meyer/nglueni

### 5.4 AfroCS-xs

AfroCS-xs investigates synthetic code-switching data for African languages.

Its dataset covers Afrikaans, Sesotho, Yoruba, isiZulu and English. It does not include IsiXhosa.

Nevertheless, its methodology may offer useful ideas for constructing and evaluating code-switching data for IsiXhosa.

Paper: https://aclanthology.org/2025.acl-long.1601.pdf

### 5.5 South African sentiment and code-switching research

Existing work on South African sentiment analysis and code-switching provides additional context for developing evaluation tasks.

Relevant resources include:

- SAfriSenti: https://pmc.ncbi.nlm.nih.gov/articles/PMC12140235/
- South African code-switch detection research: https://2025.sacair.org.za/wp-content/uploads/2025/12/vol_II_main_30.pdf#page=128

These works should be inspected for language coverage, methodology and dataset suitability before being incorporated into experiments.

## 6. African language models and initiatives

Several models and initiatives are relevant to the broader project landscape.

Examples identified for further investigation include:

- **MzansiLM:** A potentially useful South African language-model baseline.
- **JuaFlow:** A catalogue of models relevant to African language technology. https://juaflow.com/models
- **Vambo AI:** An African language AI initiative, including its MORENA model. https://vambo.ai/
- **Botlhale AI:** A South African language technology company focused on helping organisations communicate with customers in languages they understand. https://botlhale.ai/

These are potential comparison points and sources of technical inspiration. Their actual usefulness will depend on model availability, language coverage, architecture, licensing and measured performance.

## 7. South African context

The development of language technology takes place within a broader South African AI policy and socioeconomic environment.

National AI policy discussions highlight opportunities in areas such as:
- Education.
- Healthcare.
- Agriculture.
- Employment and skills development.
- Public services.
- Innovation and economic growth.

They also recognise the importance of addressing the digital divide and ensuring that underserved communities can benefit from AI.

The project is aligned with the broader need for locally relevant language technologies, while remaining focused on a specific technical question: how well can existing AI systems process and understand IsiXhosa?

Relevant policy and industry sources are listed in [Data Sources](data-sources.md).

## 8. Research opportunities

The background research suggests several areas worth investigating.

### 8.1 Tokenisation and morphology

Do multilingual models represent IsiXhosa efficiently? Does token fragmentation correlate with errors in classification, generation or comprehension?

### 8.2 Natural code-switching

Can models distinguish between borrowing and code-switching? Can they interpret mixed-language sentences without losing meaning?

### 8.3 Context and pragmatics

Can models identify indirect requests, implied meaning, idioms and conversational intent in IsiXhosa?

### 8.4 Commonsense reasoning

Can models reason about everyday situations expressed in IsiXhosa, rather than simply translate the words?

### 8.5 Model adaptation

Can targeted training improve performance on specific IsiXhosa tasks? Which adaptation approaches provide measurable improvements?

### 8.6 Evaluation methodology

How can an evaluation benchmark account for grammatical correctness, naturalness, meaning preservation and cultural or conversational context?

## 9. Proposed research direction

The project will investigate the relationship between linguistic representation, model understanding and model performance.

A useful experimental progression is:

1. Compare tokenisation across selected models.
2. Evaluate baseline performance on carefully selected IsiXhosa tasks.
3. Build targeted examples for code-switching, morphology and contextual understanding.
4. Analyse recurring model errors.
5. Adapt selected models using appropriate resources.
6. Evaluate whether adaptation improves performance.
7. Make the results accessible through an interactive application.

## 10. Research limitations

Several limitations must be acknowledged:

- Available datasets may not represent everyday spoken IsiXhosa.
- Formal written language may differ substantially from informal digital communication.
- Synthetic data may introduce unnatural expressions or systematic errors.
- Model performance may vary across dialects, domains and linguistic contexts.
- Human evaluation may be necessary for tasks where automatic metrics are insufficient.
- Dataset licensing and consent may restrict redistribution or model training.

The project will document these limitations alongside experimental results.

## 11. Further reading

See [Data Sources](data-sources.md) for the working register of datasets, research papers, repositories, policy documents and other references.