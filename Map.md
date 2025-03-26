This page goes over the map file.
# General Layout
The layout of the page can be broken up into 4 parts:
1. Setup (Imports, useStates, useEffects, and helper functions)
2. The MapView
3. The Calculator Modal
4. The Create Sale Modal
## Setup
The top of the file is also subdivided into parts.

First, there's the Imports. The relevant libraries for this page are `react-native-maps`, which provides the map view, and `expo-location`, which provides functionality for getting the user's location and for reverse geocaching (more on that later). After that, there's some styling boilerplate, see the styling page for an explanation on that. 

Next, are useStates and a useEffect for **getting the user's location**
- the useEffect asks for the user's permission, then if given sets the latitude and longitude vars to the user's lat and long. otherwise, it defaults to Ruston.
- see the `react-native-maps` documentation for an explanation of latDelta and lngDelta;
- also worth noting is the helper function `getLatLong(address:string)`, which is an async function that takes an address written out, and returns the latitude and longitude of that address

After that are useStates, useEffects, and interfaces used in making a new sale and grabbing sales from the DB

Then, there are the helper functions that are used throughout the app.

## Map View

