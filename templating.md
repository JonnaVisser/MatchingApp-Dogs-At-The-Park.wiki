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
* EJS. (n.d.). Retrieved May 2022, from https://ejs.co/#install 
* Getting started. Pug. (n.d.). Retrieved May 2022, from https://pugjs.org/api/getting-started.html 
* Handlebars. (n.d.). Retrieved May 2022, from https://handlebarsjs.com/ 
* Regis ZalemanRegis Zaleman 3, StanleyZhengStanleyZheng 3, JbirdJbird  2, Om Prakash SharmaOm Prakash Sharma                    1, Kristóf AczélKristóf Aczél 23722 silver badges33 bronze badges, pzrqpzrq1, Achintha IsuruAchintha Isuru                    1, xetryDcoderxetryDcoder 12511 silver badge77 bronze badges, &amp; Shahidullah Muffakir Shahidullah Muffakir                    1122 bronze badges. (1959, July 1). Can I use conditional statements with EJS templates (in JMVC)? Stack Overflow. Retrieved May 2022, from https://stackoverflow.com/questions/8216918/can-i-use-conditional-statements-with-ejs-templates-in-jmvc 
* NodeJs Express EJS layouts and partials - raddy. (n.d.). Retrieved May 3, 2022, from https://www.raddy.dev/blog/nodejs-express-layouts-and-partials/ 
* YouTube. (2020, August 20). Node.js express EJS layouts and partials tutorial. YouTube. Retrieved May 2022, from https://www.youtube.com/watch?v=lYVKbAn5Od0&amp;list=PL-oyFSB1BovJdlWJV1-0IK5C_SI4JLA9W&amp;index=2&amp;ab_channel=Raddy 
* NodeJS setup with Express, HTML, CSS, JS &amp; Ejs - Raddy. (n.d.). Retrieved May 2022, from https://www.raddy.dev/blog/nodejs-setup-with-html-css-js-ejs/ 
* YouTube. (2020, June 12). Node.js setup using Express, HTML, CSS, JS &amp; EJS for Beginners. YouTube. Retrieved May 2022, from https://www.youtube.com/watch?v=A01KtJTv1oc&amp;ab_channel=Raddy 
* YouTube. (2018, October 27). NodeJS for beginners: Getting started with EJS templates with Express. YouTube. Retrieved May 2022, from https://www.youtube.com/watch?v=VM-2xSaDxJc&amp;ab_channel=NoobCoder 
