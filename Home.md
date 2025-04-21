# BAE305-SP25-Lab10
Elizabeth’s and Brynns Lab 10 Report
# Laboratory Report for Lab 10 of BAE305 Spring 2024
# Lab 10 – Python and AI
* By: Brynn Cooper and Elizabeth Frericks
* Submitted By: April 23, 2025

# Summary

The goal of this lab is to learn how to develop a software in Python to search for water quality information, clean data, and display the results. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials

* A computer with internet access
* A Python compiler and IDE like Anaconda Cloud

# Assembly Procedures

**Part 1 - Map it**

1. First, we downloaded the file named station.csv from the canvas assignment. We also opened the file using excel to examine it, taking note of the type of information provided in the database. 

2. Next, we chose to use Chat GPT plus to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. The prompt we used is shown below: 

|Goal|Generate a function to accesses station.csv to get information about water quality sites and displays its findings.|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| Hello, Chat GPT! Please to generate a Python function that accesses the attached file, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition.|


The code we retrieved from Chat GPT is shown below: 

```Python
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

|Goal
|Generate a map that shows the location of every station|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| Hello, Chat GPT! Please to generate a Python function that accesses the attached file, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition.|



# Test Equipment

No test equipment needed.

# Test Procedures

This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.

If your lab requires code then this sections should be the one that describes the code. Like this:
```c++
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    
    while (mySerial.available() > 0 && newData == false) {
        rc = mySerial.read();

        if (rc != endMarker) {
            receivedChars[ndx] = rc;
            ndx++;
            if (ndx >= numChars) {
                ndx = numChars - 1;
            }
        }
        else {
            receivedChars[ndx] = '\0'; // terminate the string
            ndx = 0;
            newData = true;
        }
    }
}
```
# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|
|100K|99.89K|Yes|
|21|45|No|
   
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|1|1.05|Yes|
|0.0002|0.032|No|

3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX

# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not whithin the tolerance as shown in table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.
