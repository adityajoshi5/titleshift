# TitleShift

How much does it take to change what AI thinks you do?

Consider the following job titles.
- Data Scientist
- Data Scientist | Amsterdam
- Data Scientist | €85,000
- Data Scientist | 32–40 uur
- Data Scientist | Hybrid
- Data Scientist | Amsterdam | €85,000 | Hybrid
 
A human would probably classify all six under the same occupation.

Would a machine learning model do the same?

## Motivation
Several years ago, I worked on machine learning systems for recruitment, including matching candidates to jobs at scale.
Since then, the technology available for solving these problems has changed considerably. We now have powerful pretrained language models, specialized embeddings and sophisticated retrieval systems.

I'm curious about how much progress we have made on some of the seemingly simple problems.

## Research questions
1. How sensitive are job title embeddings to occupationally irrelevant information?
2. Do domain-specific models outperform general-purpose embedding models?
3. Can traditional NLP techniques outperform modern transformers under certain conditions?
4. Can aggregate accuracy conceal significant changes in model behaviour?
5. How reliable are the ground-truth labels used to evaluate these systems?

## Proposed methodology
### Dataset
I plan to use the publicly available [JobBERT evaluation dataset](https://github.com/jensjorisdecorte/JobBERT-evaluation-dataset), containing job titles mapped to the European Skills, Competences, Qualifications and Occupations (ESCO) classification.

| Model | Approach |
|---|---|
| TF-IDF | Traditional lexical matching |
| MiniLM | General-purpose sentence embeddings |
| JobBERT-v2 | Domain-specific job title embeddings |

### Example of an experiment
| Experiment | Modification |
|---|---|
| Location | Amsterdam |
| Compensation | €85,000 |
| Working hours | 32–40 uur |
| Working arrangement | Hybrid |
| Language | English vs. Dutch metadata |
| Formatting | Separators and punctuation |
| Combined | Multiple modifications |

### Evaluation Metrics
- Top-1 accuracy
- Prediction flip rate
- Correct-to-incorrect transitions
- Incorrect-to-correct transitions
- Embedding similarity
- Inference latency

## Project roadmap
- [ ] Explore the dataset and investigate label quality.
- [ ] Implement a classical NLP baseline.
- [ ] Integrate pretrained embedding models.
- [ ] Generate controlled title variations.
- [ ] Evaluate prediction stability.
- [ ] Investigate unexpected model behaviour.
- [ ] Develop an interactive results explorer.
- [ ] Publish findings and reproducible experiments.

## References
- [JobBERT — Understanding Job Titles through Skills](https://arxiv.org/abs/2109.09605?utm_source=aditya-joshi.com)
- [Beyond Accuracy — Behavioral Testing of NLP Models with CheckList](https://aclanthology.org/2020.acl-main.442/)
- [JobBERT-v2](https://huggingface.co/TechWolf/JobBERT-v2)
- [All-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [ESCO Classification](https://esco.ec.europa.eu/select-language?destination=/node/1)

What seemingly harmless information have you encountered in job titles that might confuse a matching algorithm?

Suggestions for additional experiments are welcome through GitHub Issues.
