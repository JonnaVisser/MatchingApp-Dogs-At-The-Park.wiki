# Templating
Templating engines are useful when creating a website. With templating engines, you can create parts of your pages that you use more than once. As example you can make a footer with templating engines and this footer you can use for every page. There are different templating engines you can use. Examples are EJS and Pug. 

# EJS
For my feature I decided to use as templating engine EJS. This templating engine writes very similar to HTML which makes it easy to learn and understand. To render data onto a page you need to send that data through a res.render on the node/express server. To fully understand EJS I watched tutorials and did some research. 
<img src="./Photos/whatisejs.jpg">


## Structure
I made two folders to make some structure. A public folder containing all static files and the views folder containing all EJS files. In the folder views there is a subfolder includes in which the separate parts of templates are located. 
<img src="./Photos/mappenstructuur.jpg">

---

[See here my template engine](https://github.com/JonnaVisser/MatchingApp-Dogs-At-The-Park/tree/main/views) 

<img src="./Photos/template1.jpg">
<img src="./Photos/template2.jpg">
<img src="./Photos/template3.jpg">

#### Resources
* https://ejs.co/#install
* https://stackoverflow.com/questions/8216918/can-i-use-conditional-statements-with-ejs-templates-in-jmvc
* https://www.raddy.dev/blog/nodejs-express-layouts-and-partials/
* https://www.youtube.com/watch?v=lYVKbAn5Od0&list=PL-oyFSB1BovJdlWJV1-0IK5C_SI4JLA9W&index=2&ab_channel=Raddy
* https://raddy.dev/blog/nodejs-setup-with-html-css-js-ejs/
*  https://www.youtube.com/watch?v=A01KtJTv1oc&ab_channel=Raddy
* https://www.youtube.com/watch?v=VM-2xSaDxJc&ab_channel=NoobCoder