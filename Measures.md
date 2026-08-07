# DAX Measures

This file is a documentation template for the DAX measures used in the Power BI report.

The business requirements identify the following key measures:

- Total Policies
- Total Claim Amount
- Claim Frequency
- Average Claim Amount
- Gender-wise Total Policies

## 1. Total Policies

Purpose: Measures the size of the policyholder/policy base.

Example pattern:

```DAX
Total Policies = COUNTROWS('YourTable')
```

If the dataset contains a unique policyholder ID and the intended business definition is unique policyholders, use the appropriate distinct-count logic instead.

## 2. Total Claim Amount

Purpose: Measures the overall financial value of claims.

Example pattern:

```DAX
Total Claim Amount = SUM('YourTable'[Claim Amt])
```

## 3. Claim Frequency

Purpose: Measures the number/frequency of claims.

Example pattern:

```DAX
Claim Frequency = SUM('YourTable'[Claim Freq])
```

## 4. Average Claim Amount

Purpose: Measures average claim severity.

Example pattern:

```DAX
Average Claim Amount = AVERAGE('YourTable'[Claim Amt])
```

## 5. Gender-wise Total Policies

This is a segmentation of the Total Policies measure by the Gender field.

For example, the same Total Policies measure can be placed in a visual with:

```text
Axis / Legend: Gender
Values: Total Policies
```

## ⚠️ Important

The exact table name and final DAX expressions should be copied from the PBIX model if they differ from the example patterns above.

This file intentionally does not invent the final table name or model-specific DAX that cannot be verified from the available documentation.
