# CS6220 BDS Homework 3

## LLM Fine-tuning with LoRA

In this experiment, I compared the performance of LoRA by supervised fine-tuning Qwen2.5-1.5B-Instruct and Qwen2.5-1B-Instruct itself on the TruthfulQA dataset.

## Model & Dataset

- Model: Qwen/Qwen2.5-1.5B-Instruct
- Dataset: TruthfulQA
- Test Set: 100 questions
- Environment: Google Colab

At first, I used Qwen2.5-0.5B-Instruct, but its accuracy was low.
Despite applying prompt refinement and few-shot prompting, the improvement was insufficient, so it was changed to Qwen2.5-1.5B-Instruct.

## LoRA

LoRA was applied to `q_proj` and `v_proj`, and the two ranks were compared.

- r=8: 2,179,072 trainable parameters (0.1410%)
- r=16: 4,358,144 trainable parameters (0.2815%)

**`Big data system & analysis hw3.ipynb`**

It includes the code and experimental results for solving the problem required in the assignment.

## How to Run

1. Open the corresponding .ipynb file in Google Colab.
2. Install the required Python packages and dataset if necessary.
3. Run the cells in the notebook in order.
4. The notebook trains the models and shows the results.

## Results

| Model     | Accuracy | Avg. Query Time |
| --------- | -------: | --------------: |
| Baseline  |    57.0% |       3.735 sec |
| LoRA r=8  |    66.0% |       1.152 sec |
| LoRA r=16 |    66.0% |       1.046 sec |

Both LoRA r=8 and r=16 showed improved accuracy compared to the baseline.
However, even though r=16 had twice as many trainable parameters as r=8, its accuracy remained the same.

Additionally, while baseline models tended to generate relatively longer responses, LoRA models tended to produce shorter and more direct ones. In a simple question, I also confirmed that r=8 and r=16 produce the similar answer.

## References

- Qwen2.5: https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct
- TruthfulQA: https://github.com/sylinrl/TruthfulQA
- LoRA: https://arxiv.org/abs/2106.09685
- PEFT: https://huggingface.co/docs/peft

## Author

Georgia Institute of Technology
Computer Science
Jeong Hyeon Cha
