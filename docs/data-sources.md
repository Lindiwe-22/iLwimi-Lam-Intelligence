# Data Sources and Research Resources

## 1. Purpose

This document records datasets, research papers, repositories, models and institutional resources relevant to iLwimi Lam Intelligence.

It serves three purposes:

1. Identify existing resources that may support IsiXhosa NLP experiments.
2. Record the origin, language coverage and potential use of each resource.
3. Track licensing, quality and suitability checks before a resource is used.

A resource appearing in this register does not automatically mean that it is suitable for training, redistribution or commercial use.

## 2. Resource assessment principles

Each resource should be assessed against the following criteria.

| Criterion | Questions |
|---|---|
| Language coverage | Does it contain IsiXhosa? Which other languages are included? |
| Data type | Is it text, speech, parallel data, labels, model weights or research material? |
| Domain | What subject matter does it represent? |
| Quality | Is it human-created, human-validated, machine-generated or automatically collected? |
| Size | How many records, sentences or examples are available? |
| Licence | What are the permitted uses and redistribution conditions? |
| Provenance | Who created the data and where did it originate? |
| Suitability | Which project experiments could it support? |
| Limitations | What biases, gaps or quality concerns should be considered? |

**Important:** Licence and suitability must be checked at the individual resource and version level. A dataset being publicly accessible does not necessarily mean that it can be freely used for model training or redistributed.

## 3. Datasets

### 3.1 Mzansi Text

- **Resource:** Mzansi Text
- **Repository:** https://huggingface.co/datasets/uctnlp/mzansi-text
- **Type:** Text dataset.
- **Potential use:** Investigating South African language representation and identifying material relevant to IsiXhosa experiments.
- **Status:** Pending inspection.

Before using this dataset, establish:
- Which languages are represented.
- Whether IsiXhosa is included and how much data is available.
- The domains and sources of the text.
- Whether the text is labelled or unlabelled.
- The licence and permitted uses.
- Whether there are duplicates, noisy records or other quality issues.

### 3.2 T2X IsiXhosa

- **Resource:** T2X
- **Repository:** https://huggingface.co/datasets/uctnlp/t2x
- **Type:** Data-to-text dataset.
- **Language relevance:** English WebNLG material translated into IsiXhosa.
- **Potential use:** Data-to-text generation, language generation and evaluation of structured-to-natural-language tasks.
- **Status:** Candidate resource; inspect the current dataset card and files before use.

The dataset is relevant because it provides a possible route for investigating how models generate IsiXhosa from structured information.

Its domain and translation methodology should be considered when interpreting results. Performance on this dataset should not be treated as a general measure of everyday IsiXhosa understanding.

### 3.3 SA-Knowledge

- **Resource:** SA-Knowledge
- **Repository:** https://huggingface.co/datasets/sello-ralethe/SA-Knowledge
- **Type:** Multilingual knowledge and language dataset.
- **Languages identified:** isiZulu, IsiXhosa, Sepedi, Sesotho and English.
- **Potential use:** Government-domain language processing, question answering and multilingual experiments.
- **Status:** Candidate resource; inspect its current structure, licence and language distribution.

Areas to investigate:
- Parallel and monolingual data.
- Knowledge-base records.
- Question-answering examples.
- Multi-hop reasoning examples.
- General-purpose examples.
- The amount and quality of IsiXhosa material.

### 3.4 Mendeley dataset

- **Resource:** Mendeley Data
- **Repository:** https://data.mendeley.com/datasets/3p5v7g3bgw/1
- **Type:** Dataset; exact contents to be established.
- **Potential use:** Undetermined.
- **Status:** Pending inspection.

Do not include this resource in model experiments until its contents, language coverage, provenance, licence and quality have been reviewed.

## 4. Research papers and benchmarks

### 4.1 NGLUEni

