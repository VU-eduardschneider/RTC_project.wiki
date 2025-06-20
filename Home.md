Welcome to the RTC_project wiki!

Real-Time Charts (RTC) is a [Plotly Dash](https://plotly.com/examples/) app developed for a Master's thesis on self-adaptive systems. The idea of the thesis was to create a tool that can assist in visualising results of self-adaptive artefacts and experiments in real time. RTC is the result of the thesis, a web app which utilizes data connectors to continuously ping for data from various sources and automatically updates any user-generated graphs as long as the connection is open.

In addition to providing visualization and connection capabilities, RTC was created to be customizable. Users can program their own data connection types and graph types into RTC to adapt RTC to their requirements and environments. As long as RTC receives JSON-like data through a connection function, the app can automatically update its Plotly Express graphs accordingly.

Within this wiki, you will find the following pages:

**General functionality** - A brief explanation on how Plotly Dash works and how RTC generally functions 'under the hood.'

**How to extend connector types** - A guide for creating new connector types for connecting to a specific data source.

**How to extend graph options** - A guide for creating new graph options in RTC. 

**Folders** - A brief overview of the different folders in this Github repo and their functions.
