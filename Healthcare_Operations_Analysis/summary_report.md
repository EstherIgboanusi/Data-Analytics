# Healthcare Operations & Billing Intelligence: Verified Summary

## Dataset and cleaning
The 10,000-row, 15-column dataset has no missing values, exact duplicates or negative billing values. The reviewed analysis retains 10,000 rows and engineers nine columns.

## Key findings
- Asthma: 1,708 records, the most of the six medical conditions. Cancer: 1,703.
- Urgent average billing: 25,960.83; elective: 25,891.83; emergency: 24,708.51.
- Cigna has the highest total insurer billing: 52,340,171.59 (billing units; currency unspecified).
- Age 66+: 2,934 records, the most of the age bands.
- Age 0–18: highest average billing, 26,579.23, and average stay, 15.77 days, based on 164 records.
- October: 883 records; February: 778. Calendar months pool all years.
- Asthma: 623 abnormal test results. Raw counts should be compared with within-condition rates.

## Recommendations
1. Use condition-level demand and billing together for service planning.
2. Review both average and median billing by admission type.
3. Monitor length of stay by condition and admission type.
4. Track inconclusive-test rates, not just counts.
5. Standardise hospital names and interpret small hospital groups cautiously.
6. Review insurer totals and averages separately.

## Limitations
These are synthetic-record descriptive findings. They do not establish causation, unique-patient counts, or currency. The unavailable larger dataset is excluded. Public sharing of the CSV should occur only after confirming its provenance and permission.