- **Paper:** https://aclanthology.org/2024.lrec-main.1071/
- **Research record:** https://pubs.cs.uct.ac.za/id/eprint/1669/
- **Code:** https://github.com/francois-meyer/nglueni
- **Languages:** IsiXhosa, isiZulu, isiNdebele and Siswati.
- **Type:** Nguni language understanding research and benchmark resources.
- **Potential use:** Baseline evaluation, multilingual experiments and comparison with adapted Nguni models.

NGLUEni is a particularly relevant resource because its focus includes IsiXhosa and other Nguni languages.

The project should inspect its tasks, individual datasets, evaluation methodology and model licences before selecting experiments.

### 4.2 AfroCS-xs

- **Paper:** https://aclanthology.org/2025.acl-long.1601.pdf
- **Type:** Synthetic code-switching dataset and methodology.
- **Languages:** Afrikaans, Sesotho, Yoruba, isiZulu and English.
- **IsiXhosa coverage:** Not included.
- **Potential use:** Methodological reference for designing code-switching experiments.
- **Status:** Research reference, not an IsiXhosa training dataset.

AfroCS-xs may help inform the design of an IsiXhosa-English code-switching dataset. Its language coverage must not be misrepresented.

### 4.3 SAfriSenti

- **Paper/resource:** https://pmc.ncbi.nlm.nih.gov/articles/PMC12140235/
- **Type:** South African sentiment analysis research.
- **Potential use:** Understanding sentiment analysis approaches, task design and language-specific evaluation.
- **Status:** Pending detailed inspection of language coverage and available data.

### 4.4 South African code-switch detection research

- **Paper:** https://2025.sacair.org.za/wp-content/uploads/2025/12/vol_II_main_30.pdf#page=128
- **Type:** Research on code-switch detection.
- **Potential use:** Understanding existing approaches to identifying language switches in South African language data.
- **Status:** Pending inspection of methodology, language coverage and any associated datasets.

### 4.5 South African higher education AI survey

- **Article:** https://www.sciencedirect.com/science/article/pii/S2352340925005402
- **Type:** Survey data concerning artificial intelligence in South African higher education.
- **Potential use:** Background context on generative AI awareness, adoption and attitudes.
- **Not a language training dataset.**

The reported survey findings may help contextualise AI adoption in South Africa. They should not be used as evidence of IsiXhosa model performance or as training data without a separate assessment.

## 5. Institutional and community resources

### 5.1 SADiLaR

- **Organisation:** South African Centre for Digital Language Resources
- **Repository:** https://repo.sadilar.org/home
- **Potential use:** Discovering South African language datasets, research outputs and digital language resources.

SADiLaR is an important starting point for identifying existing resources and avoiding unnecessary duplication of previous work.

### 5.2 Masakhane

- **Repository:** https://github.com/masakhane-io/masakhane-community
- **Potential use:** African language NLP research, collaboration, datasets and community-developed tools.

### 5.3 DSFSI dataset registry

- **Repository:** https://github.com/dsfsi/dsfsi-datasets
- **Potential use:** Discovering datasets relevant to South African data science and language research.

### 5.4 African LLM datasets

- **Repository:** https://github.com/The-African-Research-Collective/african-llm-datasets
- **Potential use:** Discovering datasets and research resources for African language models.

## 6. Models and model catalogues

The following resources are candidates for model comparison and further investigation.

| Resource | Link | Potential relevance |
|---|---|---|
| MzansiLM | To be established | South African language-model baseline |
| JuaFlow | https://juaflow.com/models | Discovering African language models |
| Vambo AI / MORENA | https://vambo.ai/ | African language model and language technology |
| NGLUEni models | https://github.com/francois-meyer/nglueni | Nguni-focused adapted models |

For each model, record:

- Model architecture.
- Base model and version.
- Supported languages.
- Training and adaptation methodology, where disclosed.
- Model licence.
- Hardware requirements.
- Inference requirements.
- Available evaluation results.
- Whether weights can be accessed and adapted.

A model's advertised language support should not be treated as proof of strong IsiXhosa performance.

## 7. South African policy and industry context

These resources provide background on the broader environment in which the project is being developed.

