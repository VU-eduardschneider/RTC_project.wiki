Welcome to the RTC_project wiki!

Real-Time Charts (RTC) is a program developed for a Master's thesis on self-adaptive systems. The idea of the thesis was to create a tool that can assist in visualising results of experiments regarding self-adaptive artefacts in real time. The end result is RTC, a Plotly Dash app that has several connector types to connect to various data sources, as well as the ability to add & remove different graphs while an experiment is running.

In addition to providing visualization and connection capabilities, RTC was created to be extendable. What this means is that users can add their own connection types and graph types to the program to satisfy their requirements for data ingestion and visualization.

This wiki is composed of the following pages:

**General functions** - An overview of the different components of RTC, how RTC works, and how these different components are related to each other. This section is important to understand in order to extend RTC with new connector types and graph options, as the decorators within Plotly Dash function using triggers on Dash objects.

**How to extend connector types** - A guide for creating new connector types for connecting to a specific data source.

**How to extend graph options** - A guide for creating new graph options in RTC. 

**Folders** - A brief overview of the different folders in this Github repo and their functions, some of which related to the Master's thesis this project was built for.
