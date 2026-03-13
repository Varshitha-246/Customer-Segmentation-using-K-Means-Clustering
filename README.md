# Customer Segmentation using K-Means Clustering

This project performs customer segmentation on mall customers using K-Means clustering.
It includes exploratory data analysis (EDA), elbow method analysis, model training, and visual cluster interpretation.

## Dataset

Source file: `data/Mall_Customers.csv`

Columns used:
- `CustomerID`
- `Gender`
- `Age`
- `Annual Income (k$)`
- `Spending Score (1-100)`

## Project Structure

```text
customer-segmentation-kmeans
|
|-- data
|   |-- Mall_Customers.csv
|
|-- notebooks
|   |-- customer_segmentation.ipynb
|
|-- images
|   |-- elbow_method.png
|   |-- clusters.png
|
|-- requirements.txt
|-- README.md
```

## Notebook Workflow

The notebook `notebooks/customer_segmentation.ipynb` contains the full analysis pipeline:

1. Import required libraries
2. Load dataset from `data/Mall_Customers.csv`
3. Perform basic EDA
4. Visualize feature distributions and relationships
5. Prepare clustering features
6. Apply Elbow Method (`k=1` to `k=10`)
7. Train K-Means with `k=5`
8. Add `Customer_Segment` labels to dataset
9. Plot customer clusters and centroids
10. Provide a segment-level summary table

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

1. Open `notebooks/customer_segmentation.ipynb`.
2. Select a Python kernel in VS Code.
3. Run all cells from top to bottom.

Generated charts will be saved to:
- `images/elbow_method.png`
- `images/clusters.png`

## Output

The final output includes:
- A cleaned and explored customer dataset
- Elbow plot for cluster selection
- Cluster visualization with centroids
- Segment assignment in `Customer_Segment`
- Mean profile summary by segment
