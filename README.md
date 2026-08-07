# Insurance Risk & Claims Analysis

## 📊 Project Overview

**Insurance Risk & Claims Analysis** is an interactive Power BI dashboard designed to analyze insurance policies, customer demographics, vehicle characteristics, and claim patterns.

The project is intended to help insurance stakeholders understand policyholder distribution, claim behavior, and potential risk factors through interactive KPIs and visual analysis.

## 🎯 Business Objective

The business requirement is to provide a centralized interactive Power BI dashboard because policy and claims data are scattered across multiple sources.

The dashboard focuses on:

- Measuring the size of the policyholder base
- Understanding the financial impact of claims
- Analyzing claim frequency and claim severity
- Understanding policyholder demographics
- Identifying vehicle-related and geographic risk patterns
- Supporting customer segmentation and insurance risk analysis

## 📌 Key KPIs

The dashboard requirements include:

- **Total Policies**
- **Total Claim Amount**
- **Claim Frequency**
- **Average Claim Amount**
- **Gender-wise Total Policies**

## 📈 Dashboard Analysis

The report is designed around two key dynamic measures:

- Total Claim Amount
- Total Policies

The required visual analysis includes:

| Analysis | Visualization |
|---|---|
| By Car Use | Donut Chart |
| By Car Make | Bar Chart |
| By Coverage Zone | Donut Chart |
| By Age Group | Frequency Chart / Histogram |
| By Car Year | Area Chart |
| By Kids Driving | Ribbon Chart |
| By Education | Pie Chart |
| Education & Marital Status | Matrix Heat Grid |

## 🗂️ Dataset Overview

The dataset contains information about car insurance policyholders, their vehicles, and their claim history.

Key fields include:

- ID
- Birthdate
- Car Color
- Car Make
- Car Model
- Car Use
- Car Year
- Coverage Zone
- Education
- Gender
- Marital Status
- Parent
- Claim Amt
- Claim Freq
- Household Income
- Kids Driving

## 🔍 Business Analysis Areas

### Customer Demographics

The project can be used to analyze policyholders by:

- Age
- Gender
- Education
- Marital Status
- Parent status
- Household income

### Vehicle Analysis

Vehicle-related analysis includes:

- Car Make
- Car Model
- Car Color
- Car Year
- Car Use

### Claims Analysis

Claims are analyzed using:

- Total Claim Amount
- Claim Frequency
- Average Claim Amount
- Claim patterns across customer and vehicle segments

### Risk Analysis

The project provides dimensions for examining risk based on:

- Vehicle usage
- Vehicle age
- Coverage zone
- Customer demographics
- Number of kids driving
- Claim frequency and claim amount

## 🛠️ Tools & Technologies

- **Microsoft Power BI**
- **Power Query**
- **DAX**
- **Data Visualization**
- **GitHub**

## 📁 Project Structure

```text
INSURANCE-RISK-AND-CLAIMS-ANALYSIS/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── PowerBI/
│   └── INSURANCE RISK and CLAIMS Data.pbix
│
├── Documentation/
│   ├── Business Requirements.pdf
│   └── Domain Document.pdf
│
├── Screenshots/
│   └── Add dashboard screenshots here
│
├── Dataset/
│   └── README.md
│
└── DAX/
    └── Measures.md
```

## 📚 Documentation

- [Business Requirements](Documentation/Business%20Requirements.pdf)
- [Domain Document](Documentation/Domain%20Document.pdf)
- [Dataset Documentation](Dataset/README.md)
- [DAX Measures](DAX/Measures.md)

## 🖥️ Dashboard Screenshots

Add exported screenshots of your Power BI dashboard to the `Screenshots` folder.

Recommended files:

```text
Screenshots/
├── dashboard-overview.png
├── claims-analysis.png
└── customer-analysis.png
```

Then update this section with Markdown image references.

## 🚀 How to Use

1. Clone or download this repository.
2. Open the `.pbix` file from the `PowerBI` folder using Microsoft Power BI Desktop.
3. If Power BI asks for data-source credentials or file locations, configure them according to your local dataset setup.
4. Explore the interactive dashboard using its filters and visuals.

## ⚠️ Data & Privacy

Before publishing the repository publicly, verify that the PBIX file and any underlying dataset do not contain confidential, personal, proprietary, or otherwise restricted information.

## 👤 Author

**Sunil Nayak**

---

If you find this project useful, feel free to ⭐ the repository.
