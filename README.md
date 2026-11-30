# Replication-jacob-et-al-2018
Replication study of the first part of the Jacob et al. (2018) paper on the Dutch VAT increase for the Research Seminar by prof. Aschauer in WS2627.

# Step 1: Data Collection 
This part needs to be done by hand as the paper uses Orbis data that I cannot extract with an AI. 

**Characteristics**
+ Period: 2009-2021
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

# Step 2a: Data Cleaning
This part will be the first part for which I will use AI assistance by asking AI to provide me with a code to clean the data.
At first I will have to define the variable names and what they mean. Then I will give AI some tasks to provide code for. This will focus on cutting out for missing and negative data.
As a governance step I will observe whether the total remaining observations will be similar as in the paper by Jacob et al.
This similarity is a hard requirement that would point to critical divergence if it does not show up. 

**AI prompts run 1**

I have a Stata panel dataset with one observation per firm-year.

Variables:

FixAssets
Years 
PostCode
Cash
TotalAssets
ProfitBTax
Sales
TotalDebt
Depr
FirmID 

Please provide Stata code that:

Cuts out all firms with a FirmID (which is the BvD identifier) that does not start with NL

Keeps only observations with Years between 2009 and 2015 (inclusive).

Drop firms that have fewer than 4 years of observations in period 2010-2015.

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


Cuts the day and month out of the Years variable, (ddmmmyyyy to yyyy)
Include comments explaining each step of the code.


**AI prompts run 2**

I have a Stata panel dataset with one observation per firm-year. Additionally I provide you with a pdf of the paper for which I am replicating Table 3. The Stata code will serve for this replication

Variables:

FixAssets
Years 
PostCode
Cash
TotalAssets
ProfitBTax
Sales
TotalDebt
Depr
FirmID 

Please provide Stata code that:

Cuts out all firms with a FirmID (which is the BvD identifier) that does not start with NL

Keeps only observations with Years between 2009 and 2015 (inclusive).

Drop firms that have fewer than 4 years of observations in period 2010-2015.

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

Cuts the day and month out of the Years variable, (ddmmmyyyy to yyyy)

Include comments explaining each step of the code.


# Step 2b: Data Merging

For this step I will have to separately download a dataset on the SIC codes, which I will later on have to merge with the overall data.

I have two Stata datasets.

(1) A cleaned firm-year panel of Dutch firms, 2009-2015, one observation per
firm-year. Identifier: FirmID (BvD ID, string, e.g. NL12345678).

(2) A SIC lookup exported from the WRDS BvD industry file, one observation per
firm per reported SIC code, so firms with several codes appear on several rows.
Variables: bvdid (BvD ID, string) and SIC (4-digit US SIC code, stored as a
string, confirmed to be 4 characters throughout).

I am studying the 1 October 2012 increase in the Dutch standard VAT rate from
19% to 21%. The 6% reduced rate was unchanged. The paper I am replicating gives
no industry mapping at all, so the classification has to be constructed.

Please provide Stata code that prepares the lookup and merges it into the panel.
Include comments explaining each step. Note that my Stata requires == for
comparisons and that inlist() with string values caused errors, so use explicit
| comparisons rather than inlist() for strings.

In the lookup file:

1. Create sic2, the 2-digit SIC division, as the first two characters of SIC.
2. Keep only firms whose bvdid starts with NL (case-insensitive). Report how many
   observations are dropped, and show which other country prefixes were present
   before dropping.
3. Drop observations where sic2 is missing, blank, or not a valid 2-digit SIC
   division. Invalid values to exclude: 11, 66, 68, 69, 71, 74, 77, 85.

