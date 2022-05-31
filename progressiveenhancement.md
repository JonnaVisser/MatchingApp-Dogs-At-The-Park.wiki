# Progressive enhancement
In my feature I will focus on location. That's why I chose to do a map as a progressive enhancement. So, if JavaScript is working and the client allows access to his/her location they will see a map where it's possible to go to one of the parks, where you can find dog buddies. If JavaScript is not working the client can still go to one of the parks with the dog buddies, but the client will then not see the map but just a dropdown menu with the parks. 

## The map
### So, if JavaScript is working the client will see this map. 
<img src="./Photos/javascript-on.jpg" width="500">


## Dropdown Menu
### When JavaScript is not working the client will see this dropdown menu with the parks.

<img src="./Photos/javascript-off.jpg" width="500">

## The Code
*You can find the code in pe.js:https://github.com/JonnaVisser/MatchingApp-Dogs-At-The-Park/blob/main/public/js/pe.js*<br>
To make it happen that the map is visible when JavaScript is working, and that the dropdown is visible when JavaScript is not working I used the following code:

### HTML
In the HTML I added two ID's. one for the map and one for the dropdown. The map also gets a class with hidden. 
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
When I started to write this code I start with `window.onload`. But with this code it was not able to load te map correctly because I needed te functions to wait on eachother so the map had time to load after the other function were ready. With te last two rules of code I make sure that the event only run once. So with `document.removeEventListener("readystatechange", enableMap);` I make sure there is not already the same event and remove everything so i can add the event again with `document.addEventListener("readystatechange", enableMap);`. 
```js
function enableMap()
{
    if (document.readyState == "complete")
    {
        console.log("Switching on map on readystate complete");
        document.querySelector('#dropdown').classList.add('hidden');
        document.querySelector('#map').classList.remove('hidden');
    }
    else
    {
        console.log("waiting for document to be ready before switching on the map");
    }
}
document.removeEventListener("readystatechange", enableMap);
document.addEventListener("readystatechange", enableMap);
```

---

#### Resources
* Document.querySelector() - web apis: MDN. Web APIs | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector?retiredLocale=nl 
* Element.classList - web apis: MDN. Web APIs | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Web/API/Element/classList 
* Display - CSS: Cascading style sheets: MDN. CSS: Cascading Style Sheets | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Web/CSS/display 
* JavaScript classlist - javatpoint. www.javatpoint.com. (n.d.). Retrieved May 2022, from https://www.javatpoint.com/javascript-classlist 
* EventTarget.removeEventListener() - web apis: MDN. Web APIs | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener 
* EventTarget.addEventListener() - web apis: MDN. Web APIs | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener 






