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

### HTML
In the HTML I added two ID's. one for the map and one for the dropdown. The map also get a class with hidden. 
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
### CSS
The class hidden gets a display: none. With display none the display of an element can be turned off so that it has no effect on the layout.
```css
 .hidden {
    display: none;
 }
```
### Javascript
In Javascript I use a document.querySelector with the ID's i put earlier in HTML. After that I put a classlist element that add or remove the CSS class element "hidden". 
```js
window.onload = function (event) {
document.querySelector('#dropdown').classList.add('hidden');
document.querySelector('#map').classList.remove('hidden');
}
```

---

#### Resources
* https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector?retiredLocale=nl
* https://developer.mozilla.org/en-US/docs/Web/API/Element/classList
* https://developer.mozilla.org/en-US/docs/Web/CSS/display
* https://www.javatpoint.com/javascript-classlist
* 





