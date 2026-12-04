# CMP6202 final reproduction

CMP6202 final reproduction
Google Colab (recommended)
1. Place CMP6202_Final.zip directly in Google Drive → My Drive. Back up any existing CMP6202_Final_Results.zip there.
2. Open CMP6202_Final_Colab.ipynb in a fresh Colab runtime.
3. Select Runtime → Run all and authorise Drive access. The first code cell creates a fresh extraction directory, finds the input data, and prints library versions. Do not install the local requirements in Colab.
4. Verify the five source hashes, 23 validation checks and exported metrics. The final cell saves CMP6202_Final_Results.zip directly to My Drive, replacing a previous file of the same name. Save the executed notebook.
5. Alternatively set USE_GOOGLE_DRIVE = False in the setup cell to use the Colab file upload prompt.
Local execution
Extract the ZIP, enter the CMP6202_Final directory, create an isolated Python environment, install requirements-local.txt, and run python analysis.py (or open the notebook locally). Move any existing results folder before starting a new run. The export is written to the project parent directory. Local dependency versions differ from the supplied Colab run; exact numerical agreement is not guaranteed.

## Sources and attribution
Department for Transport, Road safety open data: https://www.gov.uk/government/statistical-data-sets/road-safety-open-data

Data catalogue: https://www.data.gov.uk/dataset/cb7ae6f0-4be6-4935-9277-47e5ce24a11f/road-accidents-safety-data

Contains public sector information licensed under the Open Government Licence v3.0: https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

DfT severity recording guidance: https://www.gov.uk/government/publications/guide-to-severity-adjustments-for-reported-road-casualty-statistics

Software documentation: https://scikit-learn.org/stable/ and https://xgboost.readthedocs.io/


