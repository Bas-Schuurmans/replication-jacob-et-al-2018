# Replication-jacob-et-al-2018
Replication study of the first part of the Jacob et al. (2018) paper on the Dutch VAT increase for the Research Seminar by prof. Aschauer in WS2627.

# Step 1: Data Collection 
This part needs to be done by hand as the paper uses Orbis data that I cannot extract with an AI. 

**Characteristics**
+ Period: 2009-2022
+ Unconsolidated firm data
+ Country: The Netherlands

**Required Variables**
+ Fixed assets
+ Years
+ ZIP code
+ 2 digit SIC code
+ Cash
+ Total assets
+ Profit before tax
+ Sales
+ Total debt
+ Depreciation

# Step 2: Data Cleaning
This part will be the first part for which I will use AI assistance by asking AI to provide me with a code to clean the data.
At first I will have to define the variable names and what they mean. Then I will give AI some tasks to provide code for. This will focus on cutting out for missing and negative data.
As a governance step I will observe whether the total remaining observations will be similar as in the paper by Jacob et al.
This similarity is a hard required that would point to critical divergence if it does not exist. 

**AI prompts run 1**

I have a Stata panel dataset with one observation per firm-year.

Variables:

FixAssets
Years 
PostCode
SicCode
Cash
TotalAssets
ProfitBTax
Sales
TotalDebt
Depr
FirmID 

Please provide Stata code that:

Keeps only observations with Years between 2009 and 2015 (inclusive).

Drops firm-year observations where any of the following variables are missing:

FixAssets
ProfitBTax
Cash
TotalDebt
TotalAssets

Drops firm-year observations where any of the following variables are negative:

TotalAssets
Depr
FixAssets
Sales

After applying the above filters, drops firms that have fewer than 4 remaining years of observations.

Include comments explaining each step of the code.


**AI prompts run 2**

I have a Stata panel dataset with one observation per firm-year. Additionally I provide you with a pdf of the paper for which I am replicating Table 3. The Stata code will serve for this replication

Variables:

FixAssets
Years 
PostCode
SicCode
Cash
TotalAssets
ProfitBTax
Sales
TotalDebt
Depr
FirmID 

Please provide Stata code that:

Keeps only observations with Years between 2009 and 2015 (inclusive).

Drops firm-year observations where any of the following variables are missing:

FixAssets
ProfitBTax
Cash
TotalDebt
TotalAssets

Drops firm-year observations where any of the following variables are negative:

TotalAssets
Depr
FixAssets
Sales

After applying the above filters, drops firms that have fewer than 4 remaining years of observations.

Include comments explaining each step of the code.
