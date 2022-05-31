# Templating
Templating engines are useful when creating a website. With templating engines, you can create parts of your pages that you use more than once. As example you can make a footer with templating engines and this footer you can use for every page. There are different templating engines you can use. Examples are EJS and Pug. 

## Research
To decide which templating engine is the best for my project I did some research. I looked at the templating engines Pug, Handlebars and EJS. 

### Pug
<img src="./Photos/logo-pug.jpg" width="200"><br>
Pug was not recommended to me to use. The reason is because I just started my journey in the world of web development and Pug is really a different language to learn. This was too much and too difficult for me. Pug is easy to install, but the code itself comes with more challenges. 

### Handlebars
<img src="./Photos/logo-handlebars.jpg" width="200"><br>
Handlebars is way easier than pug. The language is simple and for starters is this a good possibility. If I dived deeper in learning this templating engine, I could use this in my project. But to make a good choice for my project I also looked at the examples that I got on GitHub. There I only saw people using Pug or EJS. Besides that, I got the recommendation to use EJS because it is the easiest one for beginners. So, I made the choice to use EJS. 

### EJS
<img src="./Photos/logo-ejs.jpg" width="200"><br>
For my feature I decided to use templating engine EJS. This was also the recommendation to go with this This templating engine because it writes very similar to HTML which makes it easy to learn and understand. To render data onto a page you need to send that data through a res.render on the node/express server. To fully understand EJS I watched tutorials and did some research. 
<img src="./Photos/whatisejs.jpg" >

## Structure
I made two folders to make some structure. A public folder containing all static files and the views folder containing all EJS files. In the folder views there is a subfolder includes in which the separate parts of templates are located. 
<img src="./Photos/mappenstructuur.jpg">

---

*[See here my template engines](https://github.com/JonnaVisser/MatchingApp-Dogs-At-The-Park/tree/main/views)* 

<img src="./Photos/template1.jpg" width="500">
<img src="./Photos/template2.jpg" width="500">
<img src="./Photos/template3.jpg" width="500">

---

#### Resources
* https://ejs.co/#install
* https://pugjs.org/api/getting-started.html
* https://handlebarsjs.com/
* https://stackoverflow.com/questions/8216918/can-i-use-conditional-statements-with-ejs-templates-in-jmvc
* https://www.raddy.dev/blog/nodejs-express-layouts-and-partials/
* https://www.youtube.com/watch?v=lYVKbAn5Od0&list=PL-oyFSB1BovJdlWJV1-0IK5C_SI4JLA9W&index=2&ab_channel=Raddy
* https://raddy.dev/blog/nodejs-setup-with-html-css-js-ejs/
* https://www.youtube.com/watch?v=A01KtJTv1oc&ab_channel=Raddy
* https://www.youtube.com/watch?v=VM-2xSaDxJc&ab_channel=NoobCoder
