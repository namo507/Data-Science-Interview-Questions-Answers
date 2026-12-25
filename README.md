# Data science interview practice

Seven sets of questions cover the work between a raw table and a defensible modeling decision. This is a study fork of [Youssef Hosni’s question bank](https://github.com/youssefHosni/Data-Science-Interview-Questions-Answers), which grew out of his [LinkedIn series](https://www.linkedin.com/in/youssef-hosni-b2960b135/) and answers from the community.

## Try one case across three topics

Suppose a classifier flags 20 of 1,000 records for review. Eight flagged records are true positives. An independent audit finds two more positives among the unflagged records. Would you change the threshold?

```mermaid
flowchart TD
    A["Check the unit of analysis"] --> B["Count errors and correct flags"]
    B --> C["Calculate precision and recall"]
    C --> D["Decide which errors cost more"]
    D --> E["Explain the trade-off"]
```

1. **Check the table.** If one record appears in several review rows, a join can inflate the counts. Use [SQL and databases, Q1–2](SQL%20%26%20DB%20Interview%20Questions%20%26%20Answers%20for%20Data%20Scientists.md) to explain which key should be unique.
2. **Work the numbers.** Precision is 8/20, or **40%**. Recall is 8/10, or **80%**. Predicting no positives would still yield 99% accuracy while missing every positive. Compare your explanation with [machine learning, Q12 and Q17](Machine%20Learning%20Interview%20Questions%20%26%20Answers%20for%20Data%20Scientists.md).
3. **Challenge the sample.** What if only flagged records were reviewed? Without evidence about missed positives, recall would be unknown. [Statistics, Q5](Statistics%20Interview%20Questions%20%26%20Answers%20for%20Data%20Scientists.md) provides a starting point for discussing selection bias.

A useful closing answer names both the cost of missing a case and the number of reviews the team can handle. The counts alone cannot tell you the best threshold.

## More practice

| Topic | Try explaining |
| --- | --- |
| [Python](Python%20Interview%20Questions%20%26%20Answers%20for%20Data%20Scientists.md) | How should repeated values affect an array intersection? |
| [Probability](Probability%20Interview%20Questions%20%26%20Answers%20for%20Data%20Scientists.md) | When does a sequence of Bernoulli trials produce a binomial count? |
| [Deep learning](Deep%20Learning%20Questions%20%26%20Answers%20for%20Data%20Scientists.md) | How would you recognize exploding gradients during training? |
| [Project interviews](Resume%20Based%20Questions.md) | Which decision changed the course of a project, and what evidence informed it? |

The [figure collection](Figures/) includes diagrams of joins, cross-validation and classification metrics. Some links inside the topic files return to the original repository.

## Further reading from the original series

[Collected articles](https://youssefraafat57.medium.com/list/data-science-interview-questions-6789a80bdb14) · [Contributors](https://github.com/youssefHosni/Data-Science-Interview-Questions-Answers/graphs/contributors)

* [Top LLM Interview Questions & Answers for Data Scientists](https://levelup.gitconnected.com/top-large-language-models-llms-interview-questions-answers-d7b83f94c4e?sk=ba9875db71eb42aa0c5fa717f2dd7bd0)
* [Top Computer Vision Interview Questions & Answers for Data Scientists Part 1](https://levelup.gitconnected.com/top-computer-vision-interview-questions-answers-part-1-7eddf45cfdf7?sk=f0b106cf3aab70fa27f07c61d5bc3965)
* [Top Computer Vision Interview Questions & Answers for Data Scientists Part 2](https://levelup.gitconnected.com/top-computer-vision-interview-questions-answers-part-2-107244fc4289?sk=661863bf1a32af631451c9b43bce8868)
* [Top Computer Vision Interview Questions & Answers for Data Scientists Part 3](https://levelup.gitconnected.com/top-computer-vision-interview-questions-answers-part-3-1e43909131b2?sk=9a10e41649c4c6a2088903e4d2db2a72)
