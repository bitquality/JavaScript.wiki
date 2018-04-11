Minimum set of files required are : manifest.json

Additional files required are : content.js/background.js  and one .html file

Sample content.JS content:

`alert("hello5");`
`document.body.style.background  = 'green';`
`// document.addEventListener("click", function(){ `
`//     alert("Click Event.Hello World!");`
`//  });`

`//document.addEventListener("mouseover", myFunction);`
`//document.addEventListener("click", mySecondFunction);`
`//x.addEventListener("mouseout", myThirdFunction);`

`document.addEventListener("click", function(event){`
    `var targetElement = event.target || event.srcElement;`
    `alert("event called.");`
    `console.log(targetElement);`
    `alert("Click Event.Hello World! \n"+ targetElement);`

`});`


`function myFunction() {`
    `document.getElementById("demo").innerHTML += "Moused over!<br>";`
`}`

`function mySecondFunction() {`
    `document.getElementById("demo").innerHTML += "Clicked!<br>";`
`}`

`function myThirdFunction() {`
    `document.getElementById("demo").innerHTML += "Moused out!<br>";`
`}`

manifest.json:

`{`
  `"name": "Gopi Automation Example",`
  `"version": "1.0",`
  `"description": "Build an Extension and this is desc!",`
  `"content_scripts": [`
      `{`
      `"matches": [`
          `"http://*/*",`
          `"https://*/*"`
          `],`
      `"js": ["content.js"]`
      `}`
  `], `
      `"manifest_version": 2,`
  `"permissions": [`
      `"tabs", "http://*/*", "https://*/*"`
    `],`
    `"browser_action": {`
      `"default_icon": "icon.png"`
  `}`
`}`