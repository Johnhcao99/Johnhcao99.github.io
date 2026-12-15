---
layout: default
title: The Right Answer, for Less
description: A team project on choosing among 11 language models to reduce response costs while maintaining quality on RouterBench.
permalink: /projects/right-for-less/
background: /assets/images/church-spire.jpg
---

[Home]({{ '/' | relative_url }}) · [Projects]({{ '/projects/' | relative_url }})

# The Right Answer, for&nbsp;Less

*Erdős Data Science Boot Camp · Fall 2026*

[Slides (PDF)](https://0ada4d8c-c79a-4c34-ac13-e0af292bbc99.filesusr.com/ugd/5c6697_9d79e13c53504175a6d40e29d4095b03.pdf) · [GitHub repository](https://github.com/Erdos-Projects/fall-2026-right-for-less) · [Test analysis](https://github.com/Erdos-Projects/fall-2026-right-for-less/blob/main/4_Final_Test/test_results_analysis.md)

When is it worth paying for a more expensive language model? Our team built a router that chooses among 11 models for each prompt by weighing the expected response quality against the estimated cost.

I used grouped cross-validation to compare k-nearest neighbors (kNN) with regression models. The final router uses kNN to predict scores and XGBoost to predict costs.

## Results on RouterBench

On 7,300 held-out prompts, the router reduced recorded response costs by **37.66%** compared with using GPT-4 for every prompt. The mean scores were nearly identical.

| Strategy | Cost per 1,000 prompts | Mean score |
|:---|---:|---:|
| GPT-4 only | $3.28 | 0.7798 |
| Router | $2.04 | 0.7805 |

The router sent 30% of prompts to other models. Those prompts accounted for 63% of the original GPT-4 cost. These figures use historical benchmark prices and exclude the cost of running the router.

*With Garen Chiloyan, Haotan Han, Aprameya Girish Hebbar, Eunice Ng, and Guanhua Shao.*
