The entire code as can be found in account **hkirt3wx** in the Nosto backend
`#*

Following classes and IDs need to be present for the
pop-up to function properly.

IDs name | Description
---------------------------
NostoPopUp                  | Identifies the pop-up
NostoPopUpWrapper           | Identifies the wrapper for content
NostoPopUpContent           | Identifies the container element for the pop-up content
nostoOverlaySend            | Identifies the call to action button
nostoContinueBtn            | Identifies continue shopping button
NostoRibbon                 | Identifies a ribbon for the pop-up
NostoRibbonContent          | Identifies a container for the ribbon content

Class names | Description
---------------------------
.NostoOverlayClose            | Defines the pop-up close button element
.NostoRibbonPopUp             | The element inside the ribbon to open the pop-up
.NostoRibbonClose             | Defines the ribbon close element
.NostoOverlayClosePermanently | Defines the close permanently element
.NostoThankYou                | Defines the message element that will be displayed after email
                              | is submitted when no coupons are in use

You can access the customer's cart with the following variables:

Variable name   | Description
---------------------------------------------------
$cartTotalSize  | The number of products in the cart
$cartTotalValue | The total value of products in cart

*#
<style>
#if($props.style.importedFont)
  @import url($props.style.importedFont);
#end
#NostoPopUp * {
  -webkit-box-sizing: border-box !important;
  -moz-box-sizing: border-box !important;
  box-sizing: border-box !important;
  outline: none !important;
}

#NostoPopUp {
  position: fixed !important;
  top: 0px !important;
  left: 0px !important;
  width: 100% !important;
  height: 100% !important;
  padding: 30px !important;
  padding-top: 7% !important;
  z-index: 99999 !important;
  display: none;
  -webkit-box-sizing: border-box !important;
  -moz-box-sizing: border-box !important;
  box-sizing: border-box !important;
  #if($props.style.textFont && $props.style.textFont != '')
    font-family: $props.style.textFont !important;
  #else
    font-family: "Arial Rounded MT Bold", "Helvetica Rounded", Arial, sans-serif !important;
  #end
  overflow-y: auto !important;
}

#NostoPopUp #NostoPopUpWrapper {
  max-width: 559px !important;
  margin: 0 auto !important;
  text-align: center !important;
  background: transparent !important;
}

#NostoPopUp #NostoPopUpContent {
  position: relative !important;
  text-align: center !important;
  padding: 220px 59px 59px 59px !important;
  z-index: 999999 !important;

  #if ($props.style.isBackgroundImageEnabled && $props.style.backgroundImage.url && $props.style.backgroundImage.url != '')
    background: url($props.style.backgroundImage.url) #if($props.style.backgroundColor && $props.style.backgroundColor != '') $props.style.backgroundColor #else #000000 #end no-repeat top left !important;
    background-size: cover !important;
  #elseif ($props.style.isGradientBackgroundEnabled && $props.style.startColor && $props.style.endColor)  /* Chrome 10-25, Safari 5.1-6 */
    background: -webkit-linear-gradient(to top, $props.style.startColor, $props.style.endColor);
    background: -o-linear-gradient(to top, $props.style.startColor, $props.style.endColor);
    background: linear-gradient(to top, $props.style.startColor, $props.style.endColor); /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */
  #else
    #if($props.style.backgroundColor && $props.style.backgroundColor != '')
      background: $props.style.backgroundColor !important;
    #end
  #end

  border-radius: 10px !important;
  -webkit-border-radius: 10px !important;
  -moz-border-radius: 10px !important;
  -ms-border-radius: 10px !important;

  box-shadow: 0 5px 10px rgba(0,0,0,0.2) !important;
  -webkit-box-sizing: border-box !important;
  -moz-box-sizing: border-box !important;
  box-sizing: border-box !important;
}

#NostoPopUp .NostoCloseButton {
  position: absolute !important;
  right: -20px !important;
  top: -20px !important;
  border-radius: 50%;
  -webkit-border-radius: 50%;
  -moz-border-radius: 50%;
  -ms-border-radius: 50%;
  
  #if ($props.style.closeBtnFontSize)
    font-size: $props.style.closeBtnFontSize !important;
  #else
    font-size: 19px !important;
  #end
  #if($props.style.closeBtnFontFamily)
    font-family: $props.style.closeBtnFontFamily !important;
  #else
    font-family: Arial, sans-serif !important;
  #end
  #if($props.style.closeBtnColor)
    color: $props.style.closeBtnColor !important;
  #else
    color: #FFFFFF !important;
  #end
  background: $props.style.closeBtnBackgroundColor !important;

  padding: 0px !important;
  margin: 0px !important;
  width: 46px !important;
  height: 46px !important;
  line-height: 46px !important;
  outline: none !important;
  cursor: pointer !important;
  text-decoration: none !important;
  text-align: center !important;
}


#NostoPopUp .NostoTitle {
  #if($props.style.titleFontFamily)
    font-family: $props.style.titleFontFamily !important;
  #else
    font-family: Arial, sans-serif !important;
  #end
  #if($props.style.titleFontSize)
    font-size: $props.style.titleFontSize !important;
  #else
    font-size: 40px !important;
  #end
  font-weight: 700 !important;
  padding-top: 20px !important;
  padding-bottom: 15px !important;

  #if($props.style.titleFontColor)
    color: $props.style.titleFontColor !important;
  #else
    color: #000000 !important;
  #end
}

#NostoPopUp .NostoSubTitle {
  #if($props.style.subTitleFontFamily)
    font-family: $props.style.subTitleFontFamily !important;
  #else
    font-family: Arial, sans-serif !important;
  #end
  #if($props.style.subTitleFontSize)
    font-size: $props.style.subTitleFontSize !important;
  #else
    font-size: 28px !important;
  #end
  #if($props.style.subTitleFontColor)
    color: $props.style.subTitleFontColor !important;
  #else
    color: #000000 !important;
  #end
  font-weight: 300;
  opacity: 0.8 !important;
  margin: 20px 0 !important;
}

#NostoPopUp .NostoDescription {
  margin: 30px auto 15px auto !important;
  #if($props.style.textFontFamily)
    font-family: $props.style.textFontFamily !important;
  #else
    font-family: Arial, sans-serif !important;
  #end
  #if($props.style.textFontSize)
    font-size: $props.style.textFontSize !important;
  #else
    font-size: 15px !important;
  #end
  line-height: 27px !important;
  font-weight: 300 !important;
  #if($props.style.textColor)
    color: $props.style.textColor !important;
  #else
    color: #FFFFFF !important;
  #end
}


#if ($promptEmail)
#NostoPopUp .NostoInputText {
  #if($props.style.emailFontFamily)
    font-family: $props.style.emailFontFamily !important;
  #else
    font-family: Arial, sans-serif !important;
  #end
  display: inline-block;
  border: 1px solid rgba(0,0,0,0.2) !important;

  #if($props.style.emailColor)
    color: $props.style.emailColor !important;
  #else
    color: #000000 !important;
  #end

  #if($props.style.emailFontSize)
    font-size: $props.style.emailFontSize !important;
  #else
    font-size: 20px !important;
  #end
  font-weight: 700 !important;
  padding: 20px 0 !important;
  margin: 0px !important;
  vertical-align: top !important;
  margin-bottom: 10px !important;
  border-radius: 5px !important;
  -webkit-border-radius: 5px !important;
  -moz-border-radius: 5px !important;
  -ms-border-radius: 5px !important;
  line-height: 20px !important;
  letter-spacing: 1px !important;
  width: 100% !important;
  text-align: center !important;
}
#end

#NostoPopUp .NostoCheckboxWrap {
  padding-top: 10px;
  margin: 0 auto;
}

#NostoPopUp .NostoCheckbox {
  display: inline-block;
  float: left;
  margin: 15px 0 20px;
}

#NostoPopUp .NostoCheckboxText {
  #if($props.style.textFont && $props.style.textFont != '')
    font-family: $props.style.textFont !important;
  #else
    font-family: Arial, "Helvetica Neue", Helvetica, sans-serif !important;
  #end
  opacity: 0.5 !important;
  line-height: 22px !important;
  font-size: 16px !important;
  font-weight: normal;
}

#NostoPopUp .NostoInputButton {
  display: inline-block;
  #if($props.style.submitBtnBackgroundColor)
    background: $props.style.submitBtnBackgroundColor !important;
  #else
    background-color: #000000 !important;
  #end
  #if($props.style.submitBtnFontFamily)
    font-family: $props.style.submitBtnFontFamily !important;
  #else
    font-family: "Raleway", sans-serif !important;
  #end
  #if($props.style.submitBtnFontSize)
    font-size: $props.style.submitBtnFontSize !important;
  #else
    font-size: 14px !important;
  #end
  #if($props.style.submitBtnColor)
    color: $props.style.submitBtnColor !important;
  #else
    color: #ffffff !important;
  #end
  text-transform: uppercase !important;
  padding: 20px 0 !important;
  border-radius: 5px !important;
  -webkit-border-radius: 5px !important;
  -moz-border-radius: 5px !important;
  -ms-border-radius: 5px !important;
  border: none !important;
  margin: 0px !important;
  vertical-align: top !important;
  cursor: pointer !important;
  line-height: 20px !important;
  letter-spacing: 1px !important;
  width: 100% !important;
  text-align: center !important;
  position: relative !important;
  z-index: 10 !important;
}

#NostoPopUp .NostoClosePermanentlyText {
  #if($props.style.closePermanentlyFontFamily)
    font-family: $props.style.closePermanentlyFontFamily !important;
  #else
    font-family: Arial, sans-serif !important;
  #end
  font-weight: 300 !important;
  #if($props.style.closePermanentlyColor)
    color: $props.style.closePermanentlyColor !important;
  #else
    color: #ffffff !important;
  #end
  margin: 15px 0 !important;
  opacity: 0.8 !important;
  #if($props.style.closePermanentlyFontSize)
    font-size: $props.style.closePermanentlyFontSize !important;
  #else
    font-size: 14px !important;
  #end
  letter-spacing: 1px !important;
  display: block !important;
  text-decoration: none !important;
}




/* Bouncejs */
/* Generated with Bounce.js. Edit at http://goo.gl/RftDxu */

@-webkit-keyframes animationup { 
  0% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200, 0, 1); }
  3.5% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 173.342, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 173.342, 0, 1); }
  5.51% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 146.079, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 146.079, 0, 1); }
  7.01% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 123.977, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 123.977, 0, 1); }
  11.01% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 68.743, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 68.743, 0, 1); }
  15.42% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 24.992, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 24.992, 0, 1); }
  16.52% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 17.282, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 17.282, 0, 1); }
  21.92% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -4.809, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -4.809, 0, 1); }
  23.72% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -7.7, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -7.7, 0, 1); }
  32.03% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -7.296, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -7.296, 0, 1); }
  36.24% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -4.337, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -4.337, 0, 1); }
  40.34% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -1.909, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -1.909, 0, 1); }
  50.55% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0.581, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0.581, 0, 1); }
  73.77% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -0.019, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -0.019, 0, 1); }
  79.08% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -0.047, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -0.047, 0, 1); }
  100% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); } 
}

@keyframes animationup { 
  0% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200, 0, 1); }
  3.5% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 173.342, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 173.342, 0, 1); }
  5.51% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 146.079, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 146.079, 0, 1); }
  7.01% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 123.977, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 123.977, 0, 1); }
  11.01% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 68.743, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 68.743, 0, 1); }
  15.42% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 24.992, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 24.992, 0, 1); }
  16.52% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 17.282, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 17.282, 0, 1); }
  21.92% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -4.809, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -4.809, 0, 1); }
  23.72% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -7.7, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -7.7, 0, 1); }
  32.03% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -7.296, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -7.296, 0, 1); }
  36.24% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -4.337, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -4.337, 0, 1); }
  40.34% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -1.909, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -1.909, 0, 1); }
  50.55% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0.581, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0.581, 0, 1); }
  73.77% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -0.019, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -0.019, 0, 1); }
  79.08% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -0.047, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, -0.047, 0, 1); }
  100% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); } 
}

/* Generated with Bounce.js. Edit at http://goo.gl/kv1Ywz */

@-webkit-keyframes animationdown { 
  0% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); }
  3.2% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 123.637, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 123.637, 0, 1); }
  3.5% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 131.467, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 131.467, 0, 1); }
  6.31% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 182.965, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 182.965, 0, 1); }
  7.01% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 191, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 191, 0, 1); }
  9.41% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 208.562, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 208.562, 0, 1); }
  12.51% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 216.301, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 216.301, 0, 1); }
  15.42% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 215.81, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 215.81, 0, 1); }
  18.82% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 211.691, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 211.691, 0, 1); }
  23.72% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 205.289, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 205.289, 0, 1); }
  25.03% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 203.936, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 203.936, 0, 1); }
  32.03% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 199.688, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 199.688, 0, 1); }
  40.34% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 198.915, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 198.915, 0, 1); }
  50.05% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 199.518, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 199.518, 0, 1); }
  73.77% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200.015, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200.015, 0, 1); }
  100% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200, 0, 1); } 
}

@keyframes animationdown { 
  0% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1); }
  3.2% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 123.637, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 123.637, 0, 1); }
  3.5% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 131.467, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 131.467, 0, 1); }
  6.31% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 182.965, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 182.965, 0, 1); }
  7.01% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 191, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 191, 0, 1); }
  9.41% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 208.562, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 208.562, 0, 1); }
  12.51% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 216.301, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 216.301, 0, 1); }
  15.42% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 215.81, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 215.81, 0, 1); }
  18.82% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 211.691, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 211.691, 0, 1); }
  23.72% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 205.289, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 205.289, 0, 1); }
  25.03% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 203.936, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 203.936, 0, 1); }
  32.03% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 199.688, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 199.688, 0, 1); }
  40.34% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 198.915, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 198.915, 0, 1); }
  50.05% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 199.518, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 199.518, 0, 1); }
  73.77% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200.015, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200.015, 0, 1); }
  100% { -webkit-transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200, 0, 1); transform: matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 200, 0, 1); } 
}

@media only screen and (max-width: 700px) {
  #NostoPopUp { padding: 50px 10px 10px 10px !important;}
  #NostoPopUp .NostoCloseButton {
    right: 5px !important;
    top: 5px !important;
    width: 30px !important;
    height: 30px !important;
    line-height: 30px !important;
    font-size: 20px !important;
    border: 0 !important;
  }
  #NostoPopUp #NostoPopUpContent { padding: 150px 15px 35px 15px !important;}
  #NostoPopUp .NostoTitle { 
      font-size: 40px !important;
      line-height: 40px !important;
  }
  #NostoPopUp .NostoSubTitle { 
      font-size: 24px !important;
      line-height: 28px !important;
  }
  #NostoPopUp .NostoDescription { font-size: 14px !important; line-height: 22px !important;}
  #NostoPopUp .NostoInputText,
  #NostoPopUp .NostoCouponCode, 
  #NostoPopUp .NostoInputButton { 
    width: 100% !important;
    margin: 0px !important; 
    font-size: 18px !important;
    line-height: 18px !important;
    word-break: break-word;
    padding: 15px 15px !important;
  }

  #NostoPopUp .NostoInputText, 
  #NostoPopUp .NostoCouponCode { 
    margin-bottom: 10px !important; 
  }

  #NostoRibbon {
    width: 100% !important;
    right: 0 !important;
    text-align: center !important;
    border-top-left-radius: 0px !important;
    border-top-right-radius: 0px !important;
    -moz-border-top-left-radius: 0px !important;
    -moz-border-top-right-radius: 0px !important;
  }

  #NostoPopUp .NostoClosePermanentlyText { font-size: 12px !important; }

  #NostoRibbon .NostoRibbonPopUp  {
    padding-left: 0;
  }
}

#if ($ribbonAvailable)
#NostoRibbon {
  -webkit-box-sizing: border-box !important;
  -moz-box-sizing: border-box !important;
  box-sizing: border-box !important;
  bottom: 0px;
  #if($props.config.ribbonWidth && $props.config.ribbonWidth != '')
    width: $props.config.ribbonWidth !important;
  #else
    width: auto !important;
  #end
  #if($props.config.ribbonHeight && $props.config.ribbonHeight != '')
    height: $props.config.ribbonHeight !important;
  #else
    height: 45px !important;
  #end
  position: fixed;
  #if($props.config.ribbonPosition == 'left')
    #if($props.config.ribbonOffset && $props.config.ribbonOffset != '')
        left: $props.config.ribbonOffset !important;
    #else
        left: 110px !important;
    #end
  #else
    #if($props.config.ribbonOffset && $props.config.ribbonOffset != '')
        right: $props.config.ribbonOffset !important;
    #else
        right: 110px !important;
    #end
  #end
  z-index: 99999999;
  border-radius: 5px 5px 0px 0px !important;
  -webkit-border-radius: 5px 5px 0px 0px !important;
  -moz-border-radius: 5px 5px 0px 0px !important;
  -ms-border-radius: 5px 5px 0px 0px !important;
  border: 1px rgb(1, 156, 220) !important;
  
  #if($props.style.ribbonColor && ($props.style.ribbonColor != ''))
    background: $props.style.ribbonColor !important;
  #else
    background: #db4476;
  #end
}

#NostoRibbon #NostoRibbonContent {
  position: relative !important;
  top: 50% !important;
  text-align: center !important;
  color: white !important;
  transform: translateY(-50%);
  -webkit-transform: translateY(-50%);
  -moz-transform: translateY(-50%);
  -ms-transform: translateY(-50%);
  -webkit-transform-style: preserve-3d;
  -moz-transform-style: preserve-3d;
  -ms-transform-style: preserve-3d;
  transform-style: preserve-3d;
  width: 100% !important;
  #if($props.config.ribbonHeight && $props.config.ribbonHeight != '')
    height: $props.config.ribbonHeight !important;
    line-height: $props.config.ribbonHeight !important;
  #else
    height: 45px !important;
    line-height: 45px !important;
  #end
  
  cursor: pointer !important;
  
  #if($props.style.ribbonTextColor && ($props.style.ribbonTextColor != ''))
    color: $props.style.ribbonTextColor !important;
  #else
    color: #FFFFFF !important;
  #end

  background: url('https://cdn.nosto.com/nosto/assets/popups/coupon-icon.png ') top 45% left 10% no-repeat !important;
}

#NostoRibbon .NostoRibbonPopUpText {
  #if($props.style.textFont && $props.style.textFont != '')
    font-family: $props.style.textFont !important;
  #else
    font-family: "Arial Rounded MT Bold", "Helvetica Rounded", Arial, sans-serif !important;
  #end
  font-size: 16px;
  padding-left:36px;
  padding-right:10px;
}

#NostoRibbon .NostoRibbonClose {
  position: absolute !important;
  right: 10px !important;
  margin: auto !important;
  font-family: "Arial Rounded MT Bold", "Helvetica Rounded", Arial, sans-serif !important;
  font-size: 16px !important;
  cursor: pointer !important;
  display: none;
}
#end

#NostoPopUp .disabled {
  opacity: 0.8;
  filter: saturate(20%);
  cursor: default !important;
}

#NostoPopUp #nostoAddress {
  font-weight: normal !important;
}

#NostoPopUp #nostoThanks p{
    #if($props.style.thankYouFontSize)
          font-size: $props.style.thankYouFontSize !important;
        #else
          font-size:40px;
        #end
    #if($props.style.thankYouColor && ($props.style.thankYouColor != ''))
          color: $props.style.thankYouColor !important;
        #else
          color: #FFFFFF !important;
        #end
    #if($props.style.thankYouFont && $props.style.thankYouFont != '')
        font-family: $props.style.thankYouFont !important;
      #else
        font-family: "Arial Rounded MT Bold", "Helvetica Rounded", Arial, sans-serif !important;
      #end
}
</style>

<div id="NostoPopUp">
  <div id="NostoPopUpWrapper">
    <div id="NostoPopUpContent">
      <div class="#if(!$ribbonAvailable) NostoOverlayClosePermanently #else NostoOverlayClose #end NostoCloseButton">&times;</div>
      <div class="NostoTitle">$!props.text.title</div>
      <div class="NostoSubTitle">$!props.text.subTitle</div>      
      <div class="NostoDescription">$!props.text.campaignDesc</div>
      #if ($!props.style.ctaBtnLink)
      <button type="button" class="NostoInputButton" id="nostoOverlaySend" onclick="window.open('$!props.style.ctaBtnLink','_blank');">$!props.text.callToAction</button>
      #else
      <button type="button" class="NostoInputButton" id="nostoOverlaySend">$!props.text.callToAction</button>
      #end
      <!--div class="NostoForm">
        #if ($promptEmail)
        <input class="NostoInputText" type="text" id="nostoAddress" placeholder="your@email.com"/>#end
        <button type="button" class="NostoInputButton" id="nostoOverlaySend">$!props.text.callToAction</button>
        <div id="nostoThanks" style="display:none">
            <p>$!props.text.thankYou</p>
            <button type="button" class="NostoInputButton NostoOverlayClosePermanently">$!props.text.continueShopping</button>
        </div>
        
      </div-->
    </div>
#if ($ribbonAvailable && $props.text.closePermanently && ($props.text.closePermanently != ""))
    <a href="javascript:void(0)" class="NostoOverlayClosePermanently NostoClosePermanentlyText">$!props.text.closePermanently</a>
#end
  </div>  
</div>

#if ($ribbonAvailable)
<div id="NostoRibbon" style="display:none">
    <div id="NostoRibbonContent" class="NostoRibbonPopUp">
        <span class="NostoRibbonPopUpText">$!props.text.ribbonText</span>
        <span class="NostoRibbonClose">x</span>
    </div>
</div>
#end
<script type="text/javascript" charset="utf-8">
j = _targetWindow;
j.jQuery(j.document).ready(function(){
    j.jQuery("#nostoOverlaySend").click(function(){
        setTimeout(function(){
            j.jQuery("#nostoThanks").css("display", "block");
        },100);
    });
})
</script>
`