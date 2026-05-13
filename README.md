# Facebook Link Prediction with GCN, GraphSAGE, and GAT

This project implements link prediction on the SNAP Facebook friendship graph.

## Files

- `facebook_link_prediction_gnn.ipynb`: main notebook.
- `requirements.txt`: Python dependencies.

## Dataset placement

Create this folder structure:

```text
data/raw/
  facebook_combined.txt.gz
  facebook.tar.gz
  readme-Ego.txt
```

Then open and run the notebook.

## Task

Binary link prediction:

- `1`: friendship edge exists.
- `0`: friendship edge does not exist.

## Models

- GCN
- GraphSAGE
- GAT

## Metrics

- ROC-AUC
- Average Precision
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- ROC curve
- Precision-recall curve