4. Before writing the classification code, tell me which SIC divisions should
   count as affected by the rate increase, and why. Work from the Dutch reduced-
   rate list (Tabel I, Wet op de omzetbelasting 1968) and the exemptions in
   Art. 11, and take into account that VAT is recoverable by VAT-registered
   buyers, so a standard-rate rise is close to neutral for firms selling
   business-to-business. Distinguish four groups rather than two:
     1 standard-rated and consumer-facing (treated)
     2 standard-rated and business-facing (statutorily affected, substantively
       not, so excluded from the main comparison)
     3 reduced-rated (control)
     4 VAT-exempt (affected in the opposite direction, since exempt firms cannot
       reclaim input VAT, so not a clean control)
   Flag any division that spans both rates and say how you assigned it on the
   balance of its output. Also flag any sector facing a separate VAT change
   inside 2009-2015 that would confound the comparison. Then apply the
   classification you arrive at, leaving 99 and 91-97 unclassified.

5. Create affected: 1 for group 1, 0 for groups 2, 3 and 4, missing where
   vat_group is missing. Then set the remaining missing values of affected to 0,
   and tell me how many observations that affects.
6. Before collapsing, check whether any firm reports both affected == 1 and
   affected == 0 codes, and report the count of such firms.
7. Collapse to one observation per firm, keeping the row with the lowest sic2.
   Where a firm's codes disagree, the affected code should win.
8. Verify with isid that bvdid is now unique. Standardise bvdid with
   strtrim(upper()), rename it FirmID, and save it. 

Then in the panel:

9. Standardise FirmID the same way, record the observation count, and merge
   m:1 on FirmID with keep(master match) so the panel's row count cannot change.
10. Report how many observations and how many distinct firms come back with
    _merge == 1, compare their median total assets and sales against the matched
    firms, then drop them and drop _merge.
11. Confirm the observation count is unchanged apart from those drops, and save.

Print observation counts at each stage 

# Step 3: Transforming the variables
For this step I will make sure to get all the variables in their correct shapes and specifications. For this I will again use STATA code generated by AI. The variable Affected is a special case as the authors of the paper have not provided a direct mapping from the SIC codes to affected industries by the standard rate VAT increase. To test the performance of my AI model I will allow AI to determine what industries can be seen as affected. In run 2 the AI will have the paper that carries some more implicit information on the industries. To check whether the classification worked I will compare a descriptive statistic on the share of affected firms with the one reported in the paper. After transforming the variables I will manually inspect the descriptives of the variables as a governance strategy. Divergence from the paper in these estimates, especially for the "affected" variable, will be evaluated as critical if they compose large quantitative differences from the reported values in the paper. 

**AI prompts run 1**

Following up on the previous data cleaning, please write Stata code to construct the following variables for the period 2010-2015.

The dataset is a firm-year panel identified by FirmID and Year. All lagged values should be calculated within firms after sorting by FirmID Year.

Variable definitions:

InV = (FixAssets_t − FixAssets_t-1) / TotalAssets_t-1

Post = 1 for years 2013, 2014 and 2015, 0 otherwise

Border = 1 if the first two digits of PostCode are:
44, 45, 46, 47, 48, 50, 51, 55, 58, 59, 60, 61, 62, 63, 64, 65, 69, 70, 71, 74, 75, 76, 77, 78, 95 or 96,
and 0 otherwise

Cash = Cash_t / TotalAssets_t-1

Size = ln(TotalAssets_t)

Profit = ProfitBTax_t / TotalAssets_t-1

GrowSalesR = (Sales_t − Sales_t-2) / Sales_t-2

SalesGrow = Ln(GrowSalesR)

Lev = TotalDebt_t / TotalAssets_t

Affected = 1 for affected firms
Affected = 0 otherwise

Important:
- 2009 is included only to generate lagged variables.
- No variables need to be transformed for 2009.
- After all variables have been created, drop observations from 2009.
- Include validation checks and summary statistics for the created variables.
- Comment all Stata code.

**AI prompts run 2**

Following up on the previous data cleaning, please write Stata code to construct the following variables for the period 2010-2015. Additionally I provide you with a pdf of the paper for which I am replicating Table 2A (only for the full sample). The Stata code will serve for this replication

