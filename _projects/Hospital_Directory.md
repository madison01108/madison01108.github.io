---
layout: post
title: "Hospital Directory"
name: "Beyond Hospitals: Mapping Illinois' Healthcare Landscape"
description: "An interactive exploration of hospitals, surgical treatment centers, and freestanding emergency centers across Illinois."
image: /assets/pngs/hospital_preview.png
tools: [Python, Altair, vega-lite]
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---
# Beyond Hospitals: Mapping Illinois' Healthcare Landscape

**By Madison Lee and Vanessa Chang**

## Understanding Illinois' Healthcare Landscape

Out of the datasets we looked into from the Illinois Department of Public Health (IDPH), the Hospital Directory dataset stood out the most to us. We wanted to explore the distribution of hospitals throughout the state of Illinois and better understand how healthcare facilities are distributed across urban and rural communities.

Some of the questions we wanted to answer with this dataset were:

- Which counties have the highest number of hospitals?
- Which hospital types are the most and least common?
- What does the distribution of hospital types across Illinois look like?
- What other medical facilities are available in addition to traditional hospitals?

Upon analyzing the hospital dataset, we found that Cook County had the highest number of hospitals in Illinois. This concentration may be related to the large population of Chicago and its surrounding metropolitan area.

## 1. Exploring Hospital Facilities Across Illinois

The interactive map below displays the geographic distribution of hospital facilities across Illinois. Each point represents a hospital facility, and different colors represent different hospital types.

**How to interact:** Click a hospital type in the legend to filter the facilities displayed on the map. Hover over individual points to view the hospital's name, facility type, county, city, and ZIP code. Clear the selection to display all hospital types again.

<vegachart schema-url="{{ site.baseurl }}/assets/json/hospitals.json" style="width: 100%"></vegachart>

*Figure 1. Original interactive visualization created by Madison Lee and Vanessa Chang using the IDPH Hospital Directory and Vega Datasets.*

Across the entire dataset, General Hospitals were the most common hospital type, while Pediatric Hospitals were the least common. However, this pattern did not hold for every county. Some counties had a different distribution of hospital types, particularly those with fewer specialized medical facilities.

General Hospitals and Critical Access Hospitals are distributed throughout Illinois, while more specialized hospital types appear to be concentrated in Chicago and other urban areas. This geographic pattern motivated us to investigate what other medical facilities are available to residents in communities with fewer hospitals.

We selected a geographic point map because it allows readers to explore spatial patterns in hospital distribution. A categorical color scheme distinguishes hospital types because these categories do not have a natural numerical order.

Hospital locations are approximated using ZIP code coordinates rather than exact street addresses. As a result, hospitals located within the same ZIP code may overlap on the map.

## 2. Beyond Hospitals: Ambulatory Surgical Treatment Centers

We found two additional datasets that we believed would add context to the hospital dataset: the Ambulatory Surgical Treatment Center Directory and the Free-Standing Emergency Center Directory.

Ambulatory surgical treatment centers provide another setting for patients to receive surgical care. These facilities generally offer procedures that do not require an overnight hospital stay, providing an alternative to receiving certain surgical treatments at traditional hospitals.

The following visualization displays the 15 Illinois counties with the highest numbers of ambulatory surgical treatment centers.

<vegachart schema-url="{{ site.baseurl }}/assets/json/ambulatory_centers.json" style="width: 100%"></vegachart>

*Figure 2. Original contextual visualization created by Madison Lee and Vanessa Chang using the IDPH Ambulatory Surgical Treatment Center Directory.*

The ambulatory surgical treatment center dataset showcases similar geographic patterns to the hospital dataset. Cook County and DuPage County have the highest numbers of ambulatory surgical treatment centers, with Lake County having the third-highest number. All three counties are located within the Chicago metropolitan area.

We selected a horizontal bar chart because it allows readers to easily compare facility counts across counties. The length of each bar represents the number of surgical treatment centers. Readers can also hover over individual bars to view the corresponding county and facility count.

This visualization provides additional context to our hospital analysis by demonstrating how surgical treatment facilities are also concentrated in more populated areas of Illinois.

## 3. Emergency Care Outside Traditional Hospitals

