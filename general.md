You tube

<paper-toast id="toast" allow-click-through="" class="toast-button style-scope yt-notification-action-renderer paper-toast-open" style="outline: none; z-index: 2202; position: fixed; box-sizing: border-box; left: 0px; top: 291px; max-width: 352.578px; max-height: 52px;">
    

    <span id="label" class="style-scope paper-toast">Experiencing interruptions?</span>
    
      
        <yt-button-renderer id="action-button" class="style-scope yt-notification-action-renderer" is-paper-button=""><a class="yt-simple-endpoint style-scope yt-button-renderer" tabindex="-1" href="https://www.google.com/get/videoqualityreport/?v=kNHE0ayKQiw"><paper-button role="button" tabindex="0" animated="" aria-disabled="false" elevation="0" id="button" class="style-scope yt-button-renderer"><yt-formatted-string id="text" class="style-scope yt-button-renderer">Find out why</yt-formatted-string></paper-button></a></yt-button-renderer>
      <template is="dom-if" class="style-scope yt-notification-action-renderer"></template>
      
        <yt-icon id="close" icon="yt-icons:dismissal" class="style-scope ytd-video-quality-promo-renderer"><svg viewBox="0 0 24 24" preserveAspectRatio="xMidYMid meet" focusable="false" class="style-scope yt-icon" style="pointer-events: none; display: block; width: 100%; height: 100%;"><g class="style-scope yt-icon">
        
        <path d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z" class="style-scope yt-icon"></path>
      </g></svg>
    
    
  </yt-icon>
      
    
  </paper-toast>




element.style {
    outline: none;
    z-index: 2202;
    position: fixed;
    box-sizing: border-box;
    left: 0px;
    top: 291px;
    max-width: 352.578px;
    max-height: 52px;
}

toast-button.yt-notification-action-renderer {
    padding-right: 8px;
}



'use strict';

const DESKTOP_MEDIA = ['screen', 'window', 'tab', 'audio'];

var pending_request_id = null;
var pc1 = null;
var pc2 = null;

// Launch the chooseDesktopMedia().
document.querySelector('#start').addEventListener('click', function(event) {
  pending_request_id = chrome.desktopCapture.chooseDesktopMedia(
      DESKTOP_MEDIA, onAccessApproved);
});



#icon_wrapper {
    position: fixed;
    top: 25%;
    left: 0px;
    z-index: 99999;
}



---------------------------------------------------------------------
<!DOCTYPE html>
<html>
<head>
<style>
.democlass {
    color: red;
}
</style>
</head>
<body>

<h1 class="democlass">Hello World</h1>

<p>Click the button to add a class attribute with the value of "democlass" to the h1 element.</p>

<button onclick="myFunction()">Try it</button>

<script>
function myFunction() {
    document.getElementsByTagName("H1")[0].setAttribute("style", "color: blue;color: green;"); 
}
</script>

</body>
</html>
