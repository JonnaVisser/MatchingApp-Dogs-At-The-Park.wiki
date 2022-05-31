# API
For my application I used 2 APIs. These APIs are completely in line with my theme location. 1 API is a web API and then other API is a public API.

## The Web API
The web API that I used is the Geolocation API. The Geolocation API allows the user to provide their location to web applications if they so desire. For privacy reasons, the user is asked for permission to report location information. 

### So, the client gets a pop-up with the question if he or she wants to share their location
<img src="./Photos/geolocation-part1.jpg" width="500">

### When the client allows to share their location than they will see a map and there will also be a marker on their location. 
<img src="./Photos/geolocation-allow.jpg" width="500">

### When the client block to share their location, he or she will get a pop-up. After the pop-up there will not be a map but instead of that there is a drop-down menu with the parks.
<img src="./Photos/geolocation-block.jpg" width="500">

### The Code
*You can find the code in map.js:https://github.com/JonnaVisser/MatchingApp-Dogs-At-The-Park/blob/main/public/js/map.js*<br>
This is the code I used to make this happen. With the function `navigator.geolocation.geCurrentPosition` I asked the client to share their location. If the client allows that the `userCoords = [position.coords.latitude, position.coords.longitude];`is used.With this code the coordinates of the client will be shared. After allowing I start the function `redrawMap`. This function I will explain later with the public API. If the client chooses to block their location, they will get a pop-up with "You've denied access to your location. Don't worry, that's ok! ;) just choose a location from the dropdown instead :)" after that the function `disableMap` will start. Also, this function I will explain later. The last two rules of code I also used and explained in my Progressive Enhancement. So, for this event I did the same and make sure that the event listeners move on each reload to prevent multi-trigger behavior.
```js
function getUserLocationAndSetMap()
{
    // get user location + ask for permission. Upon denial, remove map, show dropdown
    navigator.geolocation.getCurrentPosition((position) =>
    {
        userCoords = [position.coords.latitude, position.coords.longitude];
        redrawMap();
    }, (err) =>
    {
        disableMap();
        alert("You've denied access to your location. Don't worry, that's ok! ;) just choose a location from the dropdown instead :)");
    });
}

// remove event listeners on each reload to prevent multi-trigger behavior
window.removeEventListener("load", getUserLocationAndSetMap)
window.addEventListener("load", getUserLocationAndSetMap)
```
## The Public API
For my Public API I decided to use Leaflet. With this API I can make a map. Leaflet is a open-source Javascript library for mobile-friendly interactive maps. Leaflet was very easy to use. I started to do the getting started guide that you can find on their website. With that I made the map on my web application. In this proces you also need mapbox for an acces token. The most difficult part from the process was that the map had to load the right way. I had to make sure that every event was in the right order so that everyting could load the right way. 

### So, this is the map I made with leaflet and mapbox:
<img src="./Photos/my-map.jpg" width="500">

### In this map I made polygons. These are the parks where the client can find the dog buddies. The client can click on these parks. 
<img src="./Photos/polygons.jpg" width="500">

### If the client allows his location with the web API a marker will be on the map with the location of the client. 
<img src="./Photos/geolocation-allow.jpg" width="500">

