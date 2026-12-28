# Graph-Based Product Recommendation System

A network analytics project that models Amazon product co-purchases as a graph to identify influential products, discover product communities, predict missing co-purchase links, and generate item-to-item recommendations.

Completed for **DAAN/INSC 846 – Network and Predictive Analytics**, Penn State Great Valley, Spring 2026.

## Results at a glance

| Metric | Popularity baseline | Graph-based recommender |
| :--- | ---: | ---: |
| Precision@10 | 0.0020 | **0.0697** |
| Recall@10 | 0.0142 | **0.5744** |
| NDCG@10 | 0.0078 | **0.4695** |

A separate logistic regression link-prediction experiment achieved **ROC-AUC = 0.8931**. The graph-based recommender retrieved substantially more held-out co-purchases than the global popularity baseline and ranked relevant products higher in the top 10.

These results are from the saved notebook outputs, using the reduced 10,000-node graph. They measure recovery of randomly held-out historical edges, not future sales or online recommendation performance.

## Dataset

The project uses the [Amazon product co-purchasing network metadata](https://snap.stanford.edu/data/amazon-meta.html) from the Stanford Network Analysis Project (SNAP). Nodes represent products; edges represent frequently co-purchased products. The original metadata collection contains 548,552 product records. The analysis uses a prepared subset and converts the co-purchase relationships into an undirected NetworkX graph.

| Graph / input | Products or nodes | Edges or edge records |
| :--- | ---: | ---: |
| Prepared CSV files | 259,167 product records | 1,234,870 edge records |
| Full constructed graph | 262,110 nodes | 899,787 unique undirected edges |
| Centrality analysis graph | 50,000 nodes | 111,718 edges |
| Link-prediction and recommender graph | 10,000 nodes | 15,947 edges |

The graph contains more nodes than the product metadata table because some endpoints have no corresponding metadata record. The notebook uses the highest-degree nodes to construct smaller induced subgraphs for computationally intensive analysis.

The two prepared CSV inputs used in the original run are not included in this repository package. To reproduce that run, obtain the original prepared files:

| File | Required columns |
| :--- | :--- |
| `products.csv` | `id`, `title`, `group`, `salesrank`, `rating`; original file also includes `review_cnt`, `downloads` |
| `copurchase.csv` | `Source`, `Target` (integer product IDs, not ASIN strings) |

The SNAP download is the original metadata source; it is not directly interchangeable with these processed CSVs. Exact preprocessing and CSV generation are not included in the supplied notebook.

## Methodology

### 1. Network construction and exploratory analysis
- Examined product categories, ratings, and sales rank; treated zero ratings as missing for rating analysis.
- Built an undirected co-purchase graph with NetworkX and evaluated graph density, degree distribution, connectivity, and clustering.
- The full graph had one connected component, density approximately 0.0000262, and average clustering coefficient 0.4198.

### 2. Centrality and community detection
- Ranked influential products using degree centrality, PageRank, and approximate betweenness centrality.
- Applied Louvain community detection to the 10,000-node graph.
- Identified potential cross-selling products using betweenness and the number of distinct communities represented among neighboring nodes.

![Louvain communities and bridge products](figures/community_bridges.png)

*Community visualization from the original notebook. High-betweenness products can connect otherwise distinct communities.*

### 3. Supervised link prediction
- Removed 10% of the reduced graph's edges to form a graph for feature computation.
- Constructed a balanced pair dataset with 1,594 positive examples and 1,594 sampled non-edges.
- Extracted seven features: endpoint degrees, endpoint clustering coefficients, common neighbors, Jaccard similarity, and Adamic–Adar similarity.
- Trained logistic regression on a 70/30 pair-level split and evaluated ROC-AUC.

![ROC curve for logistic regression link prediction](figures/roc_curve.png)

### 4. Graph-based recommendations
- Compared a global degree-based popularity baseline against a two-hop candidate expansion ranked by Adamic–Adar similarity.
- Excluded existing direct neighbors from the graph-based recommender during held-out edge evaluation.
- Randomly withheld 10% of the reduced graph's edges and measured Precision@10, Recall@10, and NDCG@10 across up to 300 seed products.
- Implemented a separate hybrid ranking prototype that combines Adamic–Adar, PageRank, betweenness, and normalized degree, with a category cap to improve diversity. The headline metrics above evaluate the simpler Adamic–Adar method, not this hybrid prototype.

![Two-hop graph recommendations with highlighted candidate products](figures/two_hop_recommendations.png)

*Example two-hop expansion: gold nodes show graph-based candidate recommendations beyond the seed's direct connections.*

## Tech stack

Python, Pandas, NumPy, NetworkX, Matplotlib, scikit-learn, python-louvain, Jupyter Notebook.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── networkanalysis_final.ipynb
└── figures/
    ├── community_bridges.png
    ├── roc_curve.png
    └── two_hop_recommendations.png
```

## How to run locally

The original analysis was performed using Python in a notebook environment.

1. Clone this repository and navigate to its root.
2. Create and activate a Python virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

   On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`.

3. Place the original prepared `products.csv` and `copurchase.csv` files in the repository root.
4. Launch Jupyter:

   ```bash
   jupyter lab
   ```

5. Open [networkanalysis_final.ipynb](networkanalysis_final.ipynb) and run the cells in order. Some full-graph calculations and network layouts may require considerable time or memory.

The notebook includes the original saved outputs, so results and visualizations can also be inspected without rerunning it. Dependencies are provided based on the imports; exact environment versions were not fully recorded.

## Limitations and future work

- The high-degree-node sampling strategy favors well-connected products and may underrepresent less popular or cold-start items.
- The random edge holdout is not a chronological split or a test against actual future transactions.
- The link-prediction negative sampler checks non-edges against the graph after positive edges are removed. It could therefore sample a held-out positive as a negative; a stricter evaluation should exclude all original edges and deduplicate unordered pairs.
- The recommendation baseline is a simple global popularity heuristic, not a production collaborative filtering system.
- Future extensions include temporal evaluation, stronger comparison baselines, and testing the hybrid ranking model on held-out data.

## Acknowledgments

Academic team project by **Bilal Khan and Swasti Jain**, Penn State Great Valley.

Dataset reference: J. Leskovec, L. A. Adamic, and B. A. Huberman, *The Dynamics of Viral Marketing*, ACM Transactions on the Web, 2007. [SNAP dataset page](https://snap.stanford.edu/data/amazon-meta.html).
