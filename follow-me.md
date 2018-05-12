<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
      "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
    <head>
        <title>Untitled Document</title>
        <link rel="stylesheet" type="text/css" media="screen" />
        <style type="text/css">
            .Box {
                position: absolute;
                top: 0;
                left: 0;
                border: solid 1px;
                background-color: #fff;
                padding: 5px;
            }
        </style>
        <script type="text/javascript">
            function setup() {
                var el = getElementsByClassName('testClass');
                for(var i = 0; i < el.length; i++) {
                
                    var box = document.getElementById(el[i].id + '_box');
                        box.style.display = 'none';

                    el[i].onmouseover = function(e) {
                        var mousePos = getMouseLocation(e);

                        var box = document.getElementById(this.id + '_box');
                        box.style.display = 'block';
                        box.style.top = (mousePos[1]) + 'px';
                        box.style.left = (mousePos[0]+20) + 'px';
                    };
                    el[i].onmousemove = function(e) {                        
                        var mousePos = getMouseLocation(e);

                        var box = document.getElementById(this.id + '_box');
                        box.style.top = (mousePos[1]) + 'px';
                        box.style.left = (mousePos[0]+20) + 'px';
                    };
                    el[i].onmouseout = function() {
                        var box = document.getElementById(this.id + '_box');
                        box.style.display = 'none';
                    };
                }
            }

            function getMouseLocation(e) {
                if (!e) var e = window.event;
                if (e.pageX || e.pageY) {
                    posx = e.pageX;
                    posy = e.pageY;
                }
                else if (e.clientX || e.clientY) {
                    posx = e.clientX + document.body.scrollLeft    + document.documentElement.scrollLeft;
                    posy = e.clientY + document.body.scrollTop + document.documentElement.scrollTop;
                }
                return new Array(posx, posy);
            }
            window.onload = setup;
            
            function getElementsByClassName(className, tag, elm){
                var testClass = new RegExp("(^|\\\\s)" + className + "(\\\\s|$)");
                var tag = tag || "*";
                var elm = elm || document;
                var elements = (tag == "*" && elm.all)? elm.all : elm.getElementsByTagName(tag);
                var returnElements = [];
                var current;
                var length = elements.length;
                for(var i=0; i<length; i++){
                    current = elements[i];
                    if(testClass.test(current.className)){
                        returnElements.push(current);
                    }
                }
                return returnElements;
            }
        </script>
    </head>
    <body>
        
        <img src="http://www.google.co.uk/intl/en_uk/images/logo.gif" alt="Google" title="Google" class="testClass" id="test1" />
        <div id="test1_box" class="Box">This is googles test box</a></div>
        <br /><br />
        <a href="#" class="testClass" id="test2">This is a test</a>
        <div id="test2_box" class="Box">Text based</a></div>
        <br /><br />

    </body>
</html>