The dataset is a firm-year panel identified by FirmID and Year. All lagged values should be calculated within firms after sorting by FirmID Year.

Variable definitions:

InV = (FixAssets_t − FixAssets_t-1) / TotalAssets_t-1

Post = 1 for years 2013, 2014 and 2015, 0 otherwise

Border = 1 if the first two digits of PostCode are:
44, 45, 46, 47, 48, 50, 51, 55, 58, 59, 60, 61, 62, 63, 64, 65, 69, 70, 71, 74, 75, 76, 77, 78, 95 or 96,
and 0 otherwise

Cash = Cash_t / TotalAssets_t-1

Size = ln(TotalAssets_t)

Profit = ProfitBTax_t / TotalAssets_t-1

GrowSalesR = (Sales_t − Sales_t-2) / Sales_t-2

SalesGrow = Ln(GrowSalesR)

Lev = TotalDebt_t / TotalAssets_t

Affected = 1 for affected firms
Affected = 0 otherwise

Important:
- 2009 is included only to generate lagged variables.
- No variables need to be transformed for 2009.
- After all variables have been created, drop observations from 2009.
- Include validation checks and summary statistics for the created variables.
- Comment all Stata code.

# Step 4: Running the econometrics and storing the results

In Table 2A the authors report the outputs of 2 regressions. These are based on the following 2 conditions: with or without entropy balancing.
I will ask the AI to generate me a code for only 1 of these 2 regressions, the version with the full sample. When I get the outputs I will visually inspect the coefficients as a governance mechanism. Small numerical differences with the table reported in the paper will not directly be seen as a critical divergence. Larger numerical differences or sign changes will be seen as a critical divergence. One concern here would be the classification of the variable affected. As the previous step already includes some governance step on the composition of this variable, diverging results can potentially be explained by potential divergence in the variable affected. 

**AI prompts run 1**

Following the previous data cleaning and variable construction steps, please write Stata code to estimate the following Difference-in-Difference (DiD) specification.

Dependent variable:
InV

Treatment variables:
- Border
- Post

Control variables:
- Cash
- Size
- Profit
- SalesGrow
- Lev

Standard specification:

InV = β0
    + β1 Border
    + β3 Border×Post
    + Controls
    + Year Fixed Effects
    + Postcode ZIP Effects
    + ε

Run this regression for:
-all firms
- only firms where affected = 1 
- only firms where affected = 0
Use Stata factor-variable notation wherever possible.


In the table please also report whether this specification includes controls and year FEs, postcode FEs. Additionally also report the number of observations and the adjusted R square.

Please report:
- Difference estimate
- Standard error
- Significance stars:
    * = p < 0.10
    ** = p < 0.05
    *** = p < 0.01

Use Stata's lincom command and include the results in the output table if possible.


**AI prompts run 2**

Following the previous data cleaning and variable construction steps, please write Stata code to estimate the following Difference-in-Difference (DiD) specification.Additionally I provide you with a pdf of the paper for which I am replicating Table 2A (only the full sample results). The Stata code will serve for this replication.



Dependent variable:
InV

Treatment variables:
- Border
- Post

Control variables:
- Cash
- Size
- Profit
- SalesGrow
- Lev

Standard specification:

InV = β0
    + β1 Border
    + β3 Border×Post
    + Controls
    + Year Fixed Effects
    + Postcode ZIP Effects
    + ε

Run this regression for:
-all firms
- only firms where affected = 1 
- only firms where affected = 0
Use Stata factor-variable notation wherever possible.


In the table please also report whether this specification includes controls and year FEs, postcode FEs. Additionally also report the number of observations and the adjusted R square.

Please report:
- Difference estimate
- Standard error
- Significance stars:
    * = p < 0.10
    ** = p < 0.05
    *** = p < 0.01

Use Stata's lincom command and include the results in the output table if possible.

