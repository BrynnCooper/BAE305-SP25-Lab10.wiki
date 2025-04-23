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

**Part 1 - Map it**

1. First, we downloaded the file named station.csv from the canvas assignment. We also opened the file using excel to examine it, taking note of the type of information provided in the database. 

2. Next, we chose to use Chat GPT plus to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. The prompt we used is shown in the results section. 

3. Next, we used Chat GPT plus to to create a map that pinpoints the location of every station in the database. The map is shown in  the results section. 

**Part 2 - What's Normal**

1. First, we downloaded the file named narrowresult.csv from the Canvas assignment. We also opened the file using excel to examine it, taking note of the type of information provided in the database. 

2. Next, we used Chat GPT plus to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. 

3. Next, we asked Chat GPT plus to modify the code you can ask for two characteristics at the same time. 

**Part 3 - Streamlit**

1. We first went to streamlit.io and signed in, connecting our GitHub account to the website.

2. Within GitHub, we created a new public repository to store the app code. We then added an empty file to the main branch called streamlit_app.py and committed the changes. 

3. Back into the Streamlit portal, we clicked "Create app" and selected to deploy a public app from Github. We then named our app, and selected the main file path. Next, we renamed the URL and deployed it.

4. Next, we wanted to create an app in Streamlit with the code incorporated. To do this, we asked Chat GPT. The prompt and provided code is in the results section. 



# Results

**Part 1 - Map it**

1. The prompt we used to sort the data is shown below: 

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

3. Next, we used Chat GPT plus to create a map that pinpoints the location of every station in the database. The prompt used is shown below. Furthermore, the code and produced map is shown below.

|Goal|Generate a map that shows the location of every station|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| Hello, Chat GPT! Please to generate a Python function that accesses the attached file, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition.|

The code we retrieved from Chat GPT is shown below:

```c++
import pandas as pd
import folium

# Load the CSV file
file_path = "station.csv"  # Replace with your file path
df = pd.read_csv(file_path)

# Filter out rows with missing coordinates
df_filtered = df.dropna(subset=["LatitudeMeasure", "LongitudeMeasure"])

# Create a map centered at the average latitude and longitude
map_center = [df_filtered["LatitudeMeasure"].mean(), df_filtered["LongitudeMeasure"].mean()]
station_map = folium.Map(location=map_center, zoom_start=7)

# Add a marker for each station
for _, row in df_filtered.iterrows():
    folium.Marker(
        location=[row["LatitudeMeasure"], row["LongitudeMeasure"]],
        popup=f"{row['MonitoringLocationName']} ({row['MonitoringLocationIdentifier']})",
        tooltip=row["MonitoringLocationName"]
    ).add_to(station_map)

# Save the map to an HTML file
station_map.save("water_quality_stations_map.html")
```

