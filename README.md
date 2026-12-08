# OSM & PostGIS Spatial Analysis

**Student:** Autumn Achey
**Course:** GIST 604B – Open Source GIS
**Module:** M5 - OSM & PostGIS Spatial Analyis
**University of Arizona**

## Project Description
This project focuses on developing a complete spatial analysis workflow using OpenStreetMap (OSM), PostGIS, and Python.

## Tools and Technologies
- PostGIS
- OpenStreetMap
- Python

## What I Did
- Setup a terminal in Codespaces
- Setup OSM and PostGIS Workflow
- Explored and ran spatial SQL queries
- Ran SQL Queries in analysis notebook
- DIY analysis for a different area of interest

## How to View / Run
1. Start the PostGIS Container:

    Open a terminal in GitHub Codespaces and run docker compose up -d, verify port 5432

2. Build and Run the Setup Workflow:

    Navigate to notebooks/setup_osm_postgis.ipynb to develop the database and setup functions. Implement the resusable function in src/setup_osm_postgis.py

3. Explore Spatial SQL in VS Code:

    Open the PostgreSQL explorer, add a connection (localhost, port 5432, user postgres, password postgres, database arizona, displayname az-connection), open the .sql files in sql/arizona, select lines, and run queries

4. Execute Queries in the Analysis Notebook:

    Open notebooks/osm_postgis_queries.ipynb to read and execute the SQL files through Python

5. Run New AOI Analysis:

Duplicate notebooks/osm_postgis_queries.ipynb

## Repository Structure
- SQL folder: includes all necessary SQL queries and walkthroughs
- Notebooks folder: contains all notebooks necessary to run completed workflows
- Src folder: setup information
