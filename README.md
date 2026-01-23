# Data-Analysis-and-Visualization
Flight network data visualization for Australia, USA, China and UK 
# Air Network Analysis Workflow

This notebook performs a comprehensive analysis of air transportation networks across Australia, China, the United States, and the United Kingdom. The workflow involves data loading, cleaning, network graph construction, and various centrality and structural analyses.

## Workflow Steps:

1.  Data Loading and Initial Preparation
    *   Loads `Airports.csv` and `Flight Data.xlsx` into pandas DataFrames.
    *   Filters airports to include only the target countries: Australia, China, United States, and United Kingdom.
    *   Processes flight routes to include only domestic flights within these countries and enriches route data with origin/destination country and airport coordinates.
    *   Identifies and counts unconnected airports for each country, providing insights into isolated regions within the air network.

2.  Network Graph Creation
    *   Constructs an undirected `networkx` graph for each country's domestic air network.
    *   Nodes represent airports, and edges represent routes, weighted by the 'Weight' column (number of flights).

3.  Network Centrality and Structure Analysis
    *   **Weighted Degree Distribution:** Calculates and visualizes the weighted degree for each airport, indicating traffic volume and identifying major hubs.
    *   **Betweenness Centrality:** Computes betweenness centrality for each airport to identify critical connector nodes that act as bridges within the network.
    *   **Degree Assortativity:** Calculates the degree assortativity coefficient for each network to understand mixing patterns (whether high-degree nodes connect with other high-degree nodes or low-degree nodes).
    *   **K-Core Decomposition:** Performs k-core decomposition to identify the most densely connected and resilient core communities within each network, revealing its hierarchical structure.

4.  Visualization
    *   Generates interactive Folium maps to visualize airports (colored by connectivity and sized by betweenness centrality) and routes for each country.
    *   Creates scatter plots to illustrate the relationship between weighted degree and betweenness centrality.
    *   Plots weighted degree distributions on a log-log scale to analyze scale-free properties.

## Key Findings (Overall Summary):

1. Scale-Free Networks: All four countries exhibit a scale-free network topology, meaning a few highly connected airports (hubs) dominate air traffic.
2. Hub-and-Spoke Architecture: The analysis consistently points to a hub-and-spoke model, with major hubs connecting primarily to smaller, less connected airports (disassortative mixing).
    *   China shows the strongest disassortativity, suggesting a highly centralized system.
    *   The UK has the least negative assortativity, indicating potentially more balanced connectivity among its airports.
3. Critical Intermediaries: Airports with high weighted degrees generally also possess high betweenness centrality, highlighting their dual importance as high-traffic destinations and critical connection points.
4. Resilient Core Structures: K-core decomposition reveals hierarchical and resilient network structures with deeply nested cores, ensuring connectivity even under stress. The U.S. network, in particular, demonstrates an exceptionally intricate and interconnected core.

This workflow provides a robust framework for understanding the complex dynamics and structural properties of national air transportation networks.
