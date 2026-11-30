#HCDE410
Files for HCDE410 - Assignment A1

Adapted from # cdsw-2020 https://wiki.communitydata.science/Seattle_open_data

Terms of use: City of Seattle Open Data Terms of Use. The dataset is provided by the City of Seattle.

Questions I asked
Q1: When is the Burke-Gilman Trail busiest and quietest?
Q2: Do cyclists and pedestrians use the trail at different times of day?
Q3: Is there evidence that people use the trail for commuting or recreation?
Q4: Are people traveling north in the morning and south in the evening?

How to re-run
Open A1.ipynb and run all cells.

Required Python libraries:

requests
pandas
matplotlib
The notebook downloads the data directly from the Seattle Open Data API, cleans the data, and creates graphs to answer the four questions.

Data limitations
The dataset only measures bicycle and pedestrian traffic at one location on the Burke-Gilman Trail. It does not identify individual people or explain why they are using the trail. Some hourly records may also be missing due to sensor issues.
