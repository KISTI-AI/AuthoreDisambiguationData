# Evaluation Dataset for Author Disambiguation

## Overview

This repository provides a manually labeled dataset for evaluating author disambiguation methods across multiple types of research outputs, including academic papers, patents, and research reports.

The dataset consists of bibliographic metadata obtained from ScienceON. Each record represents an individual author or inventor associated with a research output. Manually assigned author identifiers are provided as ground-truth labels for performance evaluation.

## Dataset Summary

| Item | Value |
| --- | ---: |
| Publication period | 2016–2025 |
| Number of author records | 16,110 |
| Number of unique documents | 15,997 |
| Number of unique authors (manually identified) | 5,110 |
| Number of author name groups | 10 |
| Number of attributes | 21 |

The distribution of records by document type is presented below.

| Document type | Author records | Unique documents |
| --- | ---: | ---: |
| Academic paper | 3,442 | 3,416 |
| Patent | 10,885 | 10,837 |
| Research report | 1,783 | 1,744 |
| **Total** | **16,110** | **15,997** |

## Data Dictionary

| Column | Description |
| --- | --- |
| `CN` | Document identifier in ScienceON |
| `AUP` | Author position within the document |
| `AUK` | Author name in Korean |
| `AUE` | Author name in English |
| `AUT` | Author name translated into Korean |
| `PATENT_AUT_ID` | Inventor identifier in patent records |
| `REPORT_AUT_ID` | Author identifier in research report records |
| `ORCID` | ORCID identifier of the author |
| `AFK` | Author affiliation in Korean |
| `AFE` | Author affiliation in English |
| `ORG_ID` | Organization identifier |
| `COAUE` | List of co-author names in English |
| `COAUT` | List of co-author names in translated Korean |
| `TIK` | Document title in Korean |
| `TIE` | Document title in English |
| `DOC_TYPE` | Document type (PAPER, PATENT, or REPORT) |
| `PY` | Publication year |
| `SOK` | Publishing organization name in Korean |
| `SOE` | Publishing organization name in English |
| `SCIENCEON_URL` | URL of the document record in ScienceON |
| `MANUAL_ID` | Manually assigned author identifier (ground-truth label) |

- The combination of `CN` and `AUP` uniquely identifies each record.
- Multiple co-author names are separated by semicolons (`;`).
- Attribute availability varies depending on the document type and the completeness of the original metadata.

## Ground-Truth Labels

The `MANUAL_ID` column contains manually assigned author identifiers. Records sharing the same `MANUAL_ID` are considered to belong to the same individual according to the manual annotations.

The `AUT` column indicates the author name group to which each record belongs.

For performance evaluation, `MANUAL_ID` should be used as a ground-truth label rather than an input feature.

## Privacy Considerations

To protect personal information, the following two attributes from the original dataset have been excluded from the publicly available version.

| Excluded attribute | Description |
| --- | --- |
| `EM` | Author email address |
| `AUT_ADDR` | Inventor address |

The remaining bibliographic metadata and ground-truth labels are provided to support research on author disambiguation.

## Data Format

| Property | Description |
| --- | --- |
| File name | `evaluation_dataset.csv` |
| File format | CSV |
| Character encoding | UTF-8 (without BOM) |
| Field delimiter | Comma (`,`) |
| Co-author name delimiter | Semicolon (`;`) |
| Missing values | Empty fields |
| Header row | Included |

## Usage

The dataset can be loaded using pandas in Python:

```python
import pandas as pd

df = pd.read_csv(
    "evaluation_dataset.csv",
    encoding="utf-8",
    dtype=str
)
```

## Citation

If you use this dataset in your research, please cite the following paper:

```bibtex
@article{author2026,
    title   = {Researcher disambiguation across heterogeneous research outputs: Integrating rule-based evidence and semantic similarity},
    author  = {Jaemin Chung, Hyejin Lee, Jae-Wook Seol},
    journal = {},
    year    = {},
    volume  = {},
    number  = {},
    pages   = {},
    doi     = {}
}
```
