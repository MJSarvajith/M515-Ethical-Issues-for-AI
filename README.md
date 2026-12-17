# German Credit Fairness Project

## Folder structure

- `main_notebook/German_Credit_Fairness_Project.ipynb`: editable notebook, with source content under 20,000 characters.
- `main_notebook/German_Credit_Fairness_Project.html`: executed HTML export for review and the assessment submission format.
- `data/german.data`: local dataset used by the notebook.
- `data/german_credit_dataset_source.zip`: original UCI archive supplied for this project.
- `data/dataset_documentation.txt`: dataset attribute and cost-matrix documentation.
- `outputs/`: generated CSV tables and PNG charts.

## Run locally and offline

Extract this ZIP. Keep the three folders together. Install the libraries if required:

`pip install pandas numpy matplotlib scikit-learn jupyter`

Open the notebook in Jupyter or VS Code. Run all cells. The notebook locates `data/german.data` from either the project root or `main_notebook` working directory. It writes tables and charts to `outputs`.

## Run in Google Colab

Upload and open the notebook. If the local `data` folder is not present, run the data-loading cell and upload either `german.data` or `german_credit_dataset_source.zip` when prompted.

## Important notes

The experiment uses the supplied historical Statlog German Credit dataset. The results are specific to one stratified 75/25 split and should not be interpreted as evidence about current applicants or a deployable lending system. The age-under-25 test subgroup is small. The notebook reports fairness and predictive metrics together because improving one measure does not guarantee improvement in every other measure.

The UCI dataset URL is https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data
