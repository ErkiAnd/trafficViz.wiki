# Traffic Visualization

## Global controls
In the lower-left corner of the application, the user can set _Start time_ and _Time span_, as well as turning on _Automatic step_ which will increment _Start time_ by _Time span_ every second while it is turned on. The settings are global, thus any data showed on the map or in the graph section will be within the given time frame. On each side of _Time span_ are controls to manually skip back- or forward by the amount of time given by _Time span_.

## Map Component
In addition to zoom and scroll controls provided by leaflet.js, the map has two custom control buttons, _Intersections_ and _Events_. Which will toggle visibility on/off for intersections and events, respectively.

![Intersection marker, week example](https://github.com/ErikAndersen81/trafficViz/blob/master/wiki/controlcomponent.png)

### Intersection
The intersection icons depend on the setting in _Time span_. When set to 'week', the intersection icon will appear as a radial chart with seven slices corresponding to the days of the week.

![Intersection marker, week example](https://github.com/ErikAndersen81/trafficViz/blob/master/wiki/radialweek.png)

When _Time span_ is set to 'day' The radial chart will have 24 slices in two concentric circles of 12 slices each. The slices in the inner circle represent the hours from 00:00 to 12:00, while the slices in the outer circle represent 12:00 to 24:00.

![Intersection marker, 24h example](https://github.com/ErikAndersen81/trafficViz/blob/master/wiki/radialday.png).

Clicking an intersection marker will display details about it in the graph component.
### Events
There are currently three different types of events; tweets by emergency service 112, railway disturbances, and cultural events. They are marked A, T, and E, respectively.

![Different types of events in The Hague](https://github.com/ErikAndersen81/trafficViz/blob/master/wiki/events.png).

Hovering over icon the with the cursor will display further information depending on the type of event.
## Graph component
The graph component is located in the upper-right corner. Here, a graph for each selected intersection will be displayed. Hovering the cursor over the graph will display details about that specific measurement. There are currently three options for the type of data to show, namely, 'mean', 'median' and 'aggregated'. By default the data showed is aggregated, i.e. the data from each lane in the intersection is summed up instead of showing the data for each lane separately. Selecting the 'mean'/'median' option will show the mean/median calculated on a weekly basis, i.e. the mean of Thursday at 12:00 is the mean of all measurements on Thursdays at 12:00.

![Intersection marker, week example](https://github.com/ErikAndersen81/trafficViz/blob/master/wiki/graphcomponent.png)