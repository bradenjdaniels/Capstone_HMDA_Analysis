# Capstone_HMDA_Analysis
This repository includes three .ipynb files, which should be run in the order, LEIs_in_25_HMDA_Names.ipynb, Join_LEI_HMDA_Files.ipynb, HMDA_Analysis.ipynb

The exports from the first two files feed into the next file, and the input for the first file, should be a single year's Loan Application Records file, which can be exported from this FFIEC site: https://ffiec.cfpb.gov/data-browser/data/2025?category=nationwide, though this file is too big to upload here.

The LEIs_in_25_HMDA_Names.ipynb file, builds a list of all unique lender Legal Entity Identifiers in the dataset, and uses the pygleif client to look up the legal name of each LEI.

The Join_LEI_HMDA_Files.ipynb file left joins the full Loan Application Records file with the file that inlcudes LEIs and Legal Names.

The HMDA_Analysis.ipynb file uses the joined file, to perform the brunt of the analysis, calculating flags for predatory behaviors, generating a summary across all loans including co-occurrence matrices, then aggregating loan-level statistics across lenders to provide an analysis of lenders and create an output file that can be used to create a lender scorecard.
