# Ex08 Event Registration Web Application

**Date:** 21-12-2026  
**Name:** Gokul S.P  
**Register Number:** 26019369  
**Event:** TECHNOVA – National Technology Symposium

## AIM:
To design, develop and deploy a simple four-screen web application for event registration (**TECHNOVA – National Technology Symposium**, Saveetha Engineering College) using Figma and the Anima plugin.

## UI DESIGN TOOL:
Figma + Anima Plugin (HTML + CSS Export)

## FIGMA DESIGN LINK:
[TECHNOVA – National Technology Symposium (Figma)](https://www.figma.com/design/MxOPVdKStwWvp9nXpLpCv6/TECHNOVA-%E2%80%93-National-Technology-Symposium?node-id=0-1&p=f&t=E4Nzlwr08eONZeWX-0)

## DESIGN STEPS:

### Step 1:
Create four desktop frames (`1440 × 1024`) in Figma: `Desktop_1_Home`, `Desktop_2_Event_Details`, `Desktop_3_Registration`, and `Desktop_4_Confirmation`.

### Step 2:
Add the official Saveetha Engineering College logo at the top center of all four screens on a plain light blue-gray background (`#EAF1F8`).

### Step 3:
Design the Home screen with the event title (`TECHNOVA`), subtitle, event date (`15 January 2027`), venue (`Main Auditorium, Saveetha Engineering College`), and `REGISTER` button.

### Step 4:
Design the Event Details screen with a simple heading (`EVENTS`), numbered list of four events, and `REGISTER` button.

### Step 5:
Design the Registration screen with four basic input fields (`NAME`, `ROLL NO`, `DEPT`, `EVENT`) and a `SUBMIT` button.

### Step 6:
Design the Confirmation screen with a `REGISTRATION SUCCESSFUL` message, event details, and a `HOME` button.

### Step 7:
Select the frames and generate the HTML + CSS code using the **Anima** plugin in Figma.

### Step 8:
Verify all four generated pages locally in the browser (minor `white-space: nowrap` fixes applied to prevent Arial/Helvetica label wrapping on Desktop 3 and heading wrapping on Desktop 4; two truncated closing CSS declarations completed to match Figma coordinates) and capture screenshots.

## CODE:

### `globals.css`
```css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold"), local("Arial Bold"), local("Arial");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular"), local("Arial");
}
```

### 1. Home Page (`Desktop_1_Home`)

#### `index.html`
```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="desktop-home">
      <img class="saveetha-logo" src="img/saveetha-logo.png" />
      <div class="text-wrapper">TECHNOVA</div>
      <div class="div">National Technology Symposium</div>
      <p class="p">Date : 15 January 2027</p>
      <p class="text-wrapper-2">Venue : Main Auditorium, Saveetha Engineering College</p>
      <img class="vector" src="img/vector.svg" />
      <div class="text-wrapper-3">REGISTER</div>
    </div>
  </body>
</html>
```

#### `style.css`
```css
.desktop-home {
  background-image: url(./img/image.svg);
  background-size: 100% 100%;
  width: 100%;
  min-width: 1440px;
  height: 1024px;
  position: relative;
}

.desktop-home .saveetha-logo {
  position: absolute;
  width: 70.14%;
  height: 95.12%;
  top: 4.88%;
  left: 29.86%;
}

.desktop-home .text-wrapper {
  position: absolute;
  width: 30.69%;
  height: 9.18%;
  top: 23.63%;
  left: 34.65%;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #0a2463;
  font-size: 78px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-home .div {
  position: absolute;
  width: 36.46%;
  height: 4.00%;
  top: 33.98%;
  left: 31.77%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #1e4b8f;
  font-size: 34px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-home .p {
  position: absolute;
  width: 21.18%;
  height: 3.32%;
  top: 45.12%;
  left: 39.41%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 28px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-home .text-wrapper-2 {
  position: absolute;
  width: 50.90%;
  height: 3.32%;
  top: 50.39%;
  left: 24.55%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 28px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-home .vector {
  position: absolute;
  width: 61.81%;
  height: 36.13%;
  top: 63.87%;
  left: 38.19%;
}

.desktop-home .text-wrapper-3 {
  position: absolute;
  width: 12.29%;
  height: 4.30%;
  top: 65.82%;
  left: 43.85%;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}
```

### 2. Event Details Page (`Desktop_2_Event_Details`)

#### `index.html`
```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="desktop-event">
      <img class="saveetha-logo" src="img/saveetha-logo.png" />
      <div class="text-wrapper">EVENTS</div>
      <div class="div">1. Paper Presentation</div>
      <div class="text-wrapper-2">2. Coding Contest</div>
      <div class="text-wrapper-3">3. UI/UX Challenge</div>
      <div class="text-wrapper-4">4. Tech Quiz</div>
      <img class="vector" src="img/image.svg" />
      <div class="text-wrapper-5">REGISTER</div>
    </div>
  </body>
</html>
```

#### `style.css`
```css
.desktop-event {
  background-image: url(./img/vector.svg);
  background-size: 100% 100%;
  width: 100%;
  min-width: 1440px;
  height: 1024px;
  position: relative;
}

.desktop-event .saveetha-logo {
  position: absolute;
  width: 70.14%;
  height: 95.12%;
  top: 4.88%;
  left: 29.86%;
}

.desktop-event .text-wrapper {
  position: absolute;
  width: 19.10%;
  height: 8.01%;
  top: 21.68%;
  left: 40.45%;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #0a2463;
  font-size: 68px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-event .div {
  position: absolute;
  width: 23.61%;
  height: 4.00%;
  top: 36.13%;
  left: 38.19%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 34px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-event .text-wrapper-2 {
  position: absolute;
  width: 20.21%;
  height: 4.00%;
  top: 42.38%;
  left: 39.90%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 34px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-event .text-wrapper-3 {
  position: absolute;
  width: 21.11%;
  height: 4.00%;
  top: 48.63%;
  left: 39.44%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 34px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-event .text-wrapper-4 {
  position: absolute;
  width: 13.89%;
  height: 4.00%;
  top: 54.88%;
  left: 43.06%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 34px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop-event .vector {
  position: absolute;
  width: 61.81%;
  height: 31.64%;
  top: 68.36%;
  left: 38.19%;
}

.desktop-event .text-wrapper-5 {
  position: absolute;
  width: 12.29%;
  height: 4.30%;
  top: 70.31%;
  left: 43.85%;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}
```

### 3. Registration Page (`Desktop_3_Registration`)

#### `index.html`
```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="desktop">
      <img class="saveetha-logo" src="img/saveetha-logo.png" />
      <div class="text-wrapper">REGISTRATION</div>
      <div class="div">NAME :</div>
      <img class="vector" src="img/vector-3.svg" />
      <div class="text-wrapper-2">ROLL NO :</div>
      <img class="img" src="img/vector-2.svg" />
      <div class="text-wrapper-3">DEPT :</div>
      <img class="vector-2" src="img/vector-5.svg" />
      <div class="text-wrapper-4">EVENT :</div>
      <img class="vector-3" src="img/image.svg" />
      <img class="vector-4" src="img/vector-4.svg" />
      <div class="text-wrapper-5">SUBMIT</div>
    </div>
  </body>
</html>
```

#### `style.css`
```css
.desktop {
  background-image: url(./img/vector.svg);
  background-size: 100% 100%;
  width: 100%;
  min-width: 1440px;
  height: 1024px;
  position: relative;
}

.desktop .saveetha-logo {
  position: absolute;
  width: 70.14%;
  height: 95.12%;
  top: 4.88%;
  left: 29.86%;
}

.desktop .text-wrapper {
  position: absolute;
  width: 34.03%;
  height: 7.81%;
  top: 20.31%;
  left: 32.99%;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #0a2463;
  font-size: 66px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .div {
  position: absolute;
  width: 20.00%;
  height: 3.32%;
  top: 35.16%;
  left: 16.81%;
  white-space: nowrap;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 28px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .vector {
  position: absolute;
  width: 61.15%;
  height: 65.87%;
  top: 34.13%;
  left: 38.85%;
}

.desktop .text-wrapper-2 {
  position: absolute;
  width: 20.00%;
  height: 3.32%;
  top: 43.55%;
  left: 16.81%;
  white-space: nowrap;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 28px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .img {
  position: absolute;
  width: 61.15%;
  height: 57.47%;
  top: 42.53%;
  left: 38.85%;
}

.desktop .text-wrapper-3 {
  position: absolute;
  width: 20.00%;
  height: 3.32%;
  top: 51.95%;
  left: 16.81%;
  white-space: nowrap;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 28px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .vector-2 {
  position: absolute;
  width: 61.15%;
  height: 49.07%;
  top: 50.93%;
  left: 38.85%;
}

.desktop .text-wrapper-4 {
  position: absolute;
  width: 20.00%;
  height: 3.32%;
  top: 60.35%;
  left: 16.81%;
  white-space: nowrap;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 28px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .vector-3 {
  position: absolute;
  width: 61.15%;
  height: 40.67%;
  top: 59.33%;
  left: 38.85%;
}

.desktop .vector-4 {
  position: absolute;
  width: 61.81%;
  height: 28.52%;
  top: 71.48%;
  left: 38.19%;
}

.desktop .text-wrapper-5 {
  position: absolute;
  width: 9.79%;
  height: 4.30%;
  top: 73.44%;
  left: 45.10%;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}
```

### 4. Confirmation Page (`Desktop_4_Confirmation`)

#### `index.html`
```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="desktop">
      <img class="saveetha-logo" src="img/saveetha-logo.png" />
      <div class="text-wrapper">REGISTRATION SUCCESSFUL</div>
      <div class="div">Thank you for registering</div>
      <p class="p">Event : TECHNOVA | Date : 15 January 2027</p>
      <p class="text-wrapper-2">Venue : Main Auditorium, Saveetha Engineering College</p>
      <img class="vector" src="img/vector.svg" />
      <div class="text-wrapper-3">HOME</div>
    </div>
  </body>
</html>
```

#### `style.css`
```css
.desktop {
  background-image: url(./img/image.svg);
  background-size: 100% 100%;
  width: 100%;
  min-width: 1440px;
  height: 1024px;
  position: relative;
}

.desktop .saveetha-logo {
  position: absolute;
  width: 70.14%;
  height: 95.12%;
  top: 4.88%;
  left: 29.86%;
}

.desktop .text-wrapper {
  position: absolute;
  width: 80.00%;
  height: 7.13%;
  top: 30.27%;
  left: 10.00%;
  white-space: nowrap;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #0a2463;
  font-size: 60px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .div {
  position: absolute;
  width: 26.32%;
  height: 3.81%;
  top: 41.60%;
  left: 36.84%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #1e4b8f;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .p {
  position: absolute;
  width: 37.50%;
  height: 3.03%;
  top: 50.39%;
  left: 31.25%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.desktop .text-wrapper-2 {
  position: absolute;
  width: 47.29%;
  height: 3.03%;
  top: 55.27%;
  left: 26.35%;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #222222;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.desktop .vector {
  position: absolute;
  width: 61.81%;
  height: 32.81%;
  top: 67.19%;
  left: 38.19%;
}

.desktop .text-wrapper-3 {
  position: absolute;
  width: 7.71%;
  height: 4.30%;
  top: 69.14%;
  left: 46.15%;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}
```

## OUTPUT:

### 1. Home (`Desktop_1_Home`)
![TECHNOVA Home Page](output_desktop1.png)

### 2. Event Details (`Desktop_2_Event_Details`)
![TECHNOVA Event Details Page](output_desktop2.png)

### 3. Registration (`Desktop_3_Registration`)
![TECHNOVA Registration Page](output_desktop3.png)

### 4. Confirmation (`Desktop_4_Confirmation`)
![TECHNOVA Confirmation Page](output_desktop4.png)

## RESULT:
The simple four-screen event registration web application (**TECHNOVA – National Technology Symposium**) for Saveetha Engineering College was designed in Figma, exported using the Anima plugin, tested locally across all four screens, and documented with output screenshots.