### 7.1 South Africa AI policy

- **Government document:** https://www.gov.za/sites/default/files/gcis_document/202604/54477gen3880.pdf
- **Potential use:** Understanding South Africa's AI policy direction, intended beneficiaries and national priorities.

### 7.2 Africa Data Protection: South Africa AI

- **Document:** https://www.africadataprotection.org/South-Africa-AI.pdf
- **Potential use:** Background on AI governance, digital inclusion and the relationship between AI development and socioeconomic conditions.

### 7.3 SARS AI statement

- **Article:** https://www.sars.gov.za/media-release/sars-supports-president-ramaphosas-call-to-turn-ai-ambition-into-action/
- **Potential use:** Context on public-sector AI adoption and opportunities for knowledge sharing.

### 7.4 Vodacom, University of Johannesburg and AWS

- **Article:** https://xml.co.za/vodacom-uj-aws-build-sa-ai-operational-skills/
- **Potential use:** Context on developing local AI skills and operational capacity.

### 7.5 South African AI startup ecosystem

- **Directory:** https://www.startupblink.com/top-startups/south-africa/software-data/artificial-intelligence
- **Potential use:** Understanding the local AI startup ecosystem.

Startup rankings are dynamic and should be recorded with an access date if quoted in project publications.

### 7.6 AI Factor

- **Article:** https://aifactor.co.za/editions/edition-76
- **Potential use:** Following developments in South African AI policy and industry discussions.

Policy and industry commentary should be distinguished from legislation, official government announcements and peer-reviewed research.

## 8. Additional language technology examples

### MoUJi — University of Johannesburg

MoUJi is a university virtual assistant described in the project's background research as an example of conversational technology developed for student support.

It is relevant as an applied example of how language technology can provide access to institutional information.

**Source status:** A direct source URL still needs to be added before using this as a formal reference.

## 9. Data governance and copyright

Data availability does not automatically establish permission to use data for machine learning.

Before using a dataset, the project should consider:

1. **Copyright:** Who owns the material, and what licence governs its use?
2. **Consent and privacy:** Does the dataset contain personal or sensitive information?
3. **Provenance:** Where did the data originate, and how was it collected?
4. **Redistribution:** Can the original data or a modified version be shared?
5. **Model training:** Does the licence permit the intended training or adaptation?
6. **Outputs:** Could generated outputs reproduce protected or private material?

The project will monitor South African copyright and AI governance developments. Comparative international cases, including *Bartz v. Anthropic*, may inform discussion but should not be treated as binding South African legal authority.

This document is not legal advice. Legal questions should be reviewed against the applicable legislation, licences and current legal developments.

## 10. Dataset inspection checklist

Use this checklist when assessing a new dataset.

- [ ] Record the official dataset name and URL.
- [ ] Record the publisher or authors.
- [ ] Record the dataset version and access date.
- [ ] Identify all languages and language codes.
- [ ] Establish the number of examples per language.
- [ ] Identify the domain and data type.
- [ ] Inspect sample records.
- [ ] Check for duplicates and missing values.
- [ ] Assess whether translations are human-generated or machine-generated.
- [ ] Record the licence and usage restrictions.
- [ ] Identify privacy and consent considerations.
- [ ] Decide which experiment the dataset can support.
- [ ] Record known limitations.
- [ ] Document the decision to use, defer or exclude the dataset.

## 11. Resource status register

The following table is an initial working register. Status refers to the project's inspection and validation work, not to whether a resource exists.

