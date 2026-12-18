# Ingredient Specification Checker

English | [Bahasa Indonesia](README.id.md)

A tool for checking incoming food ingredients against their specification, and for comparing the supplier's certificate (COA) with the lab result.

**Tools:** Excel (Power Query, PivotTable), Power BI (DAX)  
**Data:** USDA FoodData Central (real), Codex Alimentarius limits (real), 266 ingredient lots (simulated)

![Lot Decisions](images/lot-decisions.png)

## Problem

A lab, a supplier and a standard can all report protein for the same ingredient and still give three different numbers. The lab may report the product as it is, the supplier may leave the water out, and the standard may require a third basis. If nobody converts the values first, good lots are rejected and real problems are harder to see.

This project answers three questions:

1. Does the lot meet the limit, on the basis the standard asks for?
2. Does the supplier's certificate agree with the lab?
3. Which supplier should be contacted first, and about what?

## Main finding (real data)

Using USDA average values, **3 of the 7 ingredients with a protein limit would be rejected by mistake** if the basis is ignored. All three pass once the value is converted.

| Ingredient | Protein as-is (%) | Required basis | Protein on required basis (%) | Codex minimum (%) |
|---|---|---|---|---|
| Soy protein isolate | 88.32 | Dry basis | 92.95 | 90 |
| Soy protein concentrate | 63.63 | Dry basis | 67.55 | 65 |
| Whole milk powder | 26.32 | Milk solids-not-fat | 37.16 | 34 |

## What the dashboard shows (simulated lots)

Real lot results and certificates are confidential, so the lots are simulated. Three supplier problems were built in to test whether the tool finds them and points to the right action.

| Supplier | What the tool shows | Action |
|---|---|---|
| D, soy isolate and concentrate | Certificate protein is 3.8 to 4.7 points above the lab, because it is on a dry basis. All 28 lots meet the limit. | Ask the supplier to state the basis on the certificate. No reason to reject. |
| C, sweet whey powder | Moisture rises to 6.07% (limit 5%), while the certificate stays near 3.2% from mid-April. | Hold new lots, ask for a test result per lot and a check of the drying step. |
| F, skimmed milk powder | Solubility index averages 0.94 ml (limit 1.0), and 3 of 14 lots are above it. | Ask for a corrective action and test every lot until it improves. |

Of 266 lots, 219 are accepted, 41 need review and 6 are rejected. Follow-ups stay at 7 to 9 lots a month, and 28 of the 47 come from Supplier D's reporting basis.

![Causes](images/causes.png)

## How a lot is decided

| Check | Result |
|---|---|
| Any value outside the limit | **Reject** |
| A value inside the limit but close to it | **Review** |
| Certificate and lab differ by more than the tolerance | **Review** |
| None of the above | **Accept** |

Values are converted before they are compared with the limit:

- **Dry basis** = value / (100 - moisture) x 100
- **Milk solids-not-fat** = value / (100 - moisture - fat) x 100

If the certificate does not match the lab as-is but does match it on the required basis, the tool reports a basis mismatch instead of a wrong certificate.

## Files

| Path | Content |
|---|---|
| `ingredient-spec-checker.xlsx` | Checker form, 32 limits for 11 ingredients, lab results, lot decisions and a pivot by supplier |
| `ingredient-dashboard.pbix` | Two-page Power BI dashboard |

To check a lot, open the workbook, go to the **Checker** sheet and fill in the yellow cells. Limits, review margins and tolerances can be changed in **Specifications**.

USDA values are loaded from the raw CSV files with Power Query (sheet **USDA_Data**). The CSV files are not in this repo. To refresh them, download SR Legacy (CSV, April 2018) from FoodData Central and change the folder path in the query (Data > Queries & Connections > USDA_Data > Edit > Advanced Editor).

To refresh the dashboard, set the `FilePath` parameter to the location of the workbook (Transform data > Edit parameters).

## Assumptions and limitations

- **Simulated lots:** values vary around the USDA average with an assumed spread. Suppliers A to F are fictional. The counts above show how the tool works and say nothing about real suppliers.
- **Own averages:** for butter, anhydrous milkfat, sugar moisture, whole milk powder fat, pH and solubility index, I set the starting value myself, because the USDA value was missing or too close to the limit.
- **Review margins and tolerances** are assumptions. A real team would base them on the uncertainty of the lab method.
- **Milk and whey powders:** Codex leaves out the crystal water of lactose. The tool uses moisture as entered.
- **Scope:** composition, pH and solubility only. Microbiology, contaminants and allergens are not covered. Check current national rules before using a limit for a real decision.

## Sources

- [USDA FoodData Central](https://fdc.nal.usda.gov/download-datasets), SR Legacy, April 2018, public domain
- [Codex Alimentarius](https://www.fao.org/fao-who-codexalimentarius/), standards CXS 105, 175, 207, 212, 279, 280 and 289

## Author

Reza Luthfi Akbar, [rezaluthfi.space](https://rezaluthfi.space)
