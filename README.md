# Analyze-loan-approval
The project aims to:  Provide a clear understanding of how applicant demographics and financial metrics affect loan approval likelihood.  Demonstrate intermediate Python data analysis skills, including data cleaning, aggregation, and visualization.  Build a foundation for predictive modeling in future stages of the project.
import pandas as pd 
df = pd.read_excel(r"C:\Users\HP\OneDrive\Documents\loan_data.csv.xlsx")
print(df)
unemployed_count = df["Employment_Status"].value_counts().get("unemployed", 0)

print("Number of unemployed people:", unemployed_count)

import pandas as pd 
df = pd.read_excel(r"C:\Users\HP\OneDrive\Documents\loan_data.csv.xlsx")
print(df)

print(df["Employment_Status"].value_counts())
avg_income_unemployed = df[df["Employment_Status"] == "unemployed"]["Income"].mean()

print("Average income of unemployed people:", avg_income_unemployed)

avg_DTI_Ratio_unemployed = df[df["Employment_Status"] == "unemployed"]["DTI_Ratio"].mean()

print("Average DTI_Ratio of unemployed people:",avg_DTI_Ratio_unemployed )


count = df["Text"].str.contains(
    "I need funds to pay for my daughter's college tuition.",
    case=False,
    na=False
).sum()

print("Number of matching texts:", count)


count = df[
    (df["Text"].str.contains(
        "I need funds to pay for my daughter's college tuition",
        case=False,
        na=False
    )) &
    (df["Employment_Status"] == "unemployed")
].shape[0]

print("Number of unemployed people with this request:", count)


import pandas as pd 
df = pd.read_excel(r"C:\Users\HP\OneDrive\Documents\loan_data.csv.xlsx")
import matplotlib.pyplot as plt
import seaborn as sns
sns.countplot(x="Employment_Status", data=df)
plt.title("Employment Status Distribution")
plt.show()

plt.hist(df["Income"], bins=30, color="skyblue", edgecolor="black")
plt.title("Income Distribution")
plt.xlabel("Income")
plt.ylabel("Frequency")
plt.show()

sns.boxplot(x="Employment_Status", y="Income", data=df)
plt.title("Income by Employment Status")
plt.show()

sns.scatterplot(x="Income", y="DTI_Ratio", hue="Employment_Status", data=df)
plt.title("Income vs DTI Ratio")
plt.show()

corr = df.corr(numeric_only=True)
sns.heatmap(corr, annot=True, cmap="coolwarm")
plt.title("Correlation Heatmap")
plt.show()
