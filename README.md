# Dataset Documentation

## Overview

The dataset contains detailed information about car insurance policyholders, their vehicles, and their claim history.

Each record represents an individual customer/policyholder record.

## Fields

| Field | Description | Type |
|---|---|---|
| ID | Unique identifier for a policyholder or insurance record | Numeric / Text |
| Birthdate | Date of birth of the policyholder | Date |
| Car Color | Exterior color of the insured vehicle | Categorical |
| Car Make | Manufacturer or brand of the car | Categorical |
| Car Model | Specific model of the insured car | Categorical |
| Car Use | Primary purpose of the car, such as Personal, Commercial, or Commute | Categorical |
| Car Year | Manufacturing year of the vehicle | Numeric |
| Coverage Zone | Geographic risk area | Categorical |
| Education | Highest education level attained | Categorical |
| Gender | Gender of the policyholder | Categorical |
| Marital Status | Marital status of the policyholder | Categorical |
| Parent | Whether the policyholder has children | Boolean / Categorical |
| Claim Amt | Total monetary value of claims filed | Numeric |
| Claim Freq | Number of claims filed | Numeric |
| Household Income | Annual household income | Numeric |
| Kids Driving | Number of licensed driving kids in the household | Numeric |

## Business Use of Important Fields

### Customer Fields

Customer demographic fields support segmentation and analysis of policyholder behavior.

### Vehicle Fields

Vehicle information can be used to compare risk and claims across makes, models, usage types, and vehicle age.

### Claim Fields

- `Claim Amt` supports total loss, average claim amount, and claim-severity analysis.
- `Claim Freq` supports claim-frequency and customer-risk analysis.

### Kids Driving

The `Kids Driving` field provides a household-level risk dimension and can be grouped into categories such as:

- None
- 1 Kid
- 2 Kids
- 3+ Kids

## Data Source

The source dataset is embedded/used by the Power BI project. No separate raw dataset is included in this repository unless it is intentionally added by the project owner.

## Privacy Notice

Check the dataset and PBIX before making the repository public. Do not publish confidential or personally identifiable information without appropriate authorization.