![image](https://github.com/user-attachments/assets/fdec026c-4211-4f72-9336-de8139012be8)

_Figure 1: Water Quality Stations Map_

**Part 2- What's Normal**

1. The prompt we used to sort the narrow results file is shown below: 

|Goal|Generate a function to access narrowresult.csv to get information about water quality sites and display its findings.|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| Next, can you analyze the attached file by generating a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.|

The code we retrieved from Chat GPT is shown below:

```c++
def plot_characteristic_over_time(file_path, characteristic):
    import pandas as pd
    import matplotlib.pyplot as plt

    # Load the dataset
    df = pd.read_csv(file_path)

    # Filter by the desired characteristic (case-insensitive)
    df_filtered = df[df['CharacteristicName'].str.lower() == characteristic.lower()]

    # Convert date column to datetime
    df_filtered['ActivityStartDate'] = pd.to_datetime(df_filtered['ActivityStartDate'])

    # Start the plot
    plt.figure(figsize=(14, 7))

    # Plot each site's data as a separate line
    for site, group in df_filtered.groupby('MonitoringLocationIdentifier'):
        plt.plot(group['ActivityStartDate'], group['ResultMeasureValue'], label=site)

    # Customize the plot
    plt.title(f"{characteristic} Measurements Over Time")
    plt.xlabel("Date")
    plt.ylabel("Measured Value")
    plt.legend(title="Site", bbox_to_anchor=(1.05, 1), loc='upper left')
    plt.grid(True)
    plt.tight_layout()
    plt.show()

plot_characteristic_over_time("narrowresult.csv", "Dissolved Oxygen")
```

3. Next, we used Chat GPT plus to modify the code so that we could ask for two characteristics at the same time. The prompt used is shown below.

|Goal|Modify the code so that we can ask for two characteristics at the same time|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| Next, can you modify the code for the NarrowResult spreadsheet such that you can ask for two characteristics at the same time.|

The code we retrieved from Chat GPT is shown below:

```c++
import pandas as pd
import matplotlib.pyplot as plt

def plot_two_characteristics(file_path, char1, char2):
    # Load the data
    df = pd.read_csv(file_path)

    # Filter for the two desired characteristics
    df_filtered = df[df['CharacteristicName'].str.lower().isin([char1.lower(), char2.lower()])]

    # Convert dates
    df_filtered['ActivityStartDate'] = pd.to_datetime(df_filtered['ActivityStartDate'])

    # Set up the plot
    plt.figure(figsize=(14, 7))

    # Group by both characteristic and site
    for (char_name, site), group in df_filtered.groupby(['CharacteristicName', 'MonitoringLocationIdentifier']):
        plt.plot(group['ActivityStartDate'], group['ResultMeasureValue'],
                 label=f"{site} - {char_name}")

    # Customize the plot
    plt.title(f"{char1} and {char2} Measurements Over Time")
    plt.xlabel("Date")
    plt.ylabel("Measured Value")
    plt.legend(title="Site - Characteristic", bbox_to_anchor=(1.05, 1), loc='upper left')
    plt.tight_layout()
    plt.grid(True)
    plt.show()
```

4. However, when we submitted this code, the trend was not in chronological order. Therefore, we submitted another prompt to Chat GPT to fix this. The prompt is shown below.

|Goal|Modify the code so that the water quality results can be plotted in chronological order|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| It is not in chronological order like a trend should be. How should I fix the code to account for this|

The code and graph we retrieved from Chat GPT is shown below:

```c++
def plot_characteristic_over_time(file_path, characteristic):
    import pandas as pd
    import matplotlib.pyplot as plt

    # Load the dataset
    df = pd.read_csv(file_path)

    # Filter by the desired characteristic (case-insensitive)
    df_filtered = df[df['CharacteristicName'].str.lower() == characteristic.lower()]

    # Convert date column to datetime
    df_filtered['ActivityStartDate'] = pd.to_datetime(df_filtered['ActivityStartDate'])

    # Start the plot
    plt.figure(figsize=(14, 7))

    # Plot each site's data as a separate line
    for site, group in df_filtered.groupby('MonitoringLocationIdentifier'):
        plt.plot(group['ActivityStartDate'], group['ResultMeasureValue'], label=site)

    # Customize the plot
    plt.title(f"{characteristic} Measurements Over Time")
    plt.xlabel("Date")
    plt.ylabel("Measured Value")
    plt.legend(title="Site", bbox_to_anchor=(1.05, 1), loc='upper left')
    plt.grid(True)
    plt.tight_layout()
    plt.show()

plot_characteristic_over_time("narrowresult.csv", "Dissolved Oxygen")
```

![image](https://github.com/user-attachments/assets/2ceb67d2-1323-4e6f-8dcb-d0ac8e30bf76)

_Figure 2: Phosphorus and Ammonia Measurements Over Time Graph_

**Part 3 - Streamlit**


4. Next, we wanted to create an app in Streamlit with the code incorporated. To do this, we asked Chat GPT. The prompt and provided code is given below.

|Goal|Create an app for streamlit to incorporate code|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt| Please develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2, to search for a contaminant in the databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown.|

5. However, when we did this, no app was developed, and an error message was given. To solve this, we put the error code into Chat GPT. The prompt is given below:

|Goal|Solve an error to make an app|
|-----|-----|
|Model|Chat GPT based on GPT-4-Turbo|
|Prompt|This is the error that it gave me when I ran it: @ElizabethFrericks ➜ /workspaces/Lab10AppCode (main) $ /usr/local/bin/python /workspaces/Lab10AppCode/streamlit_app.py Traceback (most recent call last): File "/workspaces/Lab10AppCode/streamlit_app.py", line 5, in <module> from streamlit_folium import st_folium ModuleNotFoundError: No module named 'streamlit_folium' @ElizabethFrericks ➜ /workspaces/Lab10AppCode (main) $

https://anaconda.cloud/share/notebooks/b64aba57-d9dc-491e-8e25-c58f61c1eb9f/overview

The code that it gave us is below:

```c++
import streamlit as st
import pandas as pd
import folium
from folium.plugins import MarkerCluster
from streamlit_folium import st_folium
import matplotlib.pyplot as plt

st.set_page_config(layout="wide")

st.title("Water Quality Analysis Dashboard")

# File uploaders
st.sidebar.header("Upload Data Files")
station_file = st.sidebar.file_uploader("Upload Station Data (CSV)", type=["csv"])
result_file = st.sidebar.file_uploader("Upload Water Quality Results (CSV)", type=["csv"])

if station_file and result_file:
    # Load files
    station_df = pd.read_csv(station_file)
    result_df = pd.read_csv(result_file)

    # Filter out invalid values
    result_df = result_df[result_df['CharacteristicName'].apply(lambda x: isinstance(x, str))]

    # Convert columns
    result_df['ActivityStartDate'] = pd.to_datetime(result_df['ActivityStartDate'], errors='coerce')
    result_df['ResultMeasureValue'] = pd.to_numeric(result_df['ResultMeasureValue'], errors='coerce')
    result_df = result_df.dropna(subset=['ActivityStartDate', 'ResultMeasureValue'])

    # Select contaminant
    st.sidebar.header("Filter Options")
    contaminants = sorted(result_df['CharacteristicName'].dropna().unique())
    selected_contaminant = st.sidebar.selectbox("Select a Contaminant", contaminants)

    # Filter for selected contaminant
    filtered_df = result_df[result_df['CharacteristicName'] == selected_contaminant]

    # Date range selector
    min_date = filtered_df['ActivityStartDate'].min()
    max_date = filtered_df['ActivityStartDate'].max()
    date_range = st.sidebar.date_input("Select Date Range", [min_date, max_date], min_value=min_date, max_value=max_date)

    # Value range selector
    min_value = float(filtered_df['ResultMeasureValue'].min())
    max_value = float(filtered_df['ResultMeasureValue'].max())
    value_range = st.sidebar.slider("Select Value Range", min_value, max_value, (min_value, max_value))

    # Apply all filters
    filtered_df = filtered_df[(filtered_df['ActivityStartDate'] >= pd.to_datetime(date_range[0])) &
                               (filtered_df['ActivityStartDate'] <= pd.to_datetime(date_range[1])) &
                               (filtered_df['ResultMeasureValue'] >= value_range[0]) &
                               (filtered_df['ResultMeasureValue'] <= value_range[1])]

    # Merge with station data
    merged_df = pd.merge(filtered_df, station_df, on='MonitoringLocationIdentifier', how='inner')
    merged_df = merged_df.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])

    # Map section
    st.subheader("Station Locations")
    if not merged_df.empty:
        m = folium.Map(location=[merged_df['LatitudeMeasure'].mean(), merged_df['LongitudeMeasure'].mean()], zoom_start=7)
        marker_cluster = MarkerCluster().add_to(m)
        for _, row in merged_df.iterrows():
            folium.Marker(
                location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
                popup=f"{row['MonitoringLocationName']}<br>{selected_contaminant}: {row['ResultMeasureValue']}",
                tooltip=row['MonitoringLocationName']
            ).add_to(marker_cluster)
        st_data = st_folium(m, width=1200)
    else:
        st.warning("No data matches your filters.")

    # Trend section
    st.subheader("Contaminant Trend Over Time")
    if not merged_df.empty:
        fig, ax = plt.subplots(figsize=(12, 6))
        for site, group in merged_df.groupby('MonitoringLocationIdentifier'):
            group = group.sort_values('ActivityStartDate')
            ax.plot(group['ActivityStartDate'], group['ResultMeasureValue'], label=site)
        ax.set_title(f"{selected_contaminant} Levels Over Time")
        ax.set_xlabel("Date")
        ax.set_ylabel("Measured Value")
        ax.legend(title="Station", bbox_to_anchor=(1.05, 1), loc='upper left')
        ax.grid(True)
        st.pyplot(fig)
else:
    st.info("Please upload both data files to begin.")
```
These are the websites that were given in the output of the code on GitHub: 
https://legendary-space-goldfish-975x7ggj7rgg29v6-8501.app.github.dev/

* Local URL: http://localhost:8502
* Network URL: http://10.0.1.188:8502
* External URL: http://20.42.11.19:8502

A picture of the app before the files are uploaded is shown below: 

![image](https://github.com/user-attachments/assets/8d379e1f-e4ee-4bad-b547-50576ec445f2)

_Figure 3: Streamlit App_

The links to the GitHub repository where we developed our Streamlit app is below: 

* Codespace: https://legendary-space-goldfish-975x7ggj7rgg29v6.github.dev/
* Repository: https://github.com/ElizabethFrericks/Lab10AppCode


# Discussion

In this lab, we learned that AI programs can be a great resource to use when accessing spreadsheets of information and organizing them for the user. Deliverables such as scatterplots, maps, and apps can be developed from AI. However, we also learned that it takes a lot of patience and debugging to get these correct, and ambitious goals have to be simplified. The codes in the Results section also taught us how to use Streamlit as a resource. For example, the first three lines of code of Part 3: Step 5 are important as they import three common Python libraries for web application development.

```c++
import streamlit as st
import pandas as pd
import folium
```

# Conclusion

In summary, we used Chat GPT to develop a code to access two Python libraries to get information about water quality. With this information from both station.csv and narrowresult.csv, we had Chat GPT display a map, create a scatterplot graph, and create an app in Streamlit.