| Resource | Category | Current status |
|---|---|---|
| Mzansi Text | Dataset | Pending inspection |
| T2X | Dataset | Candidate; inspect metadata and licence |
| SA-Knowledge | Dataset | Candidate; inspect metadata and licence |
| Mendeley dataset | Dataset | Contents not yet established |
| NGLUEni | Research and benchmark | High-priority resource to inspect |
| AfroCS-xs | Research and benchmark | Methodological reference; no IsiXhosa data |
| SAfriSenti | Research | Pending detailed inspection |
| Code-switch detection paper | Research | Pending detailed inspection |
| SADiLaR | Institutional repository | Resource discovery |
| Masakhane | Community/repository | Resource discovery |
| DSFSI dataset registry | Dataset registry | Resource discovery |
| African LLM datasets | Dataset registry | Resource discovery |
| MzansiLM | Model | Technical details to verify |
| JuaFlow | Model catalogue | Model discovery |
| Vambo AI / MORENA | Model initiative | Technical details to verify |
| MoUJi | Applied example | Primary source URL required |

## 12. Updating this register

Whenever a new dataset, model or research resource is considered:

1. Add it to the appropriate section.
2. Record its source and version.
3. Inspect the official metadata.
4. Verify language coverage and licensing.
5. Document its intended experimental use.
6. Update the resource status register.

The goal is to maintain a transparent record of where the project's data and research foundations come from.
## Source register

Status key: **Planned** (decided, not started), **To assess** (candidate, checks pending), **Evaluation only** (licence limits use), **Excluded**.

### Formal and translated text (feeds 01-tokenisation-lab)

| Source | Content | Licence | Natural or translated | Feeds | Status |
|---|---|---|---|---|---|
| ZA-Gov Multilingual and Vuk'uzenzele corpora (DSFSI) | Government parallel text, 11 official languages | Data CC-BY-SA 4.0, code MIT | Translated, formal | 01 | To assess |
| SADiLaR Nguni annotated parallel dataset | ~50,000 tokens per language, morphology, POS and lemma annotation | To verify on SADiLaR repository | Translated, formal | 01 | To assess |
| NGLUEni | Nguni benchmark datasets and adapted models | To verify per dataset | Mixed | 01, 03 | To assess |
| SA-Knowledge | South African language resources | To verify | To verify | 01 | To assess |
| Mzansi Text | South African language text | To verify | To verify | 01 | To assess |
| MeMaT (via OPUS) | isiXhosa-English medical parallel text | CC-BY unless specified; mobile-xhosa portion CC NC-SA | Translated, medical domain | 01 (supplementary) | To assess |
| MAFAND-MT (isiXhosa) | News-domain translation, dev and test sets only | CC-BY-NC 4.0 | Translated, news | 03 | Evaluation only |

### Natural text (feeds 02-code-switching and 04-language-evolution)

| Source | Content | Licence or terms | Natural or translated | Feeds | Status |
|---|---|---|---|---|---|
| YouTube comments (Data API v3) | Comments on videos with isiXhosa-speaking audiences | Comment authors retain copyright; YouTube API Services terms apply | Natural | 02, 04 | In progress (first pull: 848 comments, 9 videos) |
| Contributed sentences | Sentences and short exchanges written by isiXhosa speakers | Consent recorded per contributor | Natural, human-authored | 02, 03, 04 | Planned |
| Spoken Xhosa corpus (CLASP 2023) | Annotated natural speech with regional and social variation | Availability unconfirmed | Natural, spoken | 02 | To assess (contact authors) |
| Meta Content Library | Public Facebook and Instagram content via application | Access eligibility unverified | Natural | 02, 04 | To assess |

### Excluded

| Source | Reason |
|---|---|
| X (Twitter) | No free API access |
| Bluesky, Mastodon | Expected isiXhosa volume too low; Mastodon instance policies often prohibit research collection |
| Reddit | Restrictive API access; deferred |

## Handling rules (from README section 9.2)

- Every source gets a row above before any data is downloaded.
- YouTube pipeline stores comment text, video ID and comment ID only. No author names or channel IDs.
- Raw pulls live in a gitignored `data/raw/` folder and are never committed. Only aggregate metrics and reviewed, releasable sentences are published.
- Check YouTube's API data storage and refresh requirements before keeping a corpus long term.
- Mark every record as natural, translated or synthetic.
- Non-commercial licences (MAFAND-MT, mobile-xhosa) are kept out of any released model or dataset.
