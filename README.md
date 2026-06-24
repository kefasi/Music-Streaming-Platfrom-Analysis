# Music Streaming Analytics Dashboard

## Project Overview

The **Music Streaming Analytics Dashboard** is an end-to-end data analytics project that explores user listening behaviour, track performance, and audio characteristics within a music streaming platform. Python was used for data preparation and feature engineering, while Power BI was used to build an interactive dashboard that transforms millions of listening interactions into actionable business insights.

By integrating user listening history with detailed track metadata, this project demonstrates how data analytics can support strategic decision-making in the music streaming industry.

---

## Business Problem

Music streaming platforms generate millions of listening interactions every day. Understanding which artists, tracks, genres, and audio characteristics drive user engagement enables businesses to improve recommendation systems, optimise promotional campaigns, and enhance the overall listening experience.

This project answers the following business questions:

* Which artists and tracks generate the highest listening activity?
* Which genres contribute most to platform engagement?
* How do users interact with music across the platform?
* Which audio characteristics are associated with successful tracks?
* What insights can support better business decisions?

---

## Project Objectives

* Analyse user listening behaviour across millions of listening interactions.
* Identify the most popular artists, tracks, and genres.
* Investigate relationships between audio characteristics and listening activity.
* Develop an interactive Power BI dashboard for business decision-making.
* Generate actionable business recommendations from the analysis.

---

## Dataset

The project combines two publicly available Spotify datasets.

### Music Information Dataset

Contains metadata describing individual tracks, including:

* Track ID
* Track Name
* Artist
* Genre
* Release Year
* Duration
* Danceability
* Energy
* Loudness
* Acousticness
* Instrumentalness
* Speechiness
* Liveness
* Valence
* Tempo

### User Listening History Dataset

Contains user interaction records, including:

* User ID
* Track ID
* Play Count

The datasets were merged using **Track ID**, enriching user listening history with detailed track metadata.

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Power BI
* DAX
* Jupyter Notebook
* Git
* GitHub

---

## Data Preparation

Before analysis, the datasets underwent several preprocessing steps.

### Data Cleaning

* Removed duplicate records.
* Validated and corrected data types.
* Investigated missing values.
* Converted track duration from milliseconds to minutes.
* Standardised column names.

### Data Integration

* Merged listening history with track metadata using **Track ID**.
* Created a unified dataset for analysis and dashboard development.

---

## Feature Engineering

Several new features were created to improve business analysis.

* Song Length Category
* Engagement Level
* Energy Level
* Danceability Level
* Explicit Label
* Popularity Level
* Track Duration (Minutes)

These engineered features provided additional dimensions for analysing user behaviour and music performance.

---

# Dashboard

## Executive Overview

The Executive Overview provides a high-level summary of platform performance through key performance indicators and streaming activity.

### KPIs

* Total Plays
* Total Users
* Total Tracks
* Total Artists

### Visualisations

* Music Releases by Year
* Top Artists by Total Plays
* Top Tracks by Total Plays
* Genre Distribution

> **Dashboard Screenshot**

![DASHBOARD](images/PG1.PNG)

---

## Music Performance

This dashboard explores how music performs across the platform by analysing artist success, track popularity, and genre performance.

### Visualisations

* Top Artists by Popularity
* Track Popularity Distribution
* Genre × Energy Matrix
* Popularity Analysis

> **Dashboard Screenshot**

*(Insert Music Performance image here)*

---

## User Behaviour

The User Behaviour dashboard examines how listeners interact with music on the platform.

### Visualisations

* Average Plays per Track by Genre
* User Engagement Distribution
* Total Plays by Song Length
* User Engagement KPIs

> **Dashboard Screenshot**

![USER BEHAVIOR](images/PG2.PNG)

---

## Audio & Track Characteristics

This dashboard investigates how audio characteristics influence listening behaviour.

### Visualisations

* Total Plays by Energy Level
* Total Plays by Danceability Level
* Average Track Duration by Genre
* Explicit vs Clean Tracks
* Average Track Popularity by Genre

> **Dashboard Screenshot**

![AUDIO CHARACTERISTICS](images/PG3.PNG)

---

## Key Findings

The dashboard revealed several valuable business insights.

* The platform generated approximately **26 million listening events** across a large catalogue of music.
* Listening activity is concentrated among a relatively small number of artists and tracks, indicating that successful content contributes disproportionately to overall engagement.
* Most users fall within the **Regular Listener** engagement category, suggesting consistent platform usage.
* Medium-length tracks receive the highest listening activity compared to shorter or longer songs.
* Medium and high-energy tracks consistently generate higher listening activity.
* Moderately danceable songs outperform tracks with very low danceability.
* Audio characteristics provide useful indicators of listener preferences and can strengthen recommendation systems.

---

## Business Recommendations

### Promote High-Performing Artists

Artists already generating strong organic streaming activity should receive increased editorial playlist placements, homepage visibility, and targeted promotional campaigns. Amplifying existing momentum is likely to maximise engagement and increase overall streaming activity.

### Improve Recommendation Systems

Recommendation algorithms should combine user listening history with audio characteristics such as energy, danceability, and valence to deliver more relevant and personalised music recommendations.

### Optimise Playlist Curation

Since medium-length tracks receive the highest listening activity, playlist strategies should prioritise a balanced selection of songs within this duration range to encourage longer listening sessions.

### Support Emerging Artists

Introduce emerging artists with audio characteristics similar to successful tracks through curated playlists and personalised recommendations to increase discovery while maintaining user engagement.

### Leverage Genre Insights

Genres demonstrating consistently strong engagement should receive greater editorial support and be prioritised in seasonal campaigns and featured playlists.

---

## Future Improvements

Potential extensions to this project include:

* Content-Based Recommendation Systems
* Collaborative Filtering
* User Segmentation
* Listening Trend Forecasting
* Predictive Analytics
* Real-Time Streaming Dashboards
* Artist Performance Prediction

---

## Conclusion

This project demonstrates how combining user listening history with detailed track metadata can generate meaningful business intelligence for a music streaming platform. The dashboard identifies trends in user engagement, artist performance, genre popularity, and audio characteristics, providing stakeholders with insights to improve recommendation systems, optimise promotional strategies, and enhance the overall listening experience.

The project also establishes a strong foundation for future machine learning applications, including personalised recommendation systems and predictive analytics.

---

## Author

**Kefasi Vurumu**

**Data Science & Analytics Portfolio**