### The Code
*You can find the code in map.js:https://github.com/JonnaVisser/MatchingApp-Dogs-At-The-Park/blob/main/public/js/map.js*<br>
#### HTML
After I put the stylesheet and the script from leaflet in my head section, I put a <div> in my index.ejs on the place where I want my map. 
```html
<li>
    <div id="map" class="hidden" style="height:480px;"></div>
</li>
```
#### Javascript
*Find all the JS code for the map here: [map.js](https://github.com/JonnaVisser/MatchingApp-Dogs-At-The-Park/blob/main/public/js/map.js)*
I started to follow the starting guid on Leaflet and with this starting guid it was really easy to set up my map. The code here sets the map like the started guide told me to do. I set some coordinates for my map and put a zoom level. I also needed a acces token from mapbox to have the actuall map. `userCoords` is something I will use in my functions. 
```js
var userCoords = [52.336300948670285, 4.883351168595792];
var map = L.map('map').setView(userCoords, 13);
L.tileLayer('https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token={accessToken}',
    {
        attribution: 'Map data &copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, Imagery © <a href="https://www.mapbox.com/">Mapbox</a>',
        maxZoom: 18,
        id: 'mapbox/streets-v11',
        tileSize: 512,
        zoomOffset: -1,
        accessToken: 'sk.eyJ1Ijoiam9ubmEtdmlzc2VyIiwiYSI6ImNsM2hocG01bjFieHIzZXBya3ZyZGlzdHIifQ.JufH8HEp6qLJANvF9gsg-A'
    }).addTo(map);
```

In my web API I already mentioned two functions. the `redrawMap` function and the `disableMap` function. If the client answers my web API, so to share their location or not, one of this function wil fire. If the client allows to share their location the function `redrawMap` will be triggered. In this function the map will load again with a timeout with `setTimeout` set on 300ms. The location of the client will add in this function to the map with a marker and the map will show this place where the marker is placed. If the client blocks to share their location the `disableMap` function will be triggered. This function will delete the map and add the dropdown menu. This is the same as in my Progressive Enhancement. This function has also a timeout for 300ms. These timeouts make sure the page will load on the right way no matter how fast the page will load. 
```js
function redrawMap()
{
    console.log("redrawing map");
    setTimeout(() =>
    {
        map.invalidateSize(true);
        map.setView(userCoords, 15);
        L.marker(userCoords).addTo(map);
    }, 300);
}

function disableMap()
{
    console.log("removing map");
    setTimeout(() =>
    {
        map.setView(userCoords, 13);
        document.querySelector('#dropdown').classList.remove('hidden');
        document.querySelector('#map').classList.remove('hidden');
        document.querySelector('#map').classList.add('hidden');
    }, 300);
}
```

So, at last I had to make polygons around the parks where the client can find dog buddies. with `polygon.bindPopup("Ga naar Vondelpark")` I made a pop-up for every park. The pop-ups wil appear when the client clicks on the park. With the code `.addEventListener('click', e =>{window.location.href` I made it possible to click on the parks and go to the right page with dog buddies. 
```js
var polygon = L.polygon([
    [52.35636188129635, 4.854871821755217],
    [52.360101380791214, 4.8698913052360275],
    [52.35996929922463, 4.870050135716776],
    [52.36027840283789, 4.8712419354454735],
    [52.36021442613469, 4.871306143512158],
    [52.36092207353298, 4.8743550990709785],
    [52.360862225233625, 4.874807934909705],
    [52.360670297381965, 4.875375669394078],
    [52.36081888675934, 4.875618984173095],
    [52.36072808219986, 4.87592650703976],
    [52.36078173946248, 4.876186718678432],
    [52.36073014594192, 4.876595622682058],
    [52.360793461840565, 4.8767931859933675],
    [52.360948241999715, 4.876681666719651],
    [52.36107206573666, 4.877185193137339],
    [52.36079965305732, 4.877381196709325],
    [52.361863150925885, 4.881377537827364],
    [52.36164233563943, 4.882104102792484],
    [52.36147311196275, 4.88225617452937],
    [52.360132324236496, 4.877042037912834],
    [52.35966666456771, 4.8758264697118605],
    [52.35941151848734, 4.875979521401691],
    [52.35921194774994, 4.875098440044087],
    [52.35884311844432, 4.875284583988415],
    [52.35875217376101, 4.874949524883652],
    [52.358461654768725, 4.875098440041324],
    [52.35806755637317, 4.873898845710354],
    [52.35698743118578, 4.86956733162298],
    [52.35659079328092, 4.868421512201769],
    [52.35624744713891, 4.867100963576184],
    [52.35579522153511, 4.866968594540408],
    [52.35517119315709, 4.867373974691848],
    [52.35484275362949, 4.867092690505135],
    [52.354900862338994, 4.866997550265512],
    [52.35478969778449, 4.866724539143113],
    [52.35502465890016, 4.866637671967804],
    [52.355118137706405, 4.866352251248933],
    [52.35507266155507, 4.86585173085787],
    [52.35517088537613, 4.865207901600025],
    [52.35564730435139, 4.863926405936386],
    [52.35573805024777, 4.862570620645117],
    [52.35562358289305, 4.861724759051148],
    [52.355384340620574, 4.8611669948848935],
    [52.354820035800024, 4.860417632363911],
    [52.35481962935312, 4.857534475848453],
    [52.354916852962, 4.857274963160882],
    [52.35457282784995, 4.8568028943797925],
    [52.35449419316263, 4.856330825598704],
    [52.354592486499925, 4.855606629173169],
    [52.35640998111026, 4.854812663037852],
]).addTo(map);
polygon.bindPopup("Ga naar Vondelpark")
    .addEventListener('click', e =>
    {
        window.location.href = `${window.location.origin}/overzicht?park=Vondelpark`
    });
/****OOSTERPARK****/
var polygon = L.polygon([
    [52.36053591833311, 4.91589796022504],
    [52.36076507495321, 4.916971571177306],
    [52.360166719056494, 4.917370266506666],
    [52.36042484967198, 4.918616395305071],
    [52.360698565078785, 4.920114760121752],
    [52.36145278571653, 4.919561497687969],
    [52.36177997853649, 4.920656611982671],
    [52.361885005844435, 4.920575830576069],
    [52.362185764485744, 4.921665076648146],
    [52.36130122316589, 4.9226621801161965],
    [52.36136487679931, 4.923376183516489],
    [52.361689508909194, 4.923967711885452],
    [52.3601116003994, 4.925108445246264],
    [52.36001611720668, 4.92502245213601],
    [52.359449579349445, 4.922906500440722],
    [52.35838702799652, 4.918646954897779],
    [52.35819287103981, 4.917732300893611],
    [52.35819287103981, 4.917651519487009],
    [52.35818173086092, 4.917502985932933],
    [52.35828517527117, 4.917372693341639],
    [52.35912418503151, 4.916823221698602],
    [52.3595475008343, 4.916552213106264],
    [52.36053097827726, 4.915903355997164],
]).addTo(map);
polygon.bindPopup("Ga naar Oosterpark")
    .addEventListener('click', e =>
    {
        window.location.href = `${window.location.origin}/overzicht?park=Oosterpark`
    });
/****WESTERPARK****/
var polygon = L.polygon([
    [52.388550265219756, 4.847348328843289],
    [52.38866601573259, 4.850071858387191],
    [52.38887899588321, 4.850504285083578],
    [52.38889657682179, 4.868614589149536],
    [52.388373251484374, 4.872369791568167],
    [52.38793339498575, 4.875502988556028],
    [52.38730832822102, 4.878431351834668],
    [52.3863035727502, 4.881564548775146],
    [52.385747937785204, 4.881458338709367],
    [52.38577108938172, 4.881299023610699],
    [52.385831283475795, 4.881215572844729],
    [52.38584054409837, 4.880039675687891],
    [52.385747937785204, 4.875411951393238],
    [52.38572015585435, 4.875389192035556],
    [52.38571552553066, 4.8750553889716794],
    [52.38573404682245, 4.8750326296718685],
    [52.385724786177526, 4.87496435177244],
    [52.38568311325136, 4.87494159247263],
    [52.385682097887674, 4.874731695437532],
    [52.38572223110452, 4.874711012776745],
    [52.3856131316654, 4.868747007454938],
    [52.385638378737426, 4.868705642133363],
    [52.385597983415266, 4.866960025562877],
    [52.38558283515991, 4.866926933305616],
    [52.38557273632013, 4.865537058500679],
    [52.38554243978693, 4.865206135928075],
    [52.38549699494812, 4.865048947706088],
    [52.38547174779525, 4.864577383040127],
    [52.38553739036269, 4.864312644982045],
    [52.38543663455462, 4.858087634716142],
    [52.385689390901874, 4.857634862855386],
    [52.385820823630546, 4.8567679703902815],
    [52.385780382832635, 4.856298633705351],
    [52.38638119502277, 4.8485411892321615],
    [52.38635423483718, 4.84774607767181],
    [52.386613725940144, 4.847398216364156],
    [52.38855480582557, 4.847348521891699],
]).addTo(map);
polygon.bindPopup("Ga naar Westerpark")
    .addEventListener('click', e =>
    {
        window.location.href = `${window.location.origin}/overzicht?park=Westerpark`
    });
```

---

#### Resources
* Geolocation API - web apis: MDN. Web APIs | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API 
* An open-source JavaScript library for interactive maps. Leaflet. (n.d.). Retrieved May 2022, from https://leafletjs.com/ 
* Introduction to web apis - learn web development: MDN. Learn web development | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction 
* Public-Apis. (n.d.). Public-apis/public-apis: A collective list of Free Apis. GitHub. Retrieved May 2022, from https://github.com/public-apis/public-apis 
* Quick start guide - leaflet - A JavaScript library for interactive maps. Leaflet. (n.d.). Retrieved May 2022, from https://leafletjs.com/examples/quick-start/ 
* EventTarget.addEventListener() - web apis: MDN. Web APIs | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener 
