# Project Final Report - The Vizzionaries Reborn

## Important Note
- After the submission of our PM2, our repository was accidentally wiped from the Github Classroom. As a result, we were not able to receive detailed feedback until around a week later (as it took the TA's some time to grade ours). We were able to get feedback from Dr. K (thank you for staying late during Lab), but this posed some challenges when making improvements for PM3. We have incorporated the feedback she mentioned to us, but were unable to get the full detailed breakdown rubric in time for us to implement some of these changes.
- Additionally, since our repository was deleted, we have been manually making edits to this file as opposed to making pull requests from the Github repository. We are awaiting a response in regards to our repository and will try to make the necessary changes by the due date.
- (UPDATE ON Nov,28) After consulting with the teaching team, we were instructed to create a new repository and continue the project from there. Fortunately, a local backup preserved most of our latest work. It took some time to figure out the new setup, but we were able to restore the project and continue moving forward.

## Members:
- Blake Taylor 51738490
- Daphne Tian 78295474
- Chriscenci Susanto 17538422
- Xinghao Huang 81848509


### Dataset Description
The Canadian National Fire Database (CNFDB) is a comprehensive collection of forest fire locations and perimeters compiled from Canadian fire management agencies across provinces, territories, and Parks Canada. The database is standardized into a common format for Canada-wide analysis, though it contains only fires that agencies have chosen to report and map. The original dataset includes forest fire records from 1930–2023. Our analysis focuses on a sampled subset (n = 20,000) with observations between 1950 and 2023.

### Intended Audience
Our intended audience is the general Canadian public. These are people who are curious about wildfires in their country or even concerned citizens wanting to understand fire patterns in their region. We expect this project will help Canadians visualize and understand where and when major wildfires have occurred across the country, turning complex national fire data into meaningful and interpretable plots. By presenting this information in an engaging, interactive format, we aim to increase public awareness of Canada’s fire history and patterns. This understanding is particularly relevant given increased public attention to wildfire seasons and their impact on communities, air quality, and ecosystems.

### General Takaways
The data tells a story of transformation in Canada's fire landscape. We are on a downtrend with fewer fires are occurring, but when they do ignite, they're burning with greater intensity across larger areas, with certain causes, such as human and natural, showing a stronger association with these more severe events. These findings reveal the need for fire management strategies that prioritize containment capabilities over frequency-based resource planning. Additionally, some crucial attributes were missing values, highlighting the imporance of proper data collection strategies when dealing with data that has real-world impacts.

| **Attribute Name** | **Attribute Type** | **Data Semantics** | **Cardinality** |
|--------------------|--------------------|--------------------|-----------------|
| **NFDBFIREID** | Nominal | Constructed ID combining province-year-fire_id | 436,564 |
| **SRC_AGENCY** | Nominal | Province/Territory/parks code | 13 (BC, AB, SK, MB, ON, QC, NS, NB, NL, YT, NT, PEI, PC) |
| **NAT_PARK** | Nominal | National park identifier (if applicable) | 48 unique values |
| **FIRE_ID** *(Recurring fire?)* | Ordinal | Constructed ID of year-fire_id. Fire identifier | 329,627 unique values |
| **FIRENAME** | Nominal | Name or location description of fire (if applicable) | 28,913 unique values |
| **YEAR** | Quantitative / Temporal | Calendar year of fire occurrence | 80 unique years [1950–2024] |
| **MONTH** | Quantitative | Month of fire occurrence | 12 [1–12] |
| **DAY** | Quantitative | Day of fire occurrence | ~31 [1–31] |
| **LATITUDE** | Quantitative | Geographic coordinate (North–South) | Continuous [-16.03 – 90.00] |
| **LONGITUDE** | Quantitative | Geographic coordinate (East–West) | Continuous [-180.00 – 180.00] |
| **SIZE_HA** | Quantitative | Fire size in hectares | [0.001–44.5+] |
| **CAUSE** | Nominal | Specific fire cause category <br> 5 unique values [H, H-PB, N, RE, U] <br> H = Human <br> H-PB = Human Prescribed Burn <br> N = Natural <br> RE = Reignition <br> U = Undetermined |  |
| **FIRE_TYPE** | Ordinal / Nominal | Type of fire event (different from severity; if includes severity, then ordinal) <br> 27 unique values [Fire, IFR, PB, 4, 5, Grass, Forest, Other, Wildfire, Mutual Aid, Dump, 99, Type 3, Type 5, Type 4, Type 1, Type 2, Ground, Surface, Crown, Req For Assist, Request for Assist, 1, 2, 3, Prescribed Burn, OFR] |  |
| **RESPONSE** | Nominal / Ordinal? | Response type to fire (might be ordinal as response can escalate in priority) <br> 10 unique values [FUL, MON, MOD, MNP, MDP, No Action, Actioned, Limited Action, SUP, PRO] <br> (Could split into another ordinal column) |  |
| **PROTZONE** | Nominal | Protection zone classification | 37 unique values |
| **PRESCRIBED** *(Filtered version of FIRE_TYPE)* | Ordinal | Whether fire was a prescribed burn <br> 3 unique values [N/A, No, PB] |  |
| **REP_DATE** | Temporal | Date fire was reported (if applicable) | 18,212 unique values |
| **OUT_DATE** | Temporal | Date fire was declared out | 12,393 unique values |
| **ATTK_DATE** | Temporal | Date fire suppression began | 60 unique values |
<br>

## Blake Taylor - Temporal and Size Analysis of Canadian Wildfire's

### View 1: Canadian Wildfire Frequency and Geographic Distribution Explorer (1950-2023)

#### Questions and Low-Level Tasks
- Analytic Question 1: "How have wildfire frequency and spatial distribution patterns evolved across Canada over the past seven decades?"
- Tasks:
    - Characterize Distribution (Temporal): How does fire frequency distribute across years from 1950 to 2023?
    - Characterize Distribution (Seasonal): How does fire count vary across months of the year?
    - Characterize Distribution (Spatial): How are fires geographically distributed across Canadian provinces and territories from 1950 to 2023?
    - Compare: How does fire frequency in different decades compare to each other?
    - Filter: Isolate fires from specific time periods (decades or subset of years) or months to examine subset patterns
    - Correlate: How does the temporal pattern (year/month) correlate with geographic distribution?
    - Find Anomalies: Identify years or months with unusually high or low fire counts
    - Derive (Fire Size by Location): Observe the relationship between fire location and fire size.

The line chart effectively shows temporal trends and anomalies over 70+ years. The bar chart reveals seasonal patterns and supports comparison across months. The map of Canada enables spatial pattern recognition. Coordinated filtering across all three views supports complex multi-attribute exploration. Interactive selections allow users to drill down from overview to specific subsets of the data.

#### The Actual Visualization
![Dashboard 1 Demo](../images/Blake%20Taylor%20Dashboard%20Gif/Dashboard1BT.gif)

*Note: The gif is 53 seconds in total*


#### View Description
- The dashboard consists of three coordinated visualizations arranged in a left panel (stacked vertically) and right panel layout.
- Chart 1 - Line Chart (Top Left):
    - Mark: Line with point marks
    - Channels Exploited:
        - Position (X): Year (1950-2023) - quantitative, high precision for temporal comparison
        - Position (Y): Fire count - quantitative, enables magnitude comparison
        - Opacity: Decade selection state (full opacity for selected decade, reduced for others) - effectiveness for highlighting
        - Color: Steelblue (constant) - categorical identity
- Chart 2 - Bar Chart (Bottom Left):
    - Mark: Bar marks
    - Channels Exploited:
        - Position (X): Month (ordinal, 12 categories) - ordered temporal attribute
        - Position (Y): Fire count - quantitative
        - Opacity: Selection state (full for selected month, 0.5 for unselected)
- Chart 3 - Geographic Map (Right):
    - Marks: Geoshape (provinces) + Circle marks (fire locations)
    - Channels Exploited:
        - Position (X, Y): Longitude/Latitude - spatial position
        - Color (points): Fire size (log scale) with orange sequential scheme - quantitative encoding
        - Color (provinces): Light gray background
        - Stroke: Black boundaries between provinces
        - Size: Constant circle size (15px) for visibility
        - Opacity: 0.6 for points to handle overplotting



#### Interaction and Characteristics
- Decade Filter (Dropdown Selection):
    - Type: Point selection with dropdown binding
    - Scope: Global - affects all three views
    - Feedback: Line chart points change opacity, all views filter data
    - Characteristic: High-level filtering for temporal analysis
- Brush Selection (Line Chart):
    - Type: Interval selection on X-axis
    - Scope: Affects bar chart and map (but not line chart itself)
    - Feedback: Immediate visual filtering. Bar heights and map points along with a view in the line chart for what years you are selecting.
    - Characteristic: Direct manipulation for precise temporal range selection
    - Enables: Drill-down from year-level to month-level patterns
- Month Click (Bar Chart):
    - Type: Point selection on categorical axis
    - Scope: Affects line chart and map
    - Feedback:
        - Selected bar gets full opacity (others 0.5)
        - Line chart filters to show only that month's yearly trend
        - Map shows only fires from selected month
    - Characteristic: Bi-directional interaction. Clicking month filters temporal view above it and vice versa.
    - Enables: Cross-view coordination and seasonal analysis
- Interaction Characteristics:
    - Coordinated Multiple Views: All three views are tightly coupled through shared selections
    - Progressive Disclosure: Users can start with overview (all data) and progressively filter to specific subsets
    - Reversibility: All selections can be cleared/changed
    - Immediate Feedback: Visual responses occur instantaneously
    - Cascading Filters: Multiple filters can be active simultaneously (decade AND brush AND month)

#### Important Note for Dashboard 1
- AI models were used to assist in debugging some parts of the plots. Primarily with the map of Canada, as the method for getting the map following the Altair documentation was not working properly (and very low resolution).
- Additionally, assistance was used to implement some of the bi-directional interactivity (bar chart and line graph)
- The far North of Canada was cut off due to there not being any points from that region. Cutting it off allows us to zoom closer into the central provinces/territories where fires are most prominent. 

#### Critique of Dashboard 1
- Strengths:
    1. Effective Multi-Scale Exploration: Supports analysis from decade-level down to specific month-year combinations
    2. Strong Spatial Context: Canadian map with province boundaries significantly improve geographic interpretation
    3. Coordinated Filtering: The interaction design allows complex queries (e.g., "Show July fires in the 1980s across Canada (and even within province)")
    4. Clear Temporal Trends: Line chart effectively shows 70+ years of data without overwhelming the user
    5. Effective Use of Sample Filtering: The sample filter allows for users to take a closer look into trends, without being overwhelmed by ~20,000 points being plotted. The user is able to change the sample size ranging from n = 10,000 to as low as n = 500.
- Weaknesses:
    1. Overplotting on Map: Dense fire regions (BC, Alberta) show significant overplotting where individual points become indistinguishable. We could add a zoom/pan interaction or aggregation view for dense regions.
       - Edit: I was able to solve this by adding a filter for sample size. Users can now choose to sample as low as n = 500 to see a closer inspection of individual points in hotspot regions.
    3. Line Chart: When month is selected, the line chart is quite messy due to some years having high counts of fires while others have low leading to large spikes/dips in the graph. Perhaps another bar chart is better for this type of view.
    4. Limited Province-Level Analysis: While provinces are visible, there's no way to click a province to filter data. We could add a province selection interaction, but when I was testing this it took over 10+ minutes to load. Perhaps there is an easier way to optimize this.
    5. Bar Chart Scale Changes: When brushing, the Y-axis of the bar chart rescales, which can mislead comparisons. Not only that, but some months have extremely low counts (<5) which makes it difficult for users to click on that bar since it is so small in comparison to other months (May-August)
    6. No Clear "Reset" Mechanism: Users must manually clear each selection by clicking outside on the main graph. We could add a "Reset All Filters" button which solves this.
       - Edit: I have been unable to implement this, I believe this is a limitation of Altair.
- Accessibility Issues:
    1. Our colour scheme of oranges and blue may be challenging for colour-blind users. Perhaps we can add an option to change colours for different colour blind types.

### View 2: Wildfire Size Distribution and Lifecycle Timing Analysis

#### Questions and Low-Level Tasks
- Analytic Question 2: "What is the relationship between fire size, seasonal timing, and fire duration patterns?"
- Tasks:
    - Characterize Distribution (Fire Size): How do fire sizes distribute across months? (mean vs median via boxplot statistics)
    - Compare (Seasonal Size Patterns): How does the median fire size compare between summer months vs. other seasons?
    - Identify Outliers: Which fires are extreme outliers in size for their respective months, pushing the mean higher?
    - Characterize Distribution (Temporal - Report/Out Dates): How do fire report dates and extinguishment dates distribute across months?
    - Correlate (Duration): How does the gap between reported and out dates correlate with month/season?
    - Find Anomalies (Year-Month): Which year-month combinations have unusually high fire activity?
    - Filter (Temporal): Examine specific decades or year-month combinations
    - Cluster (Temporal Patterns): Identify clusters of high fire activity in the heatmap
- Suitability: This view is well-suited for these tasks because:
    - Boxplot effectively shows distribution statistics (median, quartiles, median, outliers)
    - Strip plot reveals inner-box fire patterns when toggled
    - Overlaid area chart directly compares two temporal distributions
    - Heatmap excels at revealing year-month clusters and anomalies
    - Log scale handles extreme fire size range (5+ orders of magnitude)
 
#### The Actual Visualization
![Dashboard 2 Demo](../images/Blake%20Taylor%20Dashboard%20Gif/Dashboard2BT.gif)

*Note: The gif is 56 seconds in total*


#### View 2 Description
- The dashboard consists of three coordinated visualizations in a 2x1 grid layout (two charts on top, heatmap spanning bottom).
- Chart 1 - Fire Size Distribution (Top Left):
    - Toggle between two views:
        - Boxplot View (Default):
            - Mark: Box-and-whisker composite mark
            - Channels:
                - Position (X): Month (ordinal) - 12 categories
                - Position (Y): Fire size in hectares (log scale) - quantitative
                - Color (Box): Orange - categorical identity
                - Color (Median): Red line - highlights central tendency
                - Color (Outliers): Red dots - alerts to extreme values
                - Length (Box): Interquartile range (25th-75th percentile)
                - Length (Whiskers): 1.5*IQR extent
        - Strip Plot View (Toggle On):
            - Mark: Circle marks (individual fires)
            - Channels Exploited:
                - Position (X): Jittered month position. Adds random offset to prevent overplotting
                - Position (Y): Fire size (log scale) - quantitative
                - Color: Firebrick (red) - categorical identity
                - Opacity: 0.5 - manages overplotting for dense regions
                - Size: 15px constant
- Chart 2 - Fire Lifecycle Timing (Top Right):
    - Mark: Area marks (two overlaid)
    - Channels Exploited:
        - Position (X): Month (ordinal)
        - Position (Y): Count of fires - quantitative
        - Area/Color: Two categories - "Reported" (steelblue) and "Declared Out" (orange)
        - Opacity: 0.4 for both - enables seeing overlap regions
        - Stack: None. Areas overlay rather than stack, making it easier for comparison
- Chart 3 - Fire Activity Heatmap (Bottom):
    - Mark: Rectangle marks
    - Channels Exploited:
        - Position (X): Year (1950-2023) - Ordinal
        - Position (Y): Month (ordinal) - 12 categories
        - Color: Sequential orange scheme - fire count (quantitative)
        - Opacity: Bimodal - full (1.0) for selected cells, very low (0.15) for non-selected

#### Interaction and Characteristics
- Interaction Techniques:
    - Strip Plot View Toggle (Checkbox):
        - Type: Parameter-based view switching
        - Control: Checkbox labeled "Show Individual Fires (Strip Plot)"
        - Mechanism: Uses conditional opacity (0 vs 1) to hide/show layers
        - Feedback: Instant transition between boxplot and strip views, allowing for inner-box inspection.
        - Characteristic: Supports both overview (statistical summary) and detail (individual points) exploration
    - Decade Filter (Dropdown):
        - Type: Point selection with dropdown binding
        - Scope: Global - affects all three charts
        - Feedback: All charts filter to show only selected decade
        - Characteristic: Temporal slicing for decade specific analysis
    - Heatmap Selection (Click):
        - Type: Point selection on two fields (YEAR and MONTH)
        - Toggle: Allows multiple cells to be selected
        - Scope: Affects boxplot/strip plot and area chart
        - Feedback:
            - Selected cells maintain full opacity
            - Non-selected cells fade to 0.15 opacity
            - Top charts filter to show only data from selected year-month combinations
        - Characteristic: Enables precise temporal subset exploration
- Interaction Characteristics:
    - Visual Highlighting: Opacity changes provide clear feedback on selection state
    - Multiple Selection Support: Heatmap allows shift+click for multi-cell selection
    - Coordinated Views: All three charts respond to shared filters

#### Important Note for Dashboard 2
- AI models were used to assist in debugging some parts of the plots. In particular, assistance was used to create the strip plot (incorporating jitter) and axis debugging for the bar + strip plot. 
- After filtering for valid fire sizes (SIZE_HA) the total fire count went from 19835 rows to 18075. This means that 1760 fires were excluded from this analysis.
- Some fires reported / out dates were not collected properly. This is out of our control. I decided to keep ALL the fires in this visulization, despite them not having valid reported / out dates. This is important for the reader to understand before mis-interpreting the "Reported vs. Out" area chart. While it may seem like a lot of fires haven't been successfully put out, it may be due to poor data collection. I believe this is still important to visualize, because it demonstrates the need for proper data collection when dealing with data as important as wildfires.

#### Critique of View
- Strengths:
    - Useful Toggle Design: The boxplot/strip plot toggle supports both statistical overview and detailed inspection within the box.
    - Log Scale Handling: Appropriate use of log scale that handles large outliers of fire size within a clear view.
    - Overlaid Areas: Allows direct visual comparison of "Reported" vs "Out" peaks
        - Users can immediately see that "Out" dates lag "Reported" dates.
    - Heatmap Pattern Recognition: The year-month heatmap reveals:
        - Seasonal consistency (May-August consistently darker)
        - Year-over-year trends, allowing the user to see which years had problematic months.
        - Anomalous events (specific year-month spikes)
    - Use of Opacity: The opacity change (1.0 to 0.15) on heatmap selection provides visual feedback for the user so they know which month/year combo they selected.
- Weaknesses:
    - Limited Interactivity (By Design): Due to JavaScript errors with layered selections, the boxplot/strip plot cannot be clicked for month-based filtering
        - Impact: Users cannot click "July" on the boxplot to filter the heatmap
        - Trade-off Justification: Dr. K advised that I include the option to see within the box as a strip plot, I believe this is important as well because it allows the user to understand the density of points within the quartiles.
        - Potential Solution: Another version could have alternative plots (separate charts rather than layers)
    - Strip Plot Overplotting: Even with jitter and opacity, high-density months (July/August) show severe overplotting
        - Quantification: Large amounts of fires in peak months compressed into ~450px width
        - Suggestion: Add sampling toggle for strip plot view
    - Area Chart Interpretation: As mentioned before, some fires reported / out dates were not collected properly. This is out of our control. I decided to keep ALL the fires in this visulization, despite them not having valid reported / out dates. This is important for the reader to understand before mis-interpreting the "Reported vs. Out" area chart. While it may seem like a lot of fires haven't been successfully put out, it may be due to poor data collection. I believe this is still important to visualize, because it demonstrates the need for proper data collection when dealing with data as important as wildfires.
        - Suggestion: Remove this plot entirely, or only take fires that have valid report vs. out dates.
    - Y-Axis Tick Clarity: Log scale ticks (0.0001, 0.001, 0.01, etc.) may confuse users unfamiliar with log scales
        - Suggestion: Add "small/medium/large" buckets / annotations or reference lines for fire size categories
    - Missing Duration Encoding: While the area chart shows reported vs. out dates, it doesn't directly show fire duration
        - Observation: Duration must be mentally computed from the gap between curves
        - Suggestion: Add a third line/area showing average duration by month
    - Heatmap Size: With 78 years, individual cells are very small.
        - Result: Difficult to click specific cells precisely
        - Suggestion: Increase size of heatmap (which may require a larger screen) or add year range slider.
- Accessibility Limitations:
    - Orange sequential scheme may be problematic for colorblind users
    - Log scale may be barrier for general audience <br>

#### Individual Summary:
I focused on temporal and size patterns of Canadian wildfires, examining how fire frequency, size, and duration have evolved from 1950-2023. I did encounter some technical challenges that shaped my final deliverables (particularly regarding the map of Canada and lack of interactivity within it).

The first view successfully addresses temporal exploration through coordinated filtering across a line chart, bar chart, and geographic map. The bi-directional interactions work well for drilling down from decade-level patterns to specific momnth-year combinations. The addition of a sample filter was a crucial improvement, solving the olverplotting issue in sense regions such as BC and Alberta.

The second view proved to be more technically complicated. The boxplot to strip-plot toggle shows both statistical summaries and individual fire distributions, but I had to sacrifice interactability on that plot due to JavaScript layering conflicts. This trade-off was necessary, due to the other interactive elements the user can use with the other plots. The "Reported vs. Out" area chart exposed a significant data quality issue with many fires lacking proper date records. I chose to visualize this rather than hide / aggregate it because it highlights real gaps in wildfire data collection and emphasizes the importance of proper data collection for high-level analysis. 

My biggest lession I learned was that design complexity escalates quickly with coordinated views. I underestimated how interactions can compound debugging time. If restarting, I would prototype interactions earlier with smaller / more basic graphs, tackling them one graph at a time. 


## Xinghao Huang - Understanding Fire Severity Across Canada

### View 1: Wildfire Event Frequency Over Time by Fire Cause

#### Questions and Low-Level Tasks

- Analytic Question 1 "How do wildfire frequency vary across regions and causes, and how do these patterns change over time"
- Tasks:
    - Characterize Distribution (Fire Event Frequency): How are fire events distributed geographically across Canada?
    - Compare (Regional Differences): How does fire activity differ between provinces in terms of fire cause? 
    - Characterize (Cause Composition): What is the distribution of fire causes within a selected province? 
    - Compare (Regional Fire Cause Contrast): How does the proportion of different fire causes differ within a province? 
    - Filter (Temporal Exploration): How does the spatial distribution of fire events change from 1940 to 2023?
    - Find Anomalies (Spatial-Temporal): Which provinces show unusually high or unusually low fire activity in certain years?
    - Identify Outliers (Cause Frequency): Are there provinces where a single fire cause overwhelmingly dominates compared to others?
    - Cluster (Spatial Patterns): Do clusters of high fire activity appear in certain regions during specific years?

#### The Actual Visualization
![Dashboard 1 Demo](../images/Xinghao%20Huang%20Dashboard%20Gif/Dashboard1XH.gif?v=2)

*Note: The gif is 59 seconds in total*

#### View Description
- This view consists of two visualizations arranged in a left–right layout:

- Chart 1 – Layered Geographic Point Map (Left):
    - Mark: Filled geographic shapes (provinces) + point marks (individual fire events)
    - Channels Exploited:
        - Position (X, Y): Latitude & longitude - quantitative spatial encoding that accurately places fire events geographically.
        - Color (Province fill): Selection state (full highlight for selected province; muted gray for others).
        - Color (Fire points): Fire cause (nominal).
        - Opacity: Used to fade points outside the selected province or year.
        - Tooltip (point): Display summary information about year, month, cause, fire size, and agency/province.

- Chart 2 - Fire Cause Frequency Bar Chart (Right):
    - Mark: Bar
    - Channels Exploited:
        - Position (X): Fire cause (nominal).
        - Position (Y): Frequency of fire cause (quantitative).
        - Color: Fire cause (nominal).
        - Tooltip: Display summary information about cause, frequency, and average fire size.

- Suitability: These choices are well-suited for the intended analytic tasks because:
    - Geographic map captures spatial fire patterns and enables clear comparison of where events occur across provinces.
    - Point marks encode individual fire events and provides precise geographic placement of each record on the map.
    - The bar chart allows comparison of how fire frequency varies between different fire causes.
    - Connection between map and bar chart reinforce cross-view relationships, helping users connect spatial patterns with cause distributions.
    - Opacity adjustments reduce clutter while highlighting relevant marks, ensuring that selected regions and causes remain visually dominant.
    - Tooltips provide additional information about detailed inspection of individual fire events or cause summaries without cluttering the visualization.
 
#### Interaction and Characteristics
- Province Selection (Click):
    - Type: Point selection on categorical geographic units (province polygons).
    - Scope: Affects both the geographic fire-event map and the fire-cause summary bar chart.
    - Feedback:
        - Selected provinces are highlighted in yellow/gold and others become muted gray.
        - Only fire events from the selected province(s) remain fully visible.
        - The bar chart updates to show cause distribution within the selected province(s).
    - Enables:
        - Linking spatial patterns with cause patterns of the selected provinces, which ensures users focus on a single region without losing the broader spatial details.
        - Allows users to look closely at one selected province and see a detailed breakdown of fire events by cause.
        - Filters the data and understands how different fire causes contribute to the overall distribution in that province.

- Cause Selection (Click):
	- Type: Point selection on fire cause
	- Scope: Affects the points on the map.
	- Feedback: When a cause is clicked in the bar chart, all fire events with that cause are highlighted in their assigned color on the map. The non-selected fire events fade on the map.
	- Enables:
		- Allows users to directly compare the spatial distribution of fires by cause.
		- Makes it easy to spot geographic clustering for each cause (e.g., lightning-heavy regions).

- Year Slider (Global Temporal Control):
    - Type: Numeric/temporal parameter bound to a slider.
    - Scope: Filters both map points and bar-chart counts.
    - Feedback:
        - Fire points on the map update instantly to reflect the chosen year (i.e., only the fire events that happened in the selected year are presented on the map).
        - The bar chart redisplays cause frequency for that year.
    - Enables:
        - Allows users to explore how the spatial distribution of fire events changes year by year.
        - Helps users focus on the frequency distribution of the selected provinces within a specific year by updating the bar chart

- Show All Years Checkbox (Global Override):
    - Type: Boolean parameter with checkbox binding.
    - Scope: Overrides temporal filtering for all charts.
    - Feedback:
        - When unchecked, charts revert to year-specific filtering, making the year slider workable.
        - When checked, the overall distribution of fire events is shown simultaneously, and it overrides the year slider (i.e., the year slider will not work if this checkbox is checked).
    - Enables:
        - Provides an overview of the spatial distribution of fire events from 1940 to 2023 within the sample.
        - Allows quick comparison between overall long-term patterns and patterns from individual years.

#### Important Note for Dashboard 1
- AI models were used to help match province names between the source data and our dataset, since the standard approach from the Altair documentation was not working as expected.
- AI models were used to help connect the map and bar chart and to debug unexpected errors that occurred during the process.

#### Critique of View
- Strengths:
    - The format is visually engaging, which helps maintain user attention and supports smoother exploration of the different patterns in the data.
    - The map places each fire event at its real latitude and longitude, making it easy for users to compare regions and understand the spatial patterns.
    - Opacity and province-fill highlighting provide distinguishable visual feedback, which allows users to see which region is selected and how the data updates.
    - The color scheme for each fire cause stays consistent across all filters, which makes the visualization easier to read and helps users quickly recognize patterns.
    - The bar chart effectively summarizes the frequency of each fire caused by the selected provinces.
    - The interaction between the map and the bar chart strengthens the connection between spatial patterns and cause distributions, helping users understand how different regions relate to specific fire causes.
    - Users can choose to view either the overall distribution or the detailed distribution for a specific year, depending on what they prefer to explore.
    - The ability to click either a cause in the bar chart or a fire event on the map and have both views update simultaneously creates a strong sense of coordination between spatial and categorical attributes. This reduces cognitive load by eliminating the need for users to manually cross-reference causes between views.

- Weaknesses:
    - In high-density regions (like BC and AB), many points appear very close to each other, making it difficult to distinguish individual fire events or inspect them by hovering.
    - Fire events from non-selected provinces remain visible and can still be inspected by hovering, which may distract users and affect how they perceive the fire events within the selected province.
    - Two-way linking may momentarily confuse users, as it is not always obvious whether the map or the bar chart triggered the current highlight state.
    - Year selection only allows one year at a time, which limits the ability to explore multi-year or decade-level trends. Users must remember the distributions from different years if they want to compare them across time.
    - Comparing the overall distribution with a specific year is not intuitive because both views cannot be shown at the same time, and users must go back and forth between them to see the differences.
    - The view uses a 20,000-record sample from a ~500,000-record dataset, and the sample may not be fully representative, especially some provinces that were filtered out intentionally.
     - Some of the colors used for fire causes and maps may be difficult for color-blind users to distinguish, which can reduce clarity and make the visualization less accessible.

### View 2: Average Wildfire Size by Severity: Regional and Cause-Based Comparisons

#### Questions and Low-Level Tasks
- Analytic Question 2: How does fire severity change across provinces and fire causes, and which fire events appear unusually severe compared to typical patterns across Canada?
- Tasks:
    - Characterize Distribution (Severity Patterns): How are wildfire sizes distributed across provinces and fire causes?
    - Compare (Regional Severity Differences): How does the average fire size vary across different provinces?
    - Compare (Cause-Based Severity): How do fire sizes differ between human-caused, natural, prescribed burn, re-ignition, and unknown causes?
    - Characterize (Extreme Events): What do the most extreme fire events look like in terms of size, and where do they occur?
    - Identify Outliers (Extreme Fires): Are there provinces or causes that contain unusually large or unexpected fires compared to national patterns?
    - Cluster (Severity Patterns Across Regions): Do provinces form natural groupings based on average fire size?
    - Cluster (Cause-Based Severity Patterns): Do certain fire causes consistently result in larger or smaller fires?
    - Filter (Severity-Based Exploration): How do severity categories (e.g., small, medium, large, extreme) help reveal different trends in fire size?
    - Find Anomalies (Unexpected Patterns): Which provinces or causes show severity trends that deviate from the expected national pattern?
    - Determine Range (Severity Distribution Insight): What is the range of fire sizes observed across regions and causes?
    - Summarize (Severity Overview): What are the overall national trends in wildfire severity regardless of region or cause?
 
#### The Actual Visualization
![Dashboard 2 Demo](../images/Xinghao%20Huang%20Dashboard%20Gif/Dashboard2XH.gif)

*Note: The gif is 50 seconds in total*

#### View Description
- This view consists of three visualizations arranged in a vertical-plus-horizontal layout, with a jittered strip plot at the top and two bar charts placed side-by-side under the jittered strip plot.”

- Chart 1 - Jittered Strip Plot: Fire Size by Province (Top)
    - Mark: Circle
    - Channels Exploited: 
        - Position (X): Fire size (Quantitative), log-scale.
        - Position (Y): Province/Agency (Nominal).
        - Jitter yOffset: Makes individual points distinguishable, especially in dense provinces.
        - Color: Fire Cause (Nominal).
        - Tooltip: Display summary information about province/agency, fire cause, and fire size.
        - Opacity: Full opacity for selected points and faded (opacity = 0) for non-selected points.

- Chart 2 - Bar chart: Average Fire Size by Province (Bottom Left)
    - Mark: Bar
    - Channels Exploited:
        - Position (X): Average fire size (Quantitative).
        - Position (Y): Province/agency (Nominal).
        - Tooltip: Display summary information about province/agency and average fire size.
        - Color: Use Altair default blue color for the selected province and gray for non-selected provinces.

- Chart 3 - Lollipop Chart: Average Fire Size by Cause 
	- Mark: Rule + Circle
	- Channels Exploited:
		- Position (X): Average fire size (Quantitative).
        - Position (Y): Fire cause (Nominal).
        - Color: Selected cause is shown in its cause-specific color, and non-selected causes are shown in gray.
        - Tooltip: Display summary information about fire cause and its average fire size.
- Suitability: These choices are well-suited for the intended analytic tasks because:
    - The jittered strip plot allows users to identify outliers (extreme fire events) while still showing province-level distribution patterns.
    - The province bar chart summarizes averages of fire size within each province, which supports regional comparison and shows whether a province tends to experience larger or smaller fires, on average.
    - The lollipop chart for fire causes shows which causes are associated with unusually severe events or broader severity trends.
    - Connection between the three views reveals how individual fires relate to regional and/or cause-based severity patterns.

#### Interaction and Characteristics
- Interval Selection Brush (Shared Filter)
    - Type: Interval Selection.
    - Scope: Applies globally to all charts that include fire-size comparisons.
    - Feedback: The bar chart and lollipop chart will reflect the observation being selected by the brush.
    - Enables:
        - Focuses on specific ranges (e.g., only small fires or only large/extreme events).
        - Helps identify whether unusually severe fires cluster within certain provinces or causes.

- Cause Click Selection (Fire Cause Filters)  
    - Type: Single point selection on fire cause
    - Scope: Affects the jitter strip and lollipop chart.
    - Feedback: When a cause is clicked in the lollipop chart, all fire events with that cause are highlighted in their assigned color on the jitter strip plot. Causes that are not selected appear in gray in the lollipop chart, and all non-selected fire events become faded in the jitter strip plot.
    - Enables:
        - Direct comparison across causes by isolating one cause at a time.
        - Helps detect which categories produce unusually large or severe fires.

- Province Click Selection (Province/Agency Filters)
	- Type: Single province selection
	- Scope: Affects the jitter strip and bar chart
	- Feedback: When a province is clicked in the bar chart, all fire events from that province are highlighted on the jitter strip plot, while events from other provinces are faded. The selected province remains in the default blue color in the bar chart, and all unselected provinces appear in gray to emphasize the selection.
	- Enables:
        - Regional comparisons on severity and fire size.
        - Identification of provinces with extreme behavior compared to national patterns.
  
- Severity Dropdown (Global Severity Filters)
	- Type:  Dropdown menu for switching between severity groups such as small, medium, large, or extreme fires.
	- Scope:  Filters every visualization based on the selected severity class.
    - Feedback: Changing severity updates all charts instantly to show only events of that class. “Overall” returns all events with no severity restriction.
    - Enables:
        - Comparison between small/medium/large/extreme fires.
        - Supports analytic tasks focused on severity-specific patterns across regions and causes.
     
#### Important Note for Dashboard 2
- AI models supported the debugging and development of interactive features such as brushing and click selections when standard Altair documentation did not behave as expected.

#### Critique of View
- Strengths:
    - Users can see both the overall spread and the density of events across regions and causes.
    - Supports both regional and cause-based comparisons, since province-level and cause-level summaries update in response to interactions.
    - The severity dropdown allows focused analysis, letting users isolate small, medium, large, or extreme fires. This improves readability compared to showing all events at once.
    - The brush interaction enables flexible exploration, where selecting a size interval on the jitter plot instantly updates the province bar chart and causes a lollipop chart.
    - Province and cause selections provide targeted filtering, helping users examine specific categories without losing context.
    - Consistent color encoding across views enhances readability, making it easier to track causes and interpret linked interactions.
    - Opacity is used effectively for filtering, reducing clutter and making selected events more visually salient.
    - Linked interactions across all three views help users connect individual events to broader provincial and cause-based patterns, improving interpretability.

- Weaknesses:
    - Severity classes cannot be viewed side-by-side, so users must switch manually between categories, making direct comparison harder.
    - The overall distribution contains many overlapping points, which can be overwhelming and harder to interpret without filtering.
    - The lollipop chart and province bar chart only support single selection, so users cannot compare multiple provinces or multiple causes simultaneously.
    - Lollipop selection may require precision, since clicking the dot is necessary to update the jitter plot, which can be slightly harder than selecting a bar.
    - Some extreme fire events could be visually crowded near the upper end of the size scale, reducing clarity for those specific points.
    - If users apply multiple filters in sequence (brush + province + severity), interaction states may become harder to interpret without resetting.
    - The view uses a 20,000-record sample from a ~500,000-record dataset, and the sample may not be fully representative, especially some provinces that were filtered out intentionally.
  
#### Individual Summary
I chose fire severity as my project theme, but the process ended up being more challenging than I expected. Our dataset only included a few variables that were directly related to severity, mainly fire size and fire cause. Looking back, the theme could have been narrowed or reframed to be something like frequency patterns or temporal trends, which might have offered more flexibility and more diverse analysis opportunities.

Because the usable attributes in the dataset were limited and many were nominal, it was challenging to create multiple views that felt meaningfully different. To address this, I explored alternative ways to represent similar information while maintaining analytical clarity. The first view evolved from an earlier map concept into a fully interactive spatial visualization, while the second view incorporates a lollipop chart to provide a distinct comparison structure without losing interpretability. By drawing on a range of visualization ideas and adapting them to the dataset, I was able to assemble a more balanced and diverse set of views.

A key takeaway from this milestone is that designing a visualization from scratch is much harder than implementing one from instructions. Turning sketches into functional Altair code involved many unexpected issues, which highlighted how essential strong design and implementation skills are. If I were to restart, I would spend more time refining the design before coding. In practice, I frequently had to redesign during implementation, adjusting layouts and debugging errors in a repeated cycle. This back-and-forth made the process challenging and time-consuming. But it was beneficial to realize this point throughout the process.


## Daphne Tian - Wildfire Response Strategy by Canadian Wildfire Type

### Theme Statement
My theme is fire response strategy: which responses are used for which fire types, and how (if at all) that mix changes across protection zones. Instead of focusing on physical fire behaviour (size, spread, seasonality), I focused on the management side encoded in RESPONSE and PROTZONE—the labels that say what agencies claim they did, and where.

### Explanation of Advanced Data Wrangling
The raw NFDB fields for fire type, response, and protection zone are a tangle of abbreviations, numeric codes, conflicting labels, and decades of inconsistent practice. To make any coherent view, I had to:

1. Standardize fire types (FIRE_TYPE_CLEAN)  
   I normalized string case and whitespace, then collapsed multiple rare or jurisdiction-specific values into a smaller set of categories:
   - Surface, Vegetation, Ground, and a few other operational types where we have at least modest counts.
   - Everything ultra-rare or clearly administrative into a single “Other/Admin” bucket so the visuals are not dominated by single-digit categories.

2. Standardize responses (RESPONSE_CLEAN → RESPONSE_LABEL)  
   The raw RESPONSE field mixes codes like SUP, FUL, MON, local variants, and blanks. I:
   - Mapped each code into a human-readable label, for example:  
     SUP → “active suppression”; FUL → “full response”; MON → “monitoring only”; MOD → “modified response (limited action)”; PRO → “protection of values”; various admin codes → “other / administrative”; missing/empty → “unspecified / blank”.
   - Created a present-only order so legends and filters only show labels that actually occur.
   - Added a lookup table with short descriptions (for example, “frontline firefighting to contain or control the fire.”) used in tooltips.

3. Standardize protection zones (PROTZONE_SIMPLE)  
   I collapsed original zone codes into:
   - Protected, Unprotected, Modified, Unknown  
   and built per-type, per-zone totals to compute shares within each type × zone.

4. Make missingness explicit  
   For each fire type, I computed:
   - type_total (total fires of that type)  
   - specified_total (fires with non-blank responses)  
   - spec_pct (specified_total / type_total)  

   These are used in tooltips and for row sorting, and they motivated adding “other / administrative,” “unspecified / blank,” and “unknown” zones as explicit categories instead of silently dropping them.

This wrangling is effectively a re-coding scheme: deciding what gets merged, what stays separate, and how missing or ambiguous values are surfaced in the visualization.

---

## View 1: Response Patterns by Fire Type (National Overview)

#### Questions and Low-Level Tasks
- Analytic Question 1: Which responses are used for which fire types overall?
- Tasks:
    - Characterize Distribution (Within Type): How is the share of responses distributed within each fire type (rows summing to 100%)?
    - Compare (Across Types): How do response mixes differ across fire types (for example, Other/Admin vs Surface vs Vegetation vs Ground)?
    - Rank (Dominant Pairs): Which fire type → response pairs account for the most fires overall?
    - Filter (Subset Focus): Focus on a single fire type or response and see how it behaves relative to others.
    - Assess Data Quality: How much of each fire type is coded as “unspecified / blank,” and how does the picture change if those records are hidden?
    - Find Anomalies / Patterns: Are there any fire types where a non-blank response (for example, full response, monitoring only) appears more often than expected relative to other types?

The heatmap effectively shows within-type response composition (rows sum to 100%) and surfaces how dominated most types are by “unspecified / blank.” The normalized stacked bar chart gives a concise 1D summary of the same composition. The top-k bar chart grounds relative shares in raw counts, making the dominance of “Other/Admin → unspecified / blank” obvious. Coordinated filtering and highlighting across the three views support multi-step reasoning: from overall composition → a single type or response → specific high-volume pairs.

#### The Actual Visualization
![Dashboard 1 Demo](../images/Daphne%20Tian%20Dashboard%20Gif/Daphne_Dashboard1.gif)

*Note: The gif shows dropdown filters, the “hide ‘unspecified / blank’” checkbox, and linked highlighting across the three Q1 charts.*

#### View Description
- The dashboard consists of three coordinated visualizations arranged in a 2×1 layout.
- Chart 1 – Response Composition Heatmap (Top Left):
    - Mark: Rectangles with overlaid text labels on larger shares.
    - Channels Exploited:
        - Position (X): RESPONSE_LABEL (nominal), ordered by a stable response order.
        - Position (Y): y_label (nominal), which is the cleaned fire type name, ordered by overall frequency and dominant non-blank response when blanks are hidden.
        - Color: share_within_type (0–1), using a sequential cividis scale to encode the share of fires within that type using that response.
        - Text: share_within_type as a 0–100% label, shown only when the share is ≥ 15% to avoid clutter.
        - Opacity: Full for selected cells/types/responses; reduced when not selected.
    - Tooltips:
        - Fire type
        - Response label
        - Share within fire type (row %)
        - Cell count
        - Type total
- Chart 2 – Normalized Stacked Bar Chart (Top Right):
    - Mark: Bars with stack="normalize".
    - Channels Exploited:
        - Position (X): FIRE_TYPE_CLEAN (nominal), ordered by frequency.
        - Position (Y): share_within_type normalized to 100%.
        - Color: RESPONSE_LABEL (nominal), tableau10 palette for categorical response identity.
        - Opacity: Linked to selections on fire type and response.
    - Tooltips:
        - Fire type
        - Response
        - Response description
        - Share within type
        - Cell count
        - Type total
- Chart 3 – Top 12 Fire Type → Response Pairs (Bottom):
    - Mark: Horizontal bars.
    - Channels Exploited:
        - Position (X): n (count of fires), quantitative.
        - Position (Y): Concatenated label "FIRE_TYPE_CLEAN → RESPONSE_LABEL", sorted by count.
        - Color: RESPONSE_LABEL (nominal), same palette as the stacked bars.
        - Opacity: Linked to pair selection.
    - Tooltips:
        - Fire type
        - Response
        - Response description
        - Count of fires

#### Interaction and Characteristics
- Dropdown Filters:
    - Response Filter (resp_pick):
        - Type: Altair parameter bound to a select dropdown.
        - Scope: Global—filters all three charts.
        - Use: For example, focus only on “full response” or “monitoring only.”
    - Fire Type Filter (type_pick):
        - Type: Altair parameter bound to a select dropdown.
        - Scope: Global—filters all charts to a particular fire type or to “all.”
- Checkbox – Hide “Unspecified / Blank” (hide_unspec):
    - Type: Parameter bound to a checkbox.
    - Logic: Filters out rows where RESPONSE_LABEL == "unspecified / blank".
    - Scope: Affects heatmap, stacked bars, and top-k chart.
    - Purpose: Lets users see both the raw pattern (including missingness) and the conditional pattern when only coded responses are used.
- Selections:
    - sel_type: Point selection on FIRE_TYPE_CLEAN.
    - sel_resp: Point selection on RESPONSE_LABEL.
    - sel_pair: Point selection on the combination (FIRE_TYPE_CLEAN, RESPONSE_LABEL).
    - Characteristics:
        - Clicking a heatmap cell highlights that combination across the stacked bars and top-k chart.
        - Selecting a segment in the stacked bar highlights the corresponding heatmap cells and bars.
        - Selecting a bar in the top-k view highlights its matching cells in the other visualizations.
- Interaction Characteristics:
    - Coordinated Multiple Views: All three charts share filters and selections.
    - Progressive Disclosure: Users can start with a global overview and progressively focus on a single type, response, or pair.
    - Data-Quality Transparency: Missingness is surfaced in labels, tooltips, and the hide/keep toggle instead of being silently removed.

#### Important Note for Dashboard 1
- AI assistance (ChatGPT) was used to:
    - Help refactor the Altair code for clarity and reuse of label/description mappings.
    - Implement coordinated selections and parameterized dropdown/checkbox controls.
- The dataset is heavily dominated by “unspecified / blank” response codes, especially for the “Other/Admin” fire type. The dashboard is intentionally designed to highlight that limitation rather than hide it.

#### Critique of Dashboard 1
- Strengths:
    1. Directly answers the main question: the heatmap plus normalized bar chart clearly show which responses are used for which fire types.
    2. Honest about missingness: “unspecified / blank” is represented explicitly and can be toggled, so users see how much of the data is actually coded.
    3. Coordinated interactions: dropdowns and selections support moving smoothly from overview to specific type/response pairs.
    4. Low-ink design: the cividis heatmap and selective labeling of large cells keep the visualization readable.
    5. Top-k view grounds proportions in raw counts and makes the dominance of “Other/Admin → unspecified / blank” immediately clear.
- Weaknesses:
    1. Limited meaningful variation: because most fire types are overwhelmingly “unspecified / blank,” patterns among the coded responses are relatively small.
    2. 2. Data-quality information like percent coded is mostly in tooltips and in the background wrangling; it is not fully visible in the axes.
    3. The view is non-temporal, so any change over time in response strategy or coding quality is invisible.
    4. Small slivers of non-blank responses may still be difficult for some colour-blind users to distinguish, even with reasonable palettes.

---

## View 2: Response Patterns by Protection Zone and Fire Type

#### Questions and Low-Level Tasks
- Analytic Question 2: Does protection zone (PROTZONE) change which responses are used for each fire type?
- Tasks:
    - Compare (Zone Effects): For each fire type, how does the share of responses differ between Protected and Unprotected fires?
    - Quantify Differences: What is the percentage-point change in response share between Protected and Unprotected for each type × response combination?
    - Characterize Distribution (Zone × Type): How are responses distributed within each fire type across all zones (Protected, Unprotected, Modified, Unknown)?
    - Filter (Data Quality): Exclude “unspecified / blank” responses and/or “Unknown” zones to see patterns in the better-coded subset.
    - Find Anomalies: Identify fire types where a particular response is much more common in one zone than another.
    - Assess Data Coverage: See where zone categories are missing, extremely small, or dominated by missing response codes.

The difference heatmap focuses directly on the zone-effect question by encoding Protected − Unprotected in percentage points. The Cleveland dot panels show the underlying shares by zone, revealing whether apparent differences are practically meaningful or just noise on top of an almost-all-unspecified distribution. The paired zone heatmaps provide a compact overview of the full zone × type × response composition.

#### The Actual Visualization
![Dashboard 2 Demo](../images/Daphne%20Tian%20Dashboard%20Gif/Daphne_Dashboard2.gif) 

*Note: The gif shows toggling of “unspecified / blank” and “unknown” zone, plus how the three Q2 charts update together.*

#### View Description
- The dashboard consists of three coordinated visualizations in a 2×1 grid layout.
- Chart 1 – Difference Heatmap (Top Left):
    - Mark: Rectangle marks.
    - Channels Exploited:
        - Position (X): Response label (nominal).
        - Position (Y): Fire type (nominal).
        - Color: diff_pp = (Protected − Unprotected) × 100, using a diverging colour scale centered at 0:
            - Positive values → higher share in Protected.
            - Negative values → higher share in Unprotected.
    - Tooltips:
        - Fire type
        - Response
        - Δ share (Protected − Unprotected, percentage points)
- Chart 2 – Cleveland Dot Panels by Fire Type (Top Right):
    - Marks: Horizontal rules plus circle marks.
    - Channels Exploited:
        - Position (X): share_within_zone (0–1), formatted as percentages.
        - Position (Y): Response label.
        - Color: Zone category (Protected, Unprotected, Modified, Unknown).
        - Facet: One small panel per fire type.
    - Tooltips:
        - Fire type
        - Zone
        - Response
        - Share within fire type × zone
        - Cell count
        - Type × zone total
- Chart 3 – Paired Heatmaps by Zone (Bottom):
    - Mark: Rectangle marks.
    - Channels Exploited:
        - Column: Protection zone (Protected, Unprotected, Modified, Unknown).
        - Position (X): Response label.
        - Position (Y): Fire type.
        - Color: share_within_zone (0–1), using a sequential cividis scale shared across panels.
    - Tooltips:
        - Fire type
        - Zone
        - Response
        - Share within fire type × zone
        - Cell count
        - Type × zone total

#### Interaction and Characteristics
- Checkbox Controls:
    - Hide “Unspecified / Blank” Responses (hideUnspecResp):
        - Type: Parameter bound to a checkbox.
        - Scope: Filters out “unspecified / blank” in all three Q2 charts.
        - Role: Lets users separate coding gaps from actual operational patterns.
    - Hide “Unknown” Zone (hideUnknownZone):
        - Type: Parameter bound to a checkbox.
        - Scope: Filters out the Unknown zone category.
        - Role: Focuses the view on fires where zone is meaningfully identified.
- Interaction Characteristics:
    - Coordinated Multiple Views: Shared filter expressions ensure that the difference heatmap, Cleveland panels, and zone heatmaps always reflect the same subset (for example, excluding blanks and Unknowns).
    - Diagnostic Flow:
        - Start at the difference heatmap to spot potential zone effects.
        - Use the Cleveland panels to see the actual per-zone shares behind any noticeable differences.
        - Use the zone heatmaps to understand the full composition of responses by zone and fire type.
    - Data-Quality Awareness: The default view includes blanks and Unknown zones; the checkboxes explicitly acknowledge that turning these off narrows the analysis to a much smaller and potentially biased subset.

#### Important Note for Dashboard 2
- AI assistance (ChatGPT) was used to:
    - Refactor the Q2 code and reuse response/zone label mappings from Q1.
    - Implement the difference-in-percentage-points computation and the combined filter logic driving the checkboxes.
- The same data issues from Q1 persist:
    - Heavy dominance of “unspecified / blank” responses.
    - Frequent “Unknown” zones in some fire types.
- Because of this, these views should be read as descriptive of coding patterns and rough tendencies, not as strong causal evidence about operational strategy.

#### Critique of View 2
- Strengths:
    - Direct zone-effect encoding: the difference heatmap is a clear, high-level summary of Protected − Unprotected differences.
    - Contextualization: Cleveland panels and zone heatmaps reveal the absolute shares behind any visual differences.
    - Clear role separation:
        1. Difference heatmap → effect size.
        2. Cleveland panels → per-zone shares.
        3. Paired heatmaps → detailed zone-by-zone composition.
    - Flexible handling of messy data: checkboxes provide two perspectives—the raw dataset and a cleaner, better-coded subset.
    - Consistency with View 1: same response labels and colour encodings reduce cognitive load.
- Weaknesses:
    - Many type × zone cells are dominated by “unspecified / blank,” so differences often reflect missingness more than real operational strategy.
    - Zeros or very small shares can be over-interpreted when they are driven by tiny sample sizes or missing codes.
    - Faceted Cleveland panels can be dense and hard to read on smaller screens.
    - The difference heatmap does not encode counts, so users must rely on tooltips and the other charts to judge reliability.

----

## Individual Summary
My theme was fire response strategy: which responses are used for which fire types, and how (if at all) that mix changes across protection zones. The hardest part wasn’t Altair, it was getting the dataset into a state where any of this meant anything. The raw FIRE_TYPE, RESPONSE, and PROTZONE fields were full of abbreviations, numeric codes, conflicting labels, and decades of inconsistent practice. A huge fraction of records were blank or “unknown.” I ended up spending a lot of time building a small coding scheme: collapsing variants into a handful of fire types, mapping response codes into human-readable labels with descriptions, and explicitly tagging “other / administrative,” “unspecified / blank,” and “unknown” zones instead of pretending they didn’t exist.

Those semantic decisions drove the visual design. In View 1, the dashboard shows clearly that the story is dominated by “unspecified / blank,” especially for the giant Other/Admin category. The checkbox to hide those responses is almost a reality check: once you filter them out, there isn’t much left. In View 2, I reused the same labels and colours so users could mentally connect the views, then added a difference heatmap plus zone-specific displays. The toggles for hiding “unspecified / blank” and “unknown” are basically admissions that the underlying coding practices were shaky.

What I learned is that good visualization is inseparable from data semantics. You can’t just throw messy codes into a dashboard and hope insight falls out. If I started again, I’d formalize the coding scheme even earlier and design the views directly around what’s trustworthy vs what’s missing. The final dashboards don’t tell a neat prescriptive story about optimal fire management; they tell a more honest story about what we can and can’t say, given decades of inconsistent labelling and missing data.

---

## Chriscenci Susanto - Exploring Wildfire Duration Across Canada


## View 1: "How have wildfire duration varies over the seasons by Provinces?"
#### Questions and Low-Level Tasks
- Analytic Question 1: "How have wildfire duration varies over the seasons by Provinces?"
- Tasks:
    - Characterize Distribution (Temporal): How does fie duration over the years vary?
    - Characterize Distribution (Seasonal): Does fire duration vary over the seasons?
    - Characterize Distribution (Spatial): Does different provinces differ in wildfire durations?
    - Compare: How does fire frequency in different provinces compare to each other?
    - Filter: Isolate fires from specific time periods or seasons and see their severity
    - Correlate: How does the temporal pattern (year/month) correlate with fire severity?
    - Derive (Fire Size by Location): Observe the relationship between fire duration, fire size and season.

The map of Canada provides a clear spatial overview of wildfire locations, allowing users to recognize geographic clustering, regional fire patterns, and provincial differences in activity. The duration timeline offers a detailed temporal breakdown within the selected province, making it easy to see start–end dates, seasonal timing, and variation in fire length. The seasonal area-burned bar chart summarizes proportional fire impact across provinces, enabling comparison of how each region’s fire activity is distributed across spring, summer, fall, and winter. Coordinated interactions across the map, timeline, and bar chart help users link where fires occur, when they happen, and how intense they are. Map selections update the other views, enabling multi-dimensional exploration.The year slider filters all charts simultaneously, letting users shift from long-term trends to single-year details and quickly spot anomalies or unusually active seasons.

#### The Actual Visualization
![Dashboard 1 Demo](../images/Chriscenci Susanto Dashboard GIF/vid1.gif)

*Note: The gif is 51 seconds long in total, the crosshatch pattern in the viz is **not** intentional it is a byproduct of the website used to convert the mp4 video to the gif.*

#### View Description
- The dashboard consists of three coordinated visualizations: one map view (top) and two analytical charts (bottom left and right).

- Chart 1 – Interactive Fire Map (Top):
        - Mark: Circle/Points.
    - Channels Exploited:
        - Position (X): Latitude coordinates defining Canadian provinces and territories.
        - Position (Y): Longitude coordinates defining Canadian provinces and territories.
        - Size: Circle area encodes fire size in hectares (Ha)
        - Color: Hue encodes season (Winter = blue, Spring = green, Summer = yellow, Fall = orange).
    - Tooltips:
        - Province
        - Fire size (Ha)
        - Duration (days)
        - Season

- Chart 2 – Fire Duration Timeline by Season (Bottom Left):
    - Mark: Horizontal line segments representing individual fire durations.
    - Channels Exploited:
        - Position (X): Date/time, showing temporal extent.
        - Position (Y): Individual fires (stacked vertically to avoid overlap).
        - Color: Season (Winter = blue, Spring = green, Summer = yellow, Fall = orange, matching map legend).
        - Length: Horizontal extent of each line encodes fire duration.
    - Tooltips:
        - Fire ID or name
        - Start date
        - End date
        - Duration (days)
        - Season

- Chart 3 – Seasonal Distribution of Area Burned by Province (Bottom Right):
    - Mark: Stacked bar chart with rectangle marks.
    - Channels Exploited:
        - Position (X): Province/Agency.
        - Position (Y): Percentage of Total Area (0–100%), showing proportion of burned area.
        - Color: Season (Spring = green, Summer = yellow, Fall = orange), using same encoding as other views.
        - Height: Segment height within each stacked bar encodes the percentage of total area burned in that season.
    - Layout: 100% stacked bars normalize to total area burned per province, enabling direct comparison of seasonal composition.
    - Tooltips (inferred):
        - Province/Agency
        - Season
        - Area burned (Ha)
        - Percentage of total area
------ 
### Coordination and Interaction


1. **Year Slider (Temporal Filter)**
* **Type:** Continuous interval slider
* **Scope:** Global filter across all three views
* **Feedback:** 
  * Slider displays current year (e.g., "2005")
  * Map circles, timeline events, and stacked bars update simultaneously
  * Smooth transitions show data changes as slider moves
* **Enables:**
  * Year-over-year comparison of fire patterns
  * Identification of anomalous years with extreme activity
  * Assessment of temporal trends in geographic and seasonal distribution

 2. **Province Selection (Geographic Filter)**
* **Type:** Single-click selection on map polygons
* **Scope:** Filters the Fire Duration Timeline (bottom-left)
* **Feedback:**
  * Selected province highlights with border emphasis on map
  * Timeline title updates to "Fire Duration Timeline by Season in [Selected Province]"
  * Timeline shows only fires from selected province
  * Unselected provinces appear muted/faded
* **Enables:**
  * Detailed temporal analysis within specific provinces
  * Comparison of fire duration patterns between provinces
  * Detection of regional anomalies in fire timing

3. **Season Toggle (Categorical Filter)**
* **Type:** Interactive legend with checkbox functionality
* **Scope:** Global filter across all three views
* **Feedback:**
  * Click season in legend to toggle on/off
  * Deselected seasons: circles removed from map, lines removed from timeline, segments excluded from bars
  * Legend items for deselected seasons appear grayed out
  * Stacked bars re-normalize to show only selected seasons
* **Enables:**
  * Seasonal comparison analysis (e.g., "Show only summer fires")
  * Geographic patterns by season (e.g., "Where do winter fires occur?")
  * Temporal isolation of specific seasons
  * Cross-provincial seasonal distribution comparison
-----
#### Important Note for Dashboard 2

**AI assistance (Claude) was used to:**
* Help implement the map of Canada, as the method for getting the map following the Altair documentation was not working properly (and very low resolution).
* Help debug of the bi-directional interactivity (bar chart and the map)

The dataset has a some faulty reported fire start date`REP_DATE` and reported fire out date `OUT_DATE` that produces negative duration. It was decided to assume that it was a misinput from the dataset and turned those values into positive values.


---

#### Critique of View 1

Strengths:

1. **Multi-perspective analysis**: Combines three complementary views (geographic, temporal, compositional) to tell a complete story about wildfire patterns, allows users to see where fires occur, when they burn, and how seasons differ across regions.

2. **Effective geographic encoding**: The map with proportional circles immediately reveals hotspot regions (notably the western provinces and territories), making spatial patterns instantly recognizable.

3. **Coordinated interaction design**: Province selection on the map dynamically filters the duration timeline, allowing users to drill down from national overview to region-specific temporal patterns without losing context.

4. **Consistent visual encoding**: Season colors (blue/green/yellow/brown) are maintained across all three views, reducing cognitive load and enabling rapid pattern matching across visualizations.

5. **Clear temporal patterns**: The duration timeline effectively shows fire seasonality—the clustering of yellow (summer) fires in mid-year is immediately obvious, as is the relative scarcity of winter fires.

6. **Normalized comparison**: The 100% stacked bars enable fair comparison of seasonal composition across provinces despite vastly different total areas burned (e.g., comparing Yukon to Alberta).


Weaknesses:

1. **Overlapping circles obscure data**: On the map, many fire circles overlap heavily in dense regions (Saskatchewan, Alberta, Northwest Territories), making it impossible to accurately count fires or assess individual fire sizes. Smaller fires beneath larger ones become completely hidden.

2. **Limited temporal precision**: The duration timeline, while showing general patterns, suffers from overplotting. Many horizontal lines of similar color stack on top of each other, making it difficult to distinguish individual fires or accurately read start/end dates.

3. **No context for fire duration**: The timeline shows when fires burned but doesn't help users understand what constitutes a "normal" fire duration vs. an exceptionally long-burning fire—there's no reference line or annotation for typical duration ranges.

---
## View 2: "How does wildfire duration varies over years in each Province?"
#### Questions and Low-Level Tasks
- Analytic Question 1: "How does wildfire duration varies over years in each Province?"
- Tasks:
    - Characterize Distribution (Temporal): How does average fire duration change across months and years? 
    - Characterize Distribution (Spatial): Which provinces/agencies experience longer or shorter fire durations? 
    - Compare: How do monthly duration patterns differ between provinces/agencies? 
    - Filter: Isolate specific years or provinces to examine duration trends in detail 
    - Identify Extremes: Which fires had the longest durations and when/where did they occur? 
    - Correlate: How does fire duration relate to fire size and temporal patterns? 
    - Derive (Regional Patterns): Observe relationships between geographic region, season, and fire duration/size

The horizontal bar chart  provides a clear quantitative comparison of average fire duration across provinces/agencies, with the red reference line showing the overall mean for the selected year. The scatter plot displays individual fire events throughout the year, encoding both duration (y-axis) and fire size (point size), allowing users to identify extreme events, observe seasonal clustering, and detect correlations between fire duration and severity. The small multiples line chart shows monthly mean duration patterns for each province/agency from January to December, making it easy to identify seasonal peaks and compare temporal trends across regions. The year slider and radio buttons provide flexible temporal filtering, where users can examine single years for detailed patterns or aggregate all years to identify long-term trends.

#### The Actual Visualization
![Dashboard 1 Demo](../images/Chriscenci Susanto Dashboard GIF/vis2.gif)

### View Description

The dashboard consists of three coordinated visualizations in a 2×1 grid layout.

---

- Chart 1 – Fire Duration Trends by Agency (Top):
  - **Mark:** Line segments with circle marks at data points
  - **Channels Exploited:**
      - **Position (X):** Month (January through December) on temporal axis
      - **Position (Y):** Mean fire duration in days
      - **Color:** Geographic region (North = blue, West = green, East = orange, Parks Canada = purple)
      - **Facet:** Small multiples with one panel per province/agency (Alberta, Northwest Territories, Ontario, Parks Canada, Québec, Saskatchewan, Yukon)
  - **Layout:** Seven horizontally arranged panels showing monthly mean duration patterns
  - **Tooltips:**
      - Province/Agency
      - Month
      - Mean duration (days)
      - Sample size

- Chart 2 – Average Fire Duration by Province/Agency (Bottom Left):
  - **Mark:** Horizontal bar marks
  - **Channels Exploited:**
      - **Position (X):** Mean duration in days (0–34 days)
      - **Position (Y):** Province/Agency (Yukon, Northwest Territories, Parks Canada, Saskatchewan, Alberta, Ontario, Québec)
      - **Color:** Geographic region (North = blue, West = green, East = orange, Parks Canada = purple)
      - **Length:** Bar length encodes mean fire duration
      - **Reference mark:** Red vertical line indicating "Average duration of year 2008"
  - **Tooltips:**
      - Province/Agency
      - Mean duration (days)
      - Fire count
      - Deviation from average


- Chart 3 – Fire Duration and Size Distribution Throughout the Year (Bottom Right):
  - **Mark:** Circle marks (scatter plot)
  - **Channels Exploited:**
      - **Position (X):** Date (May 01 through November 01)
      - **Position (Y):** Duration in days (0–100)
      - **Size:** Circle area encodes fire size in hectares 
      - **Color:** Geographic region (North = blue, West = green, East = orange, Parks Canada = purple)
  - **Tooltips:**
      - Province/Agency
      - Fire ID
      - Start date
      - Duration (days)
      - Fire size (Ha)

---

### Coordination and Interaction
1. **Year Slider (Temporal Filter)**
* **Type:** Continuous interval slider
* **Scope:** Global filter across all three views
* **Feedback:** 
  * Slider displays current year (e.g., "2008")
  * Small multiples, bar chart, and scatter plot update simultaneously
  * Red reference line in bar chart updates to show selected year's average
  * Smooth transitions show data changes as slider moves
* **Enables:**
  * Year-over-year comparison of duration patterns
  * Identification of anomalous years with extreme fire activity
  * Assessment of temporal trends in provincial fire duration

 2. **Year Filter Radio Buttons (Aggregation Toggle)**
* **Type:** Radio button selection between "Selected Year" and "All Years"
* **Scope:** Global filter across all three views
* **Feedback:**
  * "Selected Year" mode: displays only data from year slider position
  * "All Years" mode: aggregates data across entire dataset
  * All visualizations update to reflect selected aggregation level
  * Bar chart reference line adjusts accordingly
* **Enables:**
  * Switch between detailed single-year analysis and long-term trend examination
  * Comparison of individual years against multi-year averages
  * Detection of whether patterns are consistent or year-specific
3. **Province Selection (Geographic Filter)**
* **Type:** Single-click selection on bar chart or small multiple panel
* **Scope:** Highlights corresponding data in all three views
* **Feedback:**
  * Selected province's bar remains in regional color; others fade to gray
  * Corresponding trend line in small multiples gains emphasis
  * Fire events from selected province highlight in scatter plot
  * Unselected provinces/fires appear muted/faded
* **Enables:**
  * Detailed analysis of specific province's fire duration patterns
  * Cross-view linking between aggregate statistics and individual events
  * Comparison of provincial patterns by sequential selection
  * Detection of regional anomalies across temporal and severity dimensions

-----
#### Important Note for Dashboard 2

**AI assistance (Claude) was used to:**
* Help debug of the text positioning showing the average of the current year in the bar chart.

The dataset has a some faulty reported fire start date`REP_DATE` and reported fire out date `OUT_DATE` that produces negative duration. It was decided to assume that it was a misinput from the dataset and turned those values into positive values.


---
#### Critique of View 1
Strengths:
1. **Clear temporal patterns through small multiples**: The faceted line charts effectively reveal monthly duration trends for each province/agency, making it easy to identify seasonal peaks (e.g., early summer in Alberta, late summer in Yukon) and compare timing patterns across regions at a glance.

2. **Meaningful reference line**: The red vertical line in the bar chart marking "Average duration of year 2008" provides immediate context for interpreting whether each province's fires burn longer or shorter than the national average, addressing a key analytical question.

3. **Regional color grouping**: Color-coding by broader geographic regions (North, West, East, Parks Canada) rather than individual provinces reduces visual clutter and helps users recognize macro-level patterns while still maintaining province-level detail.

4. **Flexible temporal filtering**: The combination of year slider and "Selected Year"/"All Years" radio buttons provides both detailed single-year analysis and long-term aggregated views, supporting different analytical workflows.



Weaknesses:

1. **Overplotting obscures individual fires**: In the scatter plot, dense clusters of overlapping circles (particularly green points in July–August) make it impossible to accurately count fires or distinguish individual events, similar to the map problem in View 1.

2. **Missing severity context in bar chart**: While the bar chart shows mean duration by province, it doesn't indicate whether this is driven by many medium-duration fires or a few extreme outliers. No error bars, quartile ranges, or distribution indicators are provided.

3. **Inconsistent temporal scales**: The small multiples span January–December (12 months), but the scatter plot only shows May–November (~6 months), creating confusion about whether early/late season fires are absent or simply not displayed. This mismatch makes cross-view comparison difficult.

------
### Individual Summary
My theme was wildfire temporal and spatial patterns: understanding how fire duration, seasonality, and geographic distribution interact across Canadian provinces. The biggest challenge wasn't visualization mechanics, it was deciding how to meaningfully represent fires that vary enormously in scale and duration across a massive geographic area.

The dataset included fires ranging from hours to months, scattered across provinces with wildly different fire regimes. Simply plotting everything created visual chaos, overlapping points obscured patterns and outliers dominated scales. I had to choose: show individual events versus aggregated means, normalize by area or count, and how to handle extreme variation.

View 1 uses three complementary perspectives (map, timeline, stacked bars) because no single view captures geographic clustering, temporal sequencing, and seasonal composition simultaneously. The map shows spatial hotspots but accepts overlap. The timeline reveals individual lifespans but suffers from overplotting. Stacked bars enable comparison but lose absolute magnitude.

View 2 prioritizes aggregated trends. Small multiples show monthly patterns through means, raw counts would be unreadable. The bar chart answers "which provinces have longer fires?" but hides distribution shape. The scatter plot encodes three dimensions but struggles with dense clusters.

What I learned is that visualization is about choosing which questions to answer well and which tradeoffs to accept. View 1 prioritizes "where and when" with detail but sacrifices precision. View 2 prioritizes "how much" through aggregation but loses individual stories. If I started again, I'd explicitly communicate limitations, overlap indicators or sample size warnings. The dashboards reveal the inherent complexity of analyzing spatiotemporal data across heterogeneous regions.

##  Summary (Group Cohesive Summary of Project Deliverable)
Our project brings together four different perspectives on Canadian wildfires, and the combined result is a much fuller understanding than any single theme could provide. Although each of us approached the dataset with a different question in mind, our views ended up supporting one another and revealing a multi-layered story about how wildfires behave, why they occur, how long they last, and how agencies respond to them.

Blake’s work sets the foundation by showing when and where fires occur. His temporal and spatial patterns highlight long-term declines in total fire counts, strong seasonal peaks in the summer months, and consistent geographic clustering, especially in western provinces. These broad trends provide essential context for the rest of the team’s views.

Building on that, Xinghao explores why fires occur and how severe they become. His cause-based and severity-focused views show that ignition types vary widely by region, and that average fire size differs not only across provinces but also across causes. His severity lens helps explain why some regions, despite having fewer fires, still face significant wildfire impact.

Daphne brings in the management perspective by examining response strategies across fire types and protection zones. Her work reveals that agencies do not respond uniformly; operational decisions vary widely. And, importantly, a large portion of the response data is missing or inconsistently coded. Her findings make it clear that interpreting wildfire patterns requires acknowledging the limitations and inconsistencies in the underlying administrative records.

Meanwhile, Chriscenci adds a temporal depth that links physical and operational patterns together. Her duration analyses show that fires burn for very different lengths of time depending on the province, season, and year, and that duration does not always align with severity or frequency. Her findings highlight how certain regions face longer-burning fires and how seasonal timing affects both duration and spread.

When we combine these perspectives, several themes consistently emerge:
- Wildfire activity is shifting over time. There were fewer fires overall, but often larger or longer-lasting ones.
- Regional variation is substantial, shaping everything from causes to duration to severity.
- Causes and severity are closely tied to geography, reinforcing the need to view wildfires as region-specific phenomena.
- Response strategies depend heavily on both fire type and protection zone, and data limitations influence what we can reliably conclude.
- Fire duration shows that wildfire impact cannot be assessed by size or frequency alone.

Together, our four approaches build a shared narrative: Canada’s wildfire landscape is shaped by the interactions between physical patterns (frequency, severity, duration), human factors (cause, management strategies), and substantial data-quality challenges. By integrating our different views, we gained a clearer and more balanced understanding of the dataset, and our final deliverable reflects the strength of approaching a complex issue from multiple angles rather than a single lens.
