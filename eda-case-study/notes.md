# EDA Case Study Notes (6 Dec 2026)

## What I did
- Followed an EDA case study on the Stack Overflow Developer Survey 2020 and typed all the code myself.
- Explored the data first (shape, info, describe, head, sample) and used the schema file to understand the columns.
- Cleaned it: converted text columns to numbers with `pd.to_numeric(errors='coerce')`, removed invalid ages (below 10 or above 100) and unrealistic work hours (above 140 per week), and replaced multi-answer gender values with NaN.

## What was difficult
- Deciding which values are invalid (for example Age 1 and Age 279) and where to set the limits.
- Remembering that filters like `Age < 10` do not remove NaN rows.

## Next steps
- Repeat the same cleaning on the recent survey without the lecture.
- Continue with the analysis and visualization part.