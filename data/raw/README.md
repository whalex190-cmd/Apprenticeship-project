# Raw data – NHANES 2017–2018

Source: U.S. Centers for Disease Control and Prevention (CDC), National Center for Health Statistics,
National Health and Nutrition Examination Survey (NHANES) 2017–2018 public-use data files.
Downloaded from the CDC NHANES website. Public-use, de-identified data.

| File | NHANES component | Contents |
|---|---|---|
| `DEMO_J.xpt` | Demographics | Age, sex, ethnicity, income, survey weights |
| `VID_J.xpt` | Laboratory | Serum 25-hydroxyvitamin D (nmol/L) |
| `DSQTOT_J.xpt` | Dietary | Dietary supplement use, 30-day totals |
| `BMX_J.xpt` | Examination | Body measures (BMI, weight, height) |

All files join on the participant ID `SEQN`.
Files are SAS transport format (`.xpt`); load with `pandas.read_sas(path, format="xport")`.
These raw files are kept unchanged; all cleaning happens in later steps.
