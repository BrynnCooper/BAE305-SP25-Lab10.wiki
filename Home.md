# BAE305-SP25-Lab10
Elizabeth’s and Brynn's Lab 10 Report
# Laboratory Report for Lab 10 of BAE305 Spring 2024
# Lab 10 – Python and AI
* By: Brynn Cooper and Elizabeth Frericks
* Submitted By: April 23, 2025

# Summary

The goal of this lab is to learn how to develop a software in Python to search for water quality information, clean data, and display the results. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials

* A computer with internet access
* A Python compiler and IDE like Anaconda Cloud

# Methods and Tests

Engineering documentation necessary to repeat the project. Should include:
Main goal of the code you have developed
AI Models used during the lab

# Results

**Part 1 - Map it**

1. First, we downloaded the file named station.csv from the canvas assignment. We also opened the file using excel to examine it, taking note of the type of information provided in the database. 

2. Next, we chose to use Chat GPT plus to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. The prompt we used is shown below: 

|Goal|Generate a function to accesses station.csv to get information about water quality sites and displays its findings.|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| Hello, Chat GPT! Please to generate a Python function that accesses the attached file, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition.|


The code we retrieved from Chat GPT is shown below: 

```c++
def get_unique_water_quality_sites(file_path):
    import pandas as pd

    # Load data
    df = pd.read_csv(file_path)

    # Filter rows where location type is water-related
    water_related = df[df['MonitoringLocationTypeName'].str.contains("stream|river|spring|lake|reservoir|ocean|bay", case=False, na=False)]

    # Drop duplicates based on location name and ID
    unique_sites = water_related[['MonitoringLocationIdentifier', 'MonitoringLocationName', 'MonitoringLocationTypeName']].drop_duplicates()

    # Display the results
    print(unique_sites.to_string(index=False))

# Usage
get_unique_water_quality_sites("/mnt/data/station.csv")
```

3. Next, we used Chat GPT plus to create a map that pinpoints the location of every station in the database. The prompt used is shown below. 

|Goal|Generate a map that shows the location of every station|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| Hello, Chat GPT! Please to generate a Python function that accesses the attached file, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition.|


# Discussion
What you can learn from the results obtained.

# Conclusion
Most important things derived/learned from the lab and report (one or two paragraphs).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.
