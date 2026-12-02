### Purpose
This module provides functions to calculate the position of the sun as seen by an observer at a given location and time, using the SunCalc library.

### Functions
#### getSunPosition
* **Parameters**: 
  + `date`: The date and time for which to calculate the sun position.
  + `lat`: The latitude of the observer's location in decimal degrees.
  + `lng`: The longitude of the observer's location in decimal degrees.
* **Return Value**: A `SunPosition` object with `azimuthDeg` and `altitudeDeg` properties.
* **Side Effects**: None

#### getSunTimes
* **Parameters**: 
  + `date`: The date for which to calculate the sun times.
  + `lat`: The latitude of the observer's location in decimal degrees.
  + `lng`: The longitude of the observer's location in decimal degrees.
* **Return Value**: A `SunTimes` object with `sunrise`, `solarNoon`, and `sunset` properties.
* **Side Effects**: None

### Usage Example
```typescript
const date = new Date();
const lat = 37.7749; // San Francisco
const lng = -122.4194;
const sunPosition = getSunPosition(date, lat, lng);
console.log(`Sun azimuth: ${sunPosition.azimuthDeg}°, altitude: ${sunPosition.altitudeDeg}°`);
const sunTimes = getSunTimes(date, lat, lng);
console.log(`Sunrise: ${sunTimes.sunrise}, solar noon: ${sunTimes.solarNoon}, sunset: ${sunTimes.sunset}`);
```