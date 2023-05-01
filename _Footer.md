# CSC 315 Collaborative Project - EVs, GHG Emissions, and VMT Analysis
**Team Members: Ej Gasataya, Emmanuel Pasteur, Madison Bavosa**<br>
**Professor DeGood**<br>
**CSC315-01**

## Related Links to Project & Resources
The datasets used for this project were taken from Sustainable Jersey (dated 2020-2022):<br>
https://www.sustainablejersey.com/resources/data-center/sustainable-jersey-data-resources/<br>
### Collaborative Documents
**Phase I (Initial Video Proposal)**<br>
[Youtube Link (Unlisted)](https://youtu.be/ZufbuQ5LFoI)

**Phase II (Written Proposal)**<br>
[collab_phase2.pdf](https://github.com/TCNJ-degoodj/cab-project-6/files/11354463/collab_phase2.pdf)

**Phase III (The Database Model Explained)**<br>
[collab_phase3.pdf](https://github.com/TCNJ-degoodj/cab-project-6/files/11354464/collab_phase3.pdf)

**Phase IV (Final Report)**<br>
[collab_phase4.pdf](https://github.com/TCNJ-degoodj/cab-project-6/blob/main/docs/collaborative/(Group%20Project)%20Phase%20IV%20Final%20Submissions%20%E2%80%93%20Video%20and%20Writing%20-%20Madison%20Bavosa%2C%20Kristen%20Libonati%2C%20Emmanuel%20Pasteur%2C%20EJ%20Gasataya%2C%20Jessica%20Malek%20.pdf)

Note: The Phase IV Report consists of all the changes made from the **previous phases, such as the Use Case Diagram, project description, and Use Case Descriptions.**<br>

**Phase IV (Final Video Proposal)**<br>
[Youtube Link (Unlisted)](https://youtu.be/ZFIUV1EisJU)

### CSC315 Documents
**Phase III (Elaboration: Database Model)**<br>
[csc315_phase3.pdf](https://github.com/TCNJ-degoodj/cab-project-6/files/11354475/csc315_phase3.pdf)

**Phase IV (Elaboration: Database Design)**<br>
[csc315_phase4.pdf](https://github.com/TCNJ-degoodj/cab-project-6/files/11354476/csc315_phase4.pdf)

**Phase VII (Final Project Report)**<br>
<<Add by May 5, 11:59 pm>>

## Project Background
The goal of this project is to promote sustainability in municipalities in New Jersey. We gathered specific datasets from Sustainable Jersey such as greenhouse gas (GHG) emissions, vehicle miles traveled (VMT), and EV consumption per municipality. Using this information, we planned to design a web application in which users can find the municipalities that correspond with certain conditions. For example, the user can make a query for GHG emissions that contains the min and max range of the total GHG emitted (in metric tons of carbon dioxide), and the query will return the list of municipalities that fall within the GHG range. The same concept also holds when making queries for VMT.

By default, the query will list the municipalities with high GHG/VMT usage, with additional column headers that list the number of EVs in that area (relative to the number of personal vehicles owned in that area). 

## Observations
We have realized that most of the EV percentages (the ratio between the number of personal EVs owned vs. the total number of personal vehicles owned in the municipality) are relatively low. However, we realize that the reason why these percentages are low can come from a variety of factors, such as the average cost of living in each municipality, and the costs needed to produce an EV in that area. This was out of the scope of our proposal, but we do see these factors.