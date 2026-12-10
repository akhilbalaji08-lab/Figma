# Ex09 Event Registration Web Application
# Date:5.12.2026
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

# CODE:
```
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="sec-logo" src="img/sec-logo-01as-1-1.png" />
<div class="text-wrapper" >SPORTS DAY</div>
<img class="images" src="img/images-1.png" />
<div class="div" >LOGIN</div>
<div class="text-wrapper-2" >REGISTER</div></div>
</body>
</html>

style.css

.iphone {
  background: linear-gradient(
    0deg,
    rgba(255, 255, 255, 1) 0%,
    rgba(255, 255, 255, 1) 100%
  );
  width: 100%;
  min-width: 399px;
  min-height: 874px;
  display: flex;
  flex-direction: column;
}

.iphone .sec-logo {
  width: 399px;
  height: 80px;
  margin-top: 51px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone .text-wrapper {
  margin-left: 44px;
  width: 310px;
  height: 58px;
  margin-top: 65px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #402021;
  font-size: 48px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .images {
  margin-left: 58px;
  width: 268px;
  height: 268px;
  margin-top: 34px;
  aspect-ratio: 1;
  object-fit: cover;
}

.iphone .div {
  margin-left: 70px;
  width: 256px;
  height: 83px;
  margin-top: 65px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #eb1919;
  font-size: 48px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .text-wrapper-2 {
  margin-left: 68px;
  width: 260px;
  height: 79px;
  margin-top: 9px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #cf2b2b;
  font-size: 48px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}


index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="sec-logo" src="img/sec-logo-01as-1-2.png" />
<div class="text-wrapper" >SPORTS DAY EVENTS</div>
<p class="CRICKET-VOLLEYBALL" >@ CRICKET<br/><br/>@VOLLEYBALL<br/><br/>@100 METER<br/><br/>@200 METER<br/><br/>@400 METER</p>
<div class="div" >NEXT</div></div>
</body>
</html>

style.css

.iphone {
  overflow: hidden;
  background: linear-gradient(
    0deg,
    rgba(255, 255, 255, 1) 0%,
    rgba(255, 255, 255, 1) 100%
  );
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  display: flex;
  flex-direction: column;
}

.iphone .sec-logo {
  margin-left: 5px;
  width: 393px;
  height: 80px;
  margin-top: 47px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone .text-wrapper {
  margin-left: -3px;
  width: 402px;
  height: 131px;
  margin-top: 35px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 48px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .CRICKET-VOLLEYBALL {
  margin-left: 118px;
  width: 219px;
  height: 283px;
  margin-top: 23px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #813030;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .div {
  margin-left: 100px;
  width: 202px;
  height: 70px;
  margin-top: 69px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ff0000;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
 

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="sec-logo" src="img/sec-logo-01as-1-2.png" />
<div class="text-wrapper" >EVENT REGISTRATION</div>
<div class="div" >FILL THE DETAILS</div>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="rectangle-9" ></div>
<div class="text-wrapper-2" >Full Name</div>
<div class="text-wrapper-3" >Register Number</div>
<div class="text-wrapper-4" >Department</div>
<div class="text-wrapper-5" >Mobile Number</div>
<div class="text-wrapper-6" >Email ID</div>
<div class="text-wrapper-7" >Event To Register</div>
<div class="text-wrapper-8" >Age</div>
<div class="text-wrapper-9" >Gender</div>
<div class="text-wrapper-10" >REGISTER</div>
<div class="text-wrapper-11" >FULL NAME</div>
<div class="text-wrapper-12" >Gender</div>
<div class="text-wrapper-13" >Age</div>
<div class="text-wrapper-14" >Rg.No.</div>
<div class="text-wrapper-15" >Department</div>
<div class="text-wrapper-16" >Mobile No.</div>
<div class="text-wrapper-17" >Email ID</div>
<div class="text-wrapper-18" >Event Name</div></div>
</body>
</html>


style.css


.iphone {
background: linear-gradient(
0deg,
rgba(255, 255, 255, 1) 0%,
rgba(255, 255, 255, 1) 100%
);
width: 100%;
min-width: 402px;
min-height: 874px;
position: relative;
}
.iphone .sec-logo {
position: absolute;
top: 55px;
left: 1px;
width: 382px;
height: 77px;
aspect-ratio: 4.97;
}
.iphone .text-wrapper {
top: 135px;
left: 27px;
font-family: "Inter-ExtraBold", Helvetica;
font-weight: 800;
color: #f99a02;
font-size: 32px;
position: absolute;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .div {
position: absolute;
top: 189px;
left: 110px;
font-family: "Inclusive Sans-Bold", Helvetica;
font-weight: 700;
color: #000000;
font-size: 20px;
text-align: center;
letter-spacing: 0;
line-height: normal;
white-space: nowrap;
}
.iphone .rectangle {
position: absolute;
top: 311px;
left: 27px;
width: 339px;
height: 22px;
background-color: #f99a02;
border-radius: 10px;
}
.iphone .rectangle-2 {
position: absolute;
top: 369px;
left: 27px;
width: 339px;
height: 22px;
background-color: #f99a02;
border-radius: 10px;
}
.iphone .rectangle-3 {
position: absolute;
top: 427px;
left: 27px;
width: 339px;
height: 22px;
background-color: #f99a02;
border-radius: 10px;
}
.iphone .text-wrapper-4 {
position: absolute;
top: 468px;
left: 34px;
font-family: "IM FELL Great Primer-Regular", Helvetica;
font-weight: 400;
color: #000000;
font-size: 14px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-5 {
top: 526px;
left: 34px;
font-family: "IM FELL Great Primer-Regular", Helvetica;
color: #000000;
font-size: 14px;
position: absolute;
font-weight: 400;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-6 {
position: absolute;
top: 584px;
left: 34px;
font-family: "IM FELL Great Primer-Regular", Helvetica;
font-weight: 400;
color: #000000;
font-size: 14px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-7 {
position: absolute;
top: 642px;
left: 34px;
font-family: "IM FELL Great Primer-Regular", Helvetica;
font-weight: 400;
color: #000000;
font-size: 14px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-8 {
position: absolute;
top: 350px;
left: 34px;
font-family: "IM FELL Great Primer-Regular", Helvetica;
font-weight: 400;
color: #000000;
font-size: 14px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-9 {
position: absolute;
top: 291px;
left: 0;
width: 112px;
font-family: "IM FELL Great Primer-Regular", Helvetica;
font-weight: 400;
color: #000000;
font-size: 14px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-10 {
position: absolute;
top: 743px;
left: 104px;
width: 206px;
font-family: "Jaro-Regular", Helvetica;
font-weight: 400;
color: #fff6f6;
font-size: 32px;
text-align: center;
letter-spacing: 0;
line-height: normal;
white-space: nowrap;
}
.iphone .text-wrapper-11 {
position: absolute;
top: 256px;
left: 39px;
width: 85px;
font-family: "Hahmlet-Regular", Helvetica;
font-weight: 400;
color: #fffafa;
font-size: 11px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-12 {
position: absolute;
top: 313px;
left: 23px;
width: 85px;
font-family: "Hahmlet-Regular", Helvetica;
font-weight: 400;
color: #fffafa;
font-size: 11px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
iphone .text-wrapper-13 {
position: absolute;
top: 369px;
left: 40px;
width: 31px;
font-family: "Hahmlet-Regular", Helvetica;
font-weight: 400;
color: #fffafa;
font-size: 11px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-14 {
position: absolute;
top: 428px;
left: 34px;
width: 56px;
font-family: "Hahmlet-Regular", Helvetica;
font-weight: 400;
color: #fffafa;
font-size: 11px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-15 {
position: absolute;
top: 486px;
left: 32px;
width: 86px;
font-family: "Hahmlet-Regular", Helvetica;
font-weight: 400;
color: #fffafa;
font-size: 11px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-15 {
position: absolute;
top: 486px;
left: 32px;
width: 86px;
font-family: "Hahmlet-Regular", Helvetica;
font-weight: 400;
color: #fffafa;
font-size: 11px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-16 {
top: 544px;
left: 32px;
width: 86px;
font-family: "Hahmlet-Regular", Helvetica;
color: #fffafa;
font-size: 11px;
position: absolute;
font-weight: 400;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-17 {
position: absolute;
top: 602px;
left: 27px;
width: 86px;
font-family: "Hahmlet-Regular", Helvetica;
font-weight: 400;
color: #fffafa;
font-size: 11px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-18 {
top: 660px;
left: 38px;
width: 86px;
font-family: "Hahmlet-Regular", Helvetica;
font-weight: 400;
color: #fffafa;
font-size: 11px;
position: absolute;
text-align: center;
letter-spacing: 0;
line-height: normal;
}


index.html


<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="sec-logo" src="img/sec-logo-01as-1-3.png" />
<div class="text-wrapper" >THANK YOU!</div>
<div class="div" >Registration successfull</div>
<p class="p" >Your sports day registration has been submitted successfully.</p>
<div class="rectangle" ></div>
<div class="text-wrapper-2" >BACK TO HOME</div>
<p class="text-wrapper-3" >For queries,contact the sports department</p></div>
</body>
</html>


style.css





.iphone {
background: linear-gradient(
0deg,
rgba(255, 255, 255, 1) 0%,
rgba(255, 255, 255, 1) 100%
);
width: 100%;
min-width: 402px;
min-height: 874px;
position: relative;
}
.iphone .sec-logo {
position: absolute;
top: 61px;
left: 0;
width: 382px;
height: 77px;
aspect-ratio: 4.97;
}
.iphone .text-wrapper {
position: absolute;
top: 302px;
left: 16px;
width: 350px;
font-family: "Holtwood One SC-Regular", Helvetica;
font-weight: 400;
color: #0050ff;
font-size: 36px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .div {
position: absolute;
top: 370px;
left: 72px;
font-family: "Hind Siliguri-Regular", Helvetica;
font-weight: 400;
color: #0050ff;
font-size: 24px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
iphone .p {
position: absolute;
top: 424px;
left: 19px;
width: 367px;
font-family: "Gemunu Libre-Bold", Helvetica;
font-weight: 700;
color: #000000;
font-size: 20px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .rectangle {
position: absolute;
top: 506px;
left: 47px;
width: 311px;
height: 54px;
background-color: #ff0000;
border-radius: 17px;
}
.iphone .text-wrapper-2 {
position: absolute;
top: 514px;
left: 68px;
width: 271px;
font-family: "Gasoek One-Regular", Helvetica;
font-weight: 400;
color: #ffffff;
font-size: 24px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
iphone .p {
position: absolute;
top: 424px;
left: 19px;
width: 367px;
font-family: "Gemunu Libre-Bold", Helvetica;
font-weight: 700;
color: #000000;
font-size: 20px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .rectangle {
position: absolute;
top: 506px;
left: 47px;
width: 311px;
height: 54px;
background-color: #ff0000;
border-radius: 17px;
}
.iphone .text-wrapper-2 {
position: absolute;
top: 514px;
left: 68px;
width: 271px;
font-family: "Gasoek One-Regular", Helvetica;
font-weight: 400;
color: #ffffff;
font-size: 24px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}
.iphone .text-wrapper-3 {
position: absolute;
top: 571px;
left: 66px;
width: 273px;
font-family: "Hind Kochi-Medium", Helvetica;
font-weight: 500;
color: #000000;
font-size: 14px;
text-align: center;
letter-spacing: 0;
line-height: normal;
}




```
# OUTPUT:

![alt text](<Screenshot 2026-12-10 221544.png>)

![alt text](<Screenshot 2026-12-10 221606.png>)

![alt text](<Screenshot 2026-12-10 221618.png>)

![alt text](<Screenshot 2026-12-10 221630.png>)

![alt text](<Screenshot 2026-12-10 221649.png>)


# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
