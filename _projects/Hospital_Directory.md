---
layout: post
title: "Hospital Directory"
name: "Beyond Hospitals: Mapping Illinois' Healthcare Landscape"
description: "An interactive exploration of hospitals, surgical treatment centers, and freestanding emergency centers across Illinois."
tools: [Python, Altair, vega-lite]
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---
# Beyond Hospitals: Mapping Illinois' Healthcare Landscape

**By Madison Lee and Vanessa Chang**

<vegachart schema-url="{{ site.baseurl }}/assets/json/hospitals.json" style="width: 100%"></vegachart>

<vegachart schema-url="{{ site.baseurl }}/assets/json/ambulatory_centers.json" style="width: 100%"></vegachart>

<vegachart schema-url="{{ site.baseurl }}/assets/json/emergency_centers.json" style="width: 100%"></vegachart>

## The Data & Methods

<div class="left">
{% include elements/button.html link="https://github.com/madison01108/madison01108.github.io/blob/main/IDPH_Hospital_Directory.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/madison01108/madison01108.github.io/blob/main/python_notebooks/healthcare_analysis.ipynb" text="The Analysis" %}
</div>

Out of the datasets we looked into by the Illinois Department of Public Health, the Hospital Directory dataset stood out the most to us. We wanted to see the distribution of hospitals throughout the state of Illinois. Some of the questions we wanted to answer with this dataset were: What counties have the highest number of hospitals? Which hospital type is the most common and the least common? What did the distribution of hospital types in each county look like? Upon our analysis of the hospital dataset, we found that Cook County had, by far, the most amount of hospitals in Illinois most likely due to a majority of the population living in Chicago where Cook County is located. 

In the entirety of the dataset, General Hospitals were most common and Pediatric Hospitals were the least common. However, that pattern did not hold for every county. Some counties had a different distribution of hospital types mainly due to their limited number of more specialized (non General Hospital) hospitals as they are outside of the city. General Hospitals and Critical Access Hospitals are spread out across Illinois, however, the other 3 hospital types are mainly found in Chicago. Since the further you travel from Chicago, the number of hospitals decreases as it becomes more rural, so we wanted to see what other medical facilities are available for residents with a minimal number of hospitals.

We found two additional datasets that we believe would add context to the hospital dataset. The datasets we found are the Ambulatory Surgical Treatment Center Directory dataset and the Free-Standing Emergency Center Directory dataset. The ambulatory dataset displays facilities where more than 50% of the activities performed there are surgical procedures, so it provides data into other facility options for patients to seek same day surgical care. The free-standing dataset provides another location for people to seek medical care if there is not a general hospital near them or the Emergency Department of that hospital is extremely busy and they need immediate care. The ambulatory dataset also showcases similar patterns to the hospital dataset in that Cook County and Du Page County have the most amount of Ambulatory Centers with Lake County having the third highest amount, and all three counties are either located in Chicago or near Chicago. That same pattern reoccurs with the free-standing dataset. The four counties with Free-Standing Centers are located in the surrounding area of Chicago. In our analysis of the three datasets, due to majority of the population living in or near Chicago, we have found that there are more hospitals and medical centers located in those areas compared to more rural areas of Illinois.

</div>