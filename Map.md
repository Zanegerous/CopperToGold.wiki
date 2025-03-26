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
The map is very simple. This is what it looks like:
```js
       <MapView
        style={styles.map}
        region={{
          latitude: lat,
          longitude: lng,
          latitudeDelta: latDelta,
          longitudeDelta: lngDelta,
        }}
        showsUserLocation={true}
        showsMyLocationButton={true}
      >
        {savedMapList.map((marker, index) => (
          <Marker
            key={index}
            coordinate={marker.latlong}
            title={marker.title}
          />
        ))}
      </MapView>
```
It is a MapView component that takes a `region` prop for where the map currently is. The MapView has one child, a Marker component, that renders a list of markers on the map from the savedMapList useEffect.

## Calculator
The calculator consists of a button that opens a modal which contains a calculator.

## Sale Creation
Sale Creation consists of a "+" button that opens a modal to allow users to register a new sale. It has the following fields:
* Sale Name- name of the sale, required
* Addresses Stuff:
    * Street Address - the address, required
    * Suite/Apt - a secondary address, *not* required
    * City - the city, required
    * State - state you live in, required. Currently a text input, in the future will be changed to a drop-down menu
    * Zip Code - your zip code, required
* Dates: these are both currently text inputs. In the future, they will be changed to date-time pickers
    * Start Date - the day your sale starts, required.
    * End Date - the day your sale ends, required
* Details: any extra details about the sale, not required
* Website: if the sale is listed on a website (i.e. estatesale.net), user can put the link to it here. not required

Once the user has filled out the forms, they can press the button "List your sale!" and it will be listed. Alternatively, they can press the cancel button and it will close the modal and remove the information.

