# Extending graph options
Real-Time Charts uses Plotly Express to visualize graphs. Currently, three basic graph types are supported: line plots, bar charts and scatter plots.

## How graphs are created and stored.

Graphs are managed with two Dash components within `rtc_main.py`:

1. `graph_configs_store` stores the X and Y variable mappings for each graph.
2. `dynamic graph components` are created whenever the user creates a new graph, using a unique index for automatic updating through a dynamic callback.

When the app is launched, the following events happen during the creation of a new graph:

1. The user selects their X and Y variables and graph type from the dropdown menu.
2. The user clicks the "Add graph" button
3. The `add_delete_graph` callback is triggered, creating a new graph with a unique id
4. After the callback, the graph configuration is stored in `graph_configs_store` to be used whenever RTC retrieves new data through the `retrieve_data` callback.
5. Additionally, the graph itself is added to the `graph_content_area` html Div.

## Adding new graph types

### Step 1: Extend the `dropdown_graph_type` dropdown menu with your graph.

In `rtc_main.py`, locate the graph type dropdown Dash component and include a new option, the label being the option the user reads within the app and the value being the id you attach to the app:

```dcc.Dropdown(
    id='dropdown_graph_type',
    options=[
        {'label': 'Line plot', 'value': 'line'},
        {'label': 'Bar chart', 'value': 'bar'},
        {'label': 'Scatter plot', 'value': 'scatter'},
        # Add your new graph type here
        {'label': 'Your Graph Type', 'value': 'your_graph_type'}
    ],
    value='line'
)
```

### Step 2: Implement the graph type in the `add_delete_graph` callback function

Within `add_delete_graph`, add your graph type to the conditional statement with your Plotly Express graph type:

```if graph_type == 'line':
            fig = px.line(data, x=x, y=y)
            graph = dcc.Graph(id={'type': 'dynamic_graph', 'index': n_clicks}, figure=fig)
        elif graph_type == 'bar':
            fig = px.bar(data, x=x, y=y)
            graph = dcc.Graph(id={'type': 'dynamic_graph', 'index': n_clicks}, figure=fig)
        elif graph_type == 'scatter':
            fig = px.scatter(data, x=x, y=y)
            graph = dcc.Graph(id={'type': 'dynamic_graph', 'index': n_clicks}, figure=fig)
        elif graph_type == 'your_graph_type':
            # Implement your custom graph here
            fig = px.your_plotly_function(data, x=x, y=y)
            graph = dcc.Graph(id={'type': 'dynamic_graph', 'index': n_clicks}, figure=fig)
```