---
summary: Radar Chart widget in OutSystems Developer Cloud (ODC) lets you add multiple series types, data points, and area styling to screens in ODC Studio.
tags:
  - Data
  - Front-End
  - OutSystems UI
  - Screens
  - UI
  - Widgets
locale: en-us
guid: 0b784bc9-f546-41e5-9c30-832253c5bc6e
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=10550-16
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - apply
topic:
  - configure-radar-chart
isautopublish: true
---

# Radar chart

<div class="info" markdown="1">

Applies to the OutSystems UI framework only.

</div>

This example shows how you can create a simple Radar Chart with multiple series types.

1. From the Toolbox, drag the **Radar Chart** widget to the Screen.

    ![Screenshot showing the Radar Chart widget being dragged to the screen in the design interface](images/chartradardrag-ss.png "Dragging the Radar Chart Widget")

1. On the **Properties** tab, click **[+]** to expand the **DataPointList** property.

    ![Screenshot depicting the expansion of the Data Point List property in the properties tab](images/chartradar-expand-ss.png "Expanding the Data Point List Property")

1. Click **+[0]** and set the **Label** and **Value** properties using [fixed data](data.md#populate-your-chart-with-fixed-data) or [variable data](data.md#populate-your-chart-with-variable-data).

    This example uses fixed data. These properties define the first data point. Each data point corresponds to a point on the radar chart.  

    ![Screenshot illustrating how to set the label and value for a data point in the Radar Chart](images/chartradar-datapoint-ss.png "Setting a Data Point")

1. Set the **SeriesName** property.

    ![Screenshot showing the Series Name property being set in the Radar Chart configuration](images/chartradar-seriesname-ss.png "Setting the Series Name")

1. To add more data points, repeat steps 2 and 3.

    ![Screenshot demonstrating how to add additional data points to the Radar Chart](images/chartradar-extra-datapoints-ss.png "Adding More Data Points")

1. To customize a Series, in the AddOns placeholder, click **SeriesStyling** and on the **Properties** tab, set the **SeriesName** property to the Series you want to customize (in this example, Series 3).

    ![Screenshot of the SeriesStyling option being selected to customize a series in the Radar Chart](images/chartradar-customize-series-ss.png "Customizing the Series")

1. To customize the Series type, on the **Properties** tab, set the **SeriesType** to **Entities.SeriesType.Area**. This sets the Series type to Area.  

    ![Screenshot showing the Series Type property set to Area in the Radar Chart properties tab](images/chartradar-series-type-ss.png "Setting the Series Type")

After following these steps, you can publish your module:

![Screenshot of the completed Radar Chart with multiple series types and Area series styling](images/chartradar-result-ss.png "Radar Chart Final Result")

## `MaxValue` of the `X-axis` on a radar chart

On a radar chart, the X-axis is circular. When you add the **ChartXAxis** add-on to a radar chart, its **MaxValue** property sets the number of slots around the circle, not the last category shown as on a Line, Column, Bar, or Area Chart.

The chart draws the categories as follows, depending on the **MaxValue** you set:

* `0`, the default: the chart sizes the axis to the data and draws one spoke per category.
* A value equal to the number of categories: the chart draws the categories evenly around the circle.
* A value higher than the number of categories: the chart adds empty slots after the last category. For example, with 6 categories and a MaxValue of 7, the Radar Chart has 7 slots and one is empty.
* A value lower than the number of categories: from OutSystems Charts v3.13.1, the chart ignores the value and draws one spoke per category.

On a Line, Column, Bar, or Area Chart, MaxValue is the last position shown, so the same value leaves one more empty position than on a Radar Chart. With 6 categories and a MaxValue of 7, a Line Chart shows 8 positions and two are empty, while the Radar Chart has 7 slots and one is empty. This is expected: the Radar Chart closes the circle, so the position at MaxValue is the same as the first category.

This behavior applies to text categories. On a numeric or datetime X-axis, **MaxValue** is the maximum value shown, as on the other charts. A maximum set through the Charts extensibility, with the **SetHighchartsXAxisConfigs** client action and the Highcharts `xAxis.max` property, is sent to Highcharts as-is. For more information, refer to [Charts extensibility](chart-intro.md#apis).
