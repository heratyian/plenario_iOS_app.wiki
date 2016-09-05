# App Design Document

## App Design

### Objective

Create an application where users can view Chicago civic data after selecting a viewable map area, specifying a dataset, and setting a timeframe.

### Audience

The app is mainly targeted towards Chicago residents who might use it to learn more about the daily happenings in their city.

### Experience

Users will open the app to a map view. The user must specify the dataset (crime, red light camera tickets, red light camera locations, speed camera locations, 311 service requests, ordinance violations, landmarks, building permits, and/or food inspections. The user may also specify a timeframe (starting and end date) to populate data. The app will populate the map view with annotations at the geolocation of each data point. The user can then tap an annotation for a detail view.


***

## Technical

### Screens
* Map Screen (populate with data point annotations)
* Settings Screen (select dataset, timeline, and customize query)

### External Services
* plenar.io (http://plenar.io/) a spatio-temporal API with Chicago civic data

### Views, View Controllers, and Other Classes
* Views
* View Controllers
    * MapViewController
    * SettingsViewController
    * DataPointDetailViewController
* Other Classes

### Data Models
* Plenario
    * PlenarioClient
        * Constants
        * Convenience Methods
    * PlenarioDataPoint (Struct)
        * Contains all the data for each data point

***

## MVP Milestones
* Build out app architecture with Plenario data model
* Query crime dataset in plenar.io API with dynamic geojson parameter
* Tap annotation to see dataPointDetailViewController
* Build out app for use with Chicago crime dataset
* Add timeline parameter
* Search map for locations and landmarks in the city
* Color code annotations for data types
    * red = violent crime
    * green = 311 request
    * blue = non-violent crime
* Improve UI

***

## Mockups
![ScreenShot](https://github.com/heratyian/plenario_iOS_app/blob/master/screenshots/plenario-populated.png)
![ScreenShot](https://github.com/heratyian/plenario_iOS_app/blob/master/screenshots/plenario-formatting.png)
![ScreenShot](https://github.com/heratyian/plenario_iOS_app/blob/master/screenshots/plenario-timeline.png)