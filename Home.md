# Welcome to the Orchid<sup>TM</sup> Synthetic Hospital Discharge Data Project Wiki!

For a quick start, see the [README](https://github.com/orchid-initiative/synthetic-database-project/blob/main/README.md) and [Dev Guide](https://github.com/orchid-initiative/synthetic-database-project/blob/main/documentation/DEVELOPER_GUIDE.md).

## Mission Statement

Our project leverages [Synthea<sup>TM</sup>](https://synthetichealth.github.io/synthea/), an open-source tool developed by the MITRE Corporation, to create synthetic hospital discharge data. Synthea<sup>TM</sup> uses research-based models to generate rich medical histories for synthetic patients.  We extract the hospital visits and create datasets that match the format of administrative data available to healthcare organizations. This synthetic data allows students and researchers to explore patient records without privacy concerns and develop analyses for hospitals to run on their own real data. Our goal is to make it easier for hospitals, public health officials, and researchers to collaborate and gain insights from administrative hospital data, while keeping patient information private. 

## Studies

For each study we generate data to support we generally need to generate and compile the data in a custom format with specific goals for the data.  Here are the details for each study, including what the data goals are, and how to run the study:
[How to use Studies](https://github.com/orchid-initiative/synthetic-database-project/wiki/Studies)
* [**LARC**](https://github.com/orchid-initiative/synthetic-database-project/wiki/LARC)

## Program information
Basic run:

```        python3 run_synthea.py```\
Note - this uses default output format of [California PDD](https://hcai.ca.gov/wp-content/uploads/2023/10/PDD_DataDictionary_2022_Final-ADA.pdf)\
Example output using this: [Example PDD Format Output](https://github.com/orchid-initiative/synthetic-database-project/blob/main/csv_HCAIPDD_06-25-2024_1236.csv)

* [**Args**](https://github.com/orchid-initiative/synthetic-database-project/wiki/Args)

* [**Coding and Execution Environment Setup Instructions**](https://github.com/orchid-initiative/synthetic-database-project/wiki/SetupInstructions)

* [**Other Dev Tools**](https://github.com/orchid-initiative/synthetic-database-project/wiki/DevTools)
