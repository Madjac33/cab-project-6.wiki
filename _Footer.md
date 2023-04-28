# CSC 315 Collaborative Project - EVs, GHG Emissions, and VMT Analysis
**Team Members: Ej Gasataya, Emmanuel Pasteur, Madison Bavosa**<br>
**Professor DeGood**<br>
**CSC315-01**

## Related Links to Project & Resources
The datasets used for this project was taken from Sustainable Jersey:
https://www.sustainablejersey.com/resources/data-center/sustainable-jersey-data-resources/<br>
#### Collaborative Documents
**Phase I (Initial Rough Proposal)**<br>
**Phase II (Proposal)**<br>
**Phase III (The Database Model Explained)**<br>
**Phase IV (Final Report)**<be>

#### CSC315 Documents
**Phase III (Elaboration: Database Model)**<br>
**Phase IV (Elaboration: Database Design)**<br>
**Phase V(a)**<br>
**Phase V(b)**<br>
**Phase VI**<be>
**Phase VII (Final Project Report)**<br>

## Project Background
The goal of this project is to promote sustainability in municipalities in New Jersey. We gathered specific datasets from Sustainable Jersey such as greenhouse gas (GHG) emissions, vehicle miles traveled (VMT), and EV consumption per municipality. Using this information, we planned to design a web application in which users can find the municipalities that correspond with certain conditions. For example, the user can make a query for GHG emissions that contains the min and max range of the total GHG emitted (in metric tons of carbon dioxide), and the query will return the list of municipalities that fall within the GHG range. The same concept also holds when making queries for VMT.

By default, the query will list the municipalities with high GHG/VMT usage, with additional column headers that list the number of EVs in that area (relative to the number of personal vehicles owned in that area). 

## Observations
We have realized that most of the EV percentages (the ratio between the number of personal EVs owned vs. the total number of personal vehicles owned in the municipality) are relatively low. However, we realize that the reason why these percentages are low can come from a variety of factors, such as the average cost of living in each municipality, and the costs needed to produce an EV in that area. This was out of the scope of our proposal, but we do see these factors.