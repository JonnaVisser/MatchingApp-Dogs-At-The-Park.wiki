# The Server
I already made a start with my server with a localhost. This time I will add constants and variables, middleware, routes and a 404 page.
<img src="./Photos/map-enhancement.jpg">

## Constant and Variables
Here you find the ID’s from the dog owners the shows to the user. 
<img src="./Photos/map-enhancement.jpg">

## Middleware
In my middleware you find my static files. I added html, CSS, js and images to my static files.
<img src="./Photos/map-enhancement.jpg">

## Routes
In my routes you find my index, ‘Overzicht’ page and the 5 detail pages. 
<img src="./Photos/map-enhancement.jpg">

## 404
I added a 404 page so if the user gets a error it will go to this page.
<img src="./Photos/map-enhancement.jpg">

### App.get and App.listener
With app.get function you define a route handler for get requests to give a URL. So, in my routes you will find this with my pages I put in my routes. Like for example one of my detail pages: 

```js
app.get('/detailpagina-maria-asha', (req, res) => {
  res.render('detailpagina-maria-asha');
  });
```

The app.listener function is used to bind and listen the connections on the specified host and port. In my server you will find this function where I will start my webserver:

```js
app.listen(port, () => {
  console.log(`web server  running on http://localhost:${port}`);
});
```

### Req and Res
Req is an object containing information about the HTTP request that raised the event. In response to req, you use res to send back the desired HTTP response.
```js
app.get('/overzicht', (req, res) => {
  res.render('overzicht', {hondenmaatjes:hondenmaatjes});
  });

```