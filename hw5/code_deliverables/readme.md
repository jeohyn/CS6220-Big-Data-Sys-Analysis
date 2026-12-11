# CS6220 BDS Homework 5

## Node2Vec Graph-Based Recommendation

In this experiment, I implemented Node2Vec to evaluate graph-based node recommendations on two graphs of different sizes. The goal was to examine recommendation quality using embedding similarity and compare the results with different values of K.

## Model & Environment

- **Algorithm:** Node2Vec
- **Environment:** Google Colab
- **Dataset:** ca-GrQc Collaboration Network (Stanford SNAP)
- **Graphs:**
  - Small Graph: 300 nodes
  - Large Graph: 5,242 nodes
- **Embedding Dimension:** 64
- **Evaluation Metrics:** Precision@K and NDCG@K

The Small Graph was extracted as a 300-node subgraph from the original graph.

## Implementation

Node2Vec embeddings were trained on both graphs using the same parameters (walk length = 20, number of walks = 10, p = 1, q = 1, and epochs = 5).

Five query nodes with degree ≥ 3 were selected from each graph. For each query node, the top 5 and top 10 most similar nodes were recommended using cosine similarity.

Recommendation quality was evaluated using:

- **Precision@K:** Evaluated using 1-hop, 2-hop, and 3-hop relationships.
- **NDCG@K:** Evaluated recommendation relevance and ranking quality.

## Results

### Training Time

| Graph       | Training Time |
| ----------- | ------------: |
| Small Graph |     1.768 sec |
| Large Graph |    44.032 sec |

### Recommendation Quality

| Graph |   K | 1-hop | 2-hop | 3-hop |   NDCG |
| ----- | --: | ----: | ----: | ----: | -----: |
| Small |   5 |  0.84 |  1.00 |  1.00 | 0.9503 |
| Small |  10 |  0.76 |  1.00 |  1.00 | 0.9678 |
| Large |   5 |  0.64 |  0.88 |  0.92 | 0.9528 |
| Large |  10 |  0.34 |  0.80 |  0.86 | 0.9517 |

The results show that 1-hop Precision decreased as K increased, while NDCG remained relatively stable. Multi-hop Precision indicates that many recommended nodes were still structurally close to the query nodes.

## Visualization

Top-5 and Top-10 recommendations for each query node were visualized using horizontal bar charts based on cosine similarity.

## How to Run

1. Open the `Big_data_system_&_analysis_hw5.ipynb` file in Google Colab.
2. Install the required packages.
3. Run the notebook cells in order.
4. Review the recommendation results, evaluation metrics, and visualizations.

## References

- Node2Vec Paper: https://arxiv.org/abs/1607.00653
- ca-GrQc Dataset: https://snap.stanford.edu/data/ca-GrQc.html
- Node2Vec Implementation: https://github.com/eliorc/node2vec

## Author

Georgia Institute of Technology  
Computer Science  
Jeong Hyeon Cha
