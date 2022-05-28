# API
For my application I used 2 APIs. These APIs are completely in line with my theme location. 1 API is a web API and then other API is a public API.

## The Web API
The web API that I used is the Geolocation API. The Geolocation API allows the user to provide their location to web applications if they so desire. For privacy reasons, the user is asked for permission to report location information. 

### So, the client gets a pop-up with the question if he or she wants to share their location
<img src="./Photos/geolocation-part1.jpg">

### When the client allow to share their location than they will see a marker on the map at their location. 
<img src="./Photos/geolocation-allow.jpg">

### When the client block to share their location, he or she will get this pop-up:
<img src="./Photos/geolocation-block.jpg">

### The Code
This is the code I used to make this happen. With the function `navigator.geolocation.geCurrentPosition` I asked the client to share their location. If the client allows that the `var coords = [position.coords.latitude, position.coords.longitude];`is used. the `L.marker(coords).addTo(map);` makes the marker on the map. If the client choose to block their location the ` (err) => { alert` is used. This will give the pop-up with the message "You've denied access to your location. Don't worry, that's ok! ;) just choose a park to find dog buddies :)".
```js
    navigator.geolocation.getCurrentPosition((position)=>
    {
        var coords = [position.coords.latitude, position.coords.longitude];
        setTimeout(() => {
            map.invalidateSize(true);
            map.setView(coords, 15);
            L.marker(coords).addTo(map);
        }, 500);// this can potentially still not re-draw the map is the page load is too slow. It'd be better to hook this into some "dom completely loaded event" or something. But most of the time, this should work just
    }, (err) => { alert("You've denied access to your location. Don't worry, that's ok! ;) just choose a park to find dog buddies :)"); })
```

#### Resources
* https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
* https://leafletjs.com/
* https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction
* https://github.com/public-apis/public-apis