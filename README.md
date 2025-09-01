# Wildfire Analysis with Machine Learning

This project explores and analyzes a large dataset of wildfires in the United States, using machine learning techniques to gain insights into fire behavior and patterns.  
We applied both supervised and unsupervised models to predict fire characteristics and to discover hidden structures in the data.  

## Project Goals
- Predict wildfire **size** based on temporal, geographic, and contextual features.  
- Predict the **cause of wildfires** (e.g., lightning, arson, campfire, debris burning).  
- Detect **arson cases** (binary classification).  
- Apply **clustering (KMeans)** to find geo-temporal patterns of wildfires.  
- Visualize results with graphs, maps, and distributions.  

## Dataset
The dataset is based on the **FPA-FOD (Fire Program Analysis – Fire Occurrence Database)**, containing over **1.8 million wildfire records** across the US.  
Main features include discovery and containment dates, fire size, fire cause, latitude/longitude, and ownership information.  

## Models Used
- **Linear Regression** – tested for fire size prediction, performed poorly due to data complexity.  
- **Random Forest Regressor & Classifier** – handled non-linear patterns well, produced the best predictive performance.  
- **KNN Classifier** – tested for cause prediction, but struggled with large, high-dimensional data.  
- **Perceptron** – used for binary classification (arson detection), helped identify key influencing features.  
- **KMeans Clustering** – unsupervised grouping of wildfires by temporal and geographic patterns.  

## Tools & Libraries
- Python, Pandas, NumPy  
- Scikit-learn (machine learning models and preprocessing)  
- Seaborn & Matplotlib (visualizations)  
- Folium (interactive maps)  
- SQLite (data source)  

## Key Insights
- Random Forest models gave the most reliable predictions compared to simpler models.  
- Clustering revealed seasonal and spatial patterns of fire occurrence.  
- Data preprocessing (log transformations, geohash, cyclic features) was crucial for model performance.  
- The project highlighted both technical challenges and creative solutions, making it a valuable hands-on learning experience.  

## How to Use
1. Clone this repository:  
   ```bash
   git clone https://github.com/ShiraBrosh/Wildfire-Analysis.git
