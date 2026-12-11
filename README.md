# Ex09 Event Registration Web Application
# Date:5-12-26
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:```index.html

<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="iphone-pro-max">
      <img class="logo" src="img/logo-1.png" />
      <p class="main-event-music">
        <span class="text-wrapper"><br /></span>
        <span class="span"
          >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Main
          Event:<br /><br
        /></span>
        <span class="text-wrapper"
          >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Music Celebration Night 2025<br /><br /><br /><br
        /></span>
        <span class="text-wrapper-2"
          >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
          Date &amp; Time:<br
        /></span>
        <span class="text-wrapper"
          > &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20 March 2025, 6:00 PM onwards<br /><br /><br /><br
        /></span>
        <span class="text-wrapper-2"
          >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Location:<br
        /></span>
        <span class="text-wrapper"
          > &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Main Campus
          ground<br /><br /><br /><br
        /></span>
        <span class="text-wrapper-2"></span>
      </p>
      <img class="party" src="img/party-1.png" />
      <img class="OIP" src="img/OIP-1.png" />
      <img class="element" src="img/1358628-1.png" />
    </div>
  </body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

style.css

.iphone-pro-max {
  background-color: #ff2e63;
  width: 100%;
  min-width: 573px;
  min-height: 874px;
  position: relative;
}

.iphone-pro-max .logo {
  position: absolute;
  top: 13px;
  left: 2px;
  width: 569px;
  height: 86px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.iphone-pro-max .main-event-music {
  position: absolute;
  top: 106px;
  left: 109px;
  width: 355px;
  font-family: "Alice-Regular", Helvetica;
  font-weight: 400;
  color: transparent;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper {
  color: #ffffff;
}

.iphone-pro-max .span {
  color: #020202;
}

.iphone-pro-max .text-wrapper-2 {
  color: #000000;
}

.iphone-pro-max .party {
  position: absolute;
  top: 509px;
  left: 32px;
  width: 245px;
  height: 138px;
  aspect-ratio: 1.78;
  object-fit: cover;
}

.iphone-pro-max .OIP {
  position: absolute;
  top: 669px;
  left: 32px;
  width: 216px;
  height: 182px;
  aspect-ratio: 1.18;
  object-fit: cover;
}

.iphone-pro-max .element {
  position: absolute;
  top: 565px;
  left: 298px;
  width: 263px;
  height: 164px;
  aspect-ratio: 1.6;
}```
# OUTPUT:<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/65ff0de2-4c43-4582-9e9c-31719db24881" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
