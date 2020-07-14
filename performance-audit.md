# Performance audit

 

 This audit will analyse the performance of the website http://todolistme.net/ and compare them to the performance of our projet.

![img](http://testp8.chrcou.fr/GitHubImages/scoreCard.png)

If, in use, the competing site does not suffer from a particular lack of performance (creating a task takes 40 ms, finishing one 21 and deleting one 16), the load is touchier (like shown in the LightHouse audit capture above).

 

![img](http://testp8.chrcou.fr/GitHubImages/domload.png)

On the graph above, we notice that the DOM takes 5S to load completely and that the window.onload call is available after 8s. 

Admittedly, the competing site offers more functions ( planning, multiple lists, synchronization, etc.), but that is not enough to fully explain this performance deficit. It can however be explained by : 

→ The design of the site : it is based on a set of pictures, without using a sprite . These images could also be replaced by formated text (HTML + CSS) that would largely meet the objective. 

→ The lack of caching, which requires a complete reload of the page each time. This is especially damaging since the site behaves like a single page application.

→ Not every library are loaded in a “ minified ” version (example : jQuery-UI). This appears clearly in the size of the scripts  : 800ko (while the sum of the pictures' sizes gives 300ko).  

![img](http://testp8.chrcou.fr/GitHubImages/vs.png)

Moreover,  compared to a site in " vanilla JS ", jQuery tends to slow down pages.

→ Some external dependencies , such as google apis, or jquery, block the page while waiting for them to load.

→ From an application structure point of view, the number of requests is 95 (measurement by dareboost ), which is too large and therefore joins the previous points.

→ The competing website isn't responsive.


Here, a comparaison of 2 website loading times : (click on the picture to see the youtube video)
[![](http://testp8.chrcou.fr/GitHubImages/videoImg.png)](http://www.youtube.com/watch?v=w_iVh1GaxZg "Dareboost : todolistme.net vs OCR Project 8 (DA front end)")

 

Therefore, we should take into account of the following points to improve the todo list website : 

→ Make sure to keep the design on a simple HTML + CSS basis

→ Enable caching

→ Avoid using external library (except for Todo MVC which is the base of the app). On this subject, the use of a compiler like webpack would be a plus : it collects all js files into one. This would limit requests and loads. In addition, A "minification" of Js files can be added to the reduction of the "imports" operation. Finally, if a greater compatibility is required (for example : Internet Explorer 11), webpack can be completed with polyfills . This compiler can also make these improvements to CSS files to improve performance.   

→ As the project is intended for a small team, the use of APIs such as google analytics and links to social networks seems unnecessary.

→ Make our application responsive.

 