# Using the Google Maps API

## Rendering Map using React

#### Requirements:
- [ ] Create or Login to your Google Cloud Account
- [ ] Create a new project inside the Google Cloud Dashboard
- [ ] Once created, enable Geocoding API, Maps Javascript API, and Places API
- [ ] Create an API key by going to the Credentials tab and press Create Credentials at the top
- [ ] Create a React App (IF APPLICABLE)
- [ ] Delete all unnecessary files if desired
- [ ] Install the `npm` packages below this checklist in the main React folder
- [ ] Create a `.env.local` file to store your Google API key as follows: `REACT_APP_GOOGLE_MAPS_API_KEY=<YOUR-KEY>`
- [ ] Make sure the following packages are properly installed!

- `npm install dotenv`

- `npm install react-cool-onclickoutside`

- `npm install @react-google-maps/api`

- `npm install use-places-autocomplete`

***

## Boiler Plate Code
#### App.js

```
import React from "react";
import { useLoadScript } from "@react-google-maps/api";
import Map from "./components/Map";

function App() {
   const { isLoaded } = useLoadScript({
      googleMapsApiKey: process.env.REACT_APP_GOOGLE_MAPS_API_KEY,
      libraries: ["places"],
   });

   if (!isLoaded) return <div>Loading...</div>;
   return <Map />;
}

export default App;
```
#### Map.js

```
import { useMemo, useCallback, useRef } from "react";
import { GoogleMap } from "@react-google-maps/api";

export default function Map() {
   const mapRef = useRef();
   const center = useMemo(() => ({ lat: /* NUMBER */, lng: /* NUMBER */ }), []);
   const options = useMemo(
      () => ({
         mapId: "/* MAP ID IF YOU CREATED A CUSTOM MAP */",
      }),
      []
   );
   const onLoad = useCallback((map) => (mapRef.current = map), []);

   return (
      <div className="mapContainer">
         <div className="mapControls">
            <h1>GOOGLE MAP BOILER PLATE</h1>
         </div>
         <div className="map">
            <GoogleMap
               zoom={10}
               center={center}
               mapContainerClassName="map-container"
               options={options}
               onLoad={onLoad}
            ></GoogleMap>
         </div>
      </div>
   );
}
```
**NOTE**: Create a CSS file for the Map component where you will need to give it a height and width for it to display.


***

## Creating a Search Box With Autocomplete/Suggestions (IN PROGRESS...)

***
References:

- https://www.npmjs.com/package/@react-google-maps/api
- https://www.npmjs.com/package/use-places-autocomplete
- https://www.npmjs.com/package/react-cool-onclickoutside
- https://developers.google.com/maps/documentation/javascript
- https://developers.google.com/maps/documentation/geocoding
- https://developers.google.com/maps/documentation/javascript/places