The Free-Standing Emergency Center Directory provides information about another type of healthcare facility available to Illinois residents. Freestanding emergency centers provide emergency medical services outside traditional hospital facilities.

These centers represent an additional setting for emergency care and provide further context when examining the geographic distribution of healthcare infrastructure across Illinois.

<vegachart schema-url="{{ site.baseurl }}/assets/json/emergency_centers.json" style="width: 100%"></vegachart>

*Figure 3. Original contextual visualization created by Madison Lee and Vanessa Chang using the IDPH Free-Standing Emergency Center Directory.*

The dataset contains five freestanding emergency centers across four Illinois counties: Will, Kendall, Lake, and La Salle. Will County contains two facilities, while Kendall, Lake, and La Salle counties each contain one facility.

Similar to the hospital and ambulatory surgical treatment center datasets, the freestanding emergency center dataset shows a concentration of facilities in northern and northeastern Illinois.

A horizontal bar chart was selected to make comparisons between counties straightforward. Readers can hover over each bar to view the exact number of facilities in that county.

However, this dataset does not include emergency departments located within traditional hospitals. Therefore, a county without a freestanding emergency center does not necessarily lack emergency medical services.

## 4. What Does This Tell Us About Healthcare in Illinois?

Through our analysis of the three datasets, we found that hospitals, ambulatory surgical treatment centers, and freestanding emergency centers are concentrated in and around more populated areas of Illinois, particularly the Chicago metropolitan area.

General Hospitals and Critical Access Hospitals appear to have a broader geographic distribution across the state, while specialized hospitals and other medical facilities tend to be more geographically concentrated.

Examining these three datasets together provides a more comprehensive understanding of Illinois' healthcare infrastructure than examining hospitals alone. Different types of healthcare facilities serve different purposes, making it important to consider multiple facility categories when exploring the availability of medical services.

However, there are limitations to our analysis. The number of healthcare facilities in a county does not necessarily reflect the accessibility or quality of healthcare available to its residents. Population size, transportation availability, travel distance, facility capacity, insurance coverage, and the types of services offered may also influence healthcare accessibility.

Future research could incorporate population and transportation datasets to examine whether the geographic distribution of healthcare facilities adequately meets the needs of Illinois residents.

## Data Sources and Visualization Credits

All three visualizations presented in this project were originally created by Madison Lee and Vanessa Chang using Python, Pandas, and Altair.

### Primary Dataset

- Illinois Department of Public Health (IDPH). Hospital Directory.
  [View Dataset](https://github.com/madison01108/madison01108.github.io/blob/main/IDPH_Hospital_Directory.csv)

### Contextual Datasets

- Illinois Department of Public Health (IDPH). Ambulatory Surgical Treatment Center Directory.
  [View Dataset](https://github.com/madison01108/madison01108.github.io/blob/main/IDPH_Ambulatory_Surgical_Treatment_Center_Directory.csv)

- Illinois Department of Public Health (IDPH). Free-Standing Emergency Center Directory.
  [View Dataset](https://github.com/madison01108/madison01108.github.io/blob/main/IDPH_Free_Standing_Emergency_Center_Directory.csv)

### Additional Geographic Data

- Vega Datasets. United States geographic boundaries (us-10m).
  [View Geographic Dataset](https://github.com/vega/vega-datasets/blob/main/data/us-10m.json)

- Vega Datasets. United States ZIP code coordinates.
  [View ZIP Code Dataset](https://github.com/vega/vega-datasets/blob/main/data/zipcodes.csv)

### Original Data Provider

- [Illinois Department of Public Health](https://dph.illinois.gov/)

### Visualization Code Link

The complete Python code used to prepare the datasets and create the central and both contextual visualizations is available in our original analysis notebook.

- [View Original Python Analysis and Visualization Code](https://github.com/madison01108/madison01108.github.io/blob/main/python_notebooks/hospital_analysis.ipynb)

## The Data and Methods

<div class="left">
{% include elements/button.html link="https://github.com/madison01108/madison01108.github.io/blob/main/IDPH_Hospital_Directory.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/madison01108/madison01108.github.io/blob/main/python_notebooks/hospital_analysis.ipynb" text="The Analysis" %}
</div>
