### RTC uses Plotly Dash
RTC uses Plotly Dash as its main module. Plotly Dash is a Python module used to create web applications using Python. It uses Dash components as building blocks to construct the web app. These components are either visual elements, interactive elements (e.g., buttons), or background elements (e.g., variables which store information). 

The main method these elements are updated and changed is through callback decorators. When a user or the web app interacts with a Dash component, the associated callback is triggered. This callback decorates the associated function with values from the Dash components specified in the callback, and return values into other specified Dash components. For example, the user can select a specific connection type from a dropdown menu within RTC. Whenever the user selects a different connection type, the input fields may change. In this case, a callback is triggered the moment the value of the dropdown is changed, and the associated function returns the correct input fields to generate that specific connection.

### Two stages

RTC has two stages in which the user interacts with the web application. The first stage is establishing a connection to an outside source. In this stage, the user selects a connection type and enters the correct connection information into the displayed input fields. The user can also select how often RTC should retrieve data (the standard is every second). Once the user is happy with their selection, they can press the connect button, which leads RTC into the second stage. The moment the user clicks on this button, all information they have input about the connection is saved in a connection configuration Store object which RTC uses to establish a connection to the external data source.

In the second stage, a new section is created for the user to select what type of graph they wish to add which displays the data from the connection they generated. In this section, they can select the graph type and what values should be displayed on the X and Y-axis. In the meanwhile, an Interval Dash object is triggered to begin ticking in the background. This object ticks every user-specified interval. Whenever this object ticks, RTC retrieves data from the created connection which it stores in a Store object. Whenever a new data is stored in this object, RTC will update the selectable items for the dropdown menus which allow the user to select an X and Y-variable.

If the user has created any graphs, these graphs will also update the moment new data is stored in the Store object using an 'update_data' callback. It is through this cycle and change of events that make up the main functionality of RTC: 

1. The Interval ticks (ticks = ticks + 1) 
2. The updated tick value triggers the callback for retrieving data. 
3. The callback retrieves data, updates the X and Y variables that the user can select, and stores the retrieved data in a Store object.
4. The new data in the Store object triggers the callback function to update every existing graph.

