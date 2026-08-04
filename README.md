# SunBurst Chart Dashboard

![SunBurst Chart Dashboard](sunBurstChartDashboard-darkGold.png)

This demo application belongs to the set of examples for LightningChart JS, data visualization library for JavaScript.

LightningChart JS is entirely GPU accelerated and performance optimized charting library for presenting massive amounts of data. It offers an easy way of creating sophisticated and interactive charts and adding them to your website or web application.

The demo can be used as an example or a seed project. Local execution requires the following steps:

-   Make sure that relevant version of [Node.js](https://nodejs.org/en/download/) is installed
-   Open the project folder in a terminal:

          npm install              # fetches dependencies
          npm start                # builds an application and starts the development server

-   The application is available at _http://localhost:8080_ in your browser, webpack-dev-server provides hot reload functionality.


## Description

A Sunburst Chart dashboard displaying simulated regional product sales data.

The `SunBurstChart` provides a hierarchical drill-down interface, allowing users to navigate through multi-level data segments including Region, Category, and Subcategory. This example utilizes a `viewchange` event listener to identify the selected node's path, enabling the application to interpret the user's focus within the radial hierarchy and filter the dataset accordingly.

Below and beside the primary visualization, several additional components visualize the filtered data:
- KPI Panel displaying Total Revenue, Total Profit, Total Orders, and Average Order Value.
- `ChartXY` with two Y-axes to visualize Monthly Revenue vs. Profit trends.
- Vertical `BarChart` comparing Revenue and Profit across major product categories.
- Horizontal `BarChart` highlighting the TOP5 Subcategories by Revenue.

The peripheral charts dynamically update to reflect the currently selected node in the Sunburst Chart.

Original data source: [Product Sales Dataset 2023-2024](https://www.kaggle.com/datasets/yashyennewar/product-sales-dataset-2023-2024/data).
The data has been restructured to support hierarchical visualization and to simulate realistic regional sales variances.

## API Links

* [SunBurst Chart]
* [Chart XY]
* [Axis XY]
* [Bar chart]
* [Cursor Formatter]


## Support

If you notice an error in the example code, please open an issue on [GitHub][0] repository of the entire example.

Official [API documentation][1] can be found on [LightningChart][2] website.

If the docs and other materials do not solve your problem as well as implementation help is needed, ask on [StackOverflow][3] (tagged lightningchart).

If you think you found a bug in the LightningChart JavaScript library, please contact sales@lightningchart.com.

Direct developer email support can be purchased through a [Support Plan][4] or by contacting sales@lightningchart.com.

[0]: https://github.com/Arction/
[1]: https://lightningchart.com/lightningchart-js-api-documentation/
[2]: https://lightningchart.com
[3]: https://stackoverflow.com/questions/tagged/lightningchart
[4]: https://lightningchart.com/support-services/

© LightningChart Ltd 2009-2026. All rights reserved.


[SunBurst Chart]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/SunBurstChart.html
[Chart XY]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/ChartXY.html
[Axis XY]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/Axis.html
[Bar chart]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/BarChart.html
[Cursor Formatter]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/types/CursorFormatter.html

