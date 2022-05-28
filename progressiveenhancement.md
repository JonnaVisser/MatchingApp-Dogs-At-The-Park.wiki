# Progressive enhancement
In my feature I will focus on location. That's why I choosed to do a map as a progressive enhancement. So, if Javascript is working the client will see a map where it's possible to go to one of the parks, where you can find dog buddies. If Javascript is not working the client can still go to one of the parks with the dog buddies, but the client will then not see the map but just a dropdown menu with the park. 

## The map
### So, if Javascript is working the client will see this map. 
<img src="./Photos/javascript-on.jpg" width="500">


## Dropdown Menu
### When Javascript is not working the client will see this dropdown menu with the parks.

<img src="./Photos/javascript-off.jpg" width="500">

## The Code
To make it happen that the map is visible when Javascript is working and that te dropdown is visible when Javascript is not working I used the following code:

```html
<div id="map" class="hidden" style="height:680px;"></div>

<div id="dropdown" >
    <button class="dropbtn">Kies jouw park</button>
    <div class="dropdown-content">
        <a href="overzicht?park=Vondelpark">Vondelpark</a>
        <a href="overzicht?park=Oosterpark">Oosterpark</a>
        <a href="overzicht?park=Westerpark">Westerpark</a>
    </div>
    </div>
```

```css
 .hidden {
    display: none;
 }
```

```js
window.onload = function (event) {
document.querySelector('#dropdown').classList.add('hidden');
document.querySelector('#map').classList.remove('hidden');
}
```

Because me feature focus on location, I searched for a progressive enhancement for that aspect. In my feature there will be a list with dog buddies in your neighbourhood. To make this better with JavaScript, my progressive enhancement will show a actual map with the dog buddies in your neighbourhood.

<img src="./Photos/map-enhancement.jpg">

## Choices
For this enhancement I will use leaflet and the Geolocation API. Leaflet is for making the map and the Geolocation API calculates the distances from your own location.
<img src="./Photos/leaflet.jpg">
<img src="./Photos/geolocation.jpg">

#### Resources
* https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
* https://leafletjs.com/
* https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction
* https://github.com/public-apis/public-apis


