# Ex.05 Complex Problem: Restaurant Website
## Date:12/12/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
<head>
    <title>ANU-HOME</title>
    <link rel="stylesheet" href="page 1.css">
</head>
<body>
<nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMINISTRATION</a>
    <a href="contact.html">CONTACT</a>
</nav>
<center>
<h1>ANU RESTAURANT</h1>
<div class="home-content">
    <h2>THE TASTE OF KERALA</h2>
    <p><i>"Good Food, Great Memories,Beautiful moments."</i></p>
    <p>
       Every meal is a special moment to enjoy.
       Dishes prepared with love and fresh ingredients.
    </p>
    <div class="restaurant-images">
        <img src="image 1.jpg" width="550" height="400">
        <img src="image 2.jpg" width="550" height="400">
    </div>
</div>
</center>
<footer>
    <h3>Havanthika S(26018964)</h3>
</footer>
</body>
</html>

page 1.css
body {
    margin: 0;
    padding: 0;
    background-color:rgb(235, 238, 239);
    background-image:url(bg2.png);    
}
header{
    background-color:rgb(2, 82, 77);
    text-decoration:solid;
    color:black;
    padding: 30px;
}
nav {
    background-color:rgb(9, 1, 21);
    text-align:center;
    padding: 20px;
}
nav a{
    color: rgb(246, 222, 222);
    text-decoration:solid;
    margin: 25px;
    font-weight:200;
}
nav a:hover{
    color:rgb(125, 210, 241);
}
.HEAD{   
    bacckground-size: cover;
    background-position: center;
    height: 400px;
    text-align: center;
    color:rgb(231, 148, 23);
    padding-top:0px;
}
.head2{
    background-color: mediumvioletred;
    color:rgb(217, 238, 238);
    padding: 12px 25px;
    text-decoration: none;}
.abt{
    background-color:rgb(19, 11, 17);
    text-align: center;
    padding: 30px;
    color:rgb(232, 227, 227);
}
footer{
    background-color: darkcyan;
    color:white;
    text-align:left;
    padding:35px;
    margin-top:40px;
}

menu.html
<html>
<head>
    <title> Kerala Food Menu</title>
    <link rel="stylesheet" href="page 2.css">
</head>
<body>
    <header>
        <h1>KERALA FOOD MENU</h1>
        <p><b>"Taste the Tradition of God's Own Country!"</b></p>
    </header>
    <nav>
        <a href="Home.html"><b><u>HOME</u></b></a>
        <a href="menu.html"><b><u>MENU</u></b></a>
        <a href="admin.html"><b><u>ADMINISTRATION</u></b></a>
        <a href="contact.html"><b><u>CONTACT</u></b></a>
    </nav>
    <h2 class="dishes">Experience the Authentic Taste of Kerala</h2>
    <div class="dish2">
    <div class="dish3">
    <div class="imag">
    <img src="page2.webp">
    </div>
        <h3>Tender Coconut Dosa</h3>
        <p>Price: Rs 100</p>
    </div>
        <div class="dish3">
            <div class="imag">
            <img src="page4.jpg">
            </div>
            <h3>Traditional Food of kerala</h3>
            <p>Price: Rs 150</p>
        </div>
        <div class="dish3">
            <div class="imag">
            <img src="page5.gif">
            </div>
            <h3>Nandan Masala Dosa</h3>
            <p>Price: Rs 80</p>
        </div>
        <div class="dish3">
            <div class="imag">
            <img src="page10.jpg">
            </div>
            <h3>chicken chukka</h3>
            <p>Price: Rs 120</p>
        </div>
        <div class="dish3">
            <div class="imag">
            <img src="page3.webp">
            </div>
            <h3>Kerala Breakefast menu</h3>
            <p>Price: Rs 100</p>
        </div>
        <div class="dish3">
            <div class="imag">
            <img src="image11.jpg">
            </div>
            <h3>Thattu Dosa</h3>
            <p>Price: Rs 90</p>
        </div>
    </div>
    <footer>
        <h3>Havanthika S(26018964)</h3>
    </footer>
</body>
</html>

page 2.css
body
{
    margin: 0;
    background: linear-gradient(-45deg,black,indigo,magenta);
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
header {
    background-color:rgb(3, 3, 4);
    color: rgb(249, 240, 240);
    text-align: center;
    padding: 25px;
}
nav {
    background-color: rgb(63, 49, 153);
    text-align: center;
    padding: 15px;
}
nav a {
    color: rgb(248, 246, 246);
    text-decoration:dotted;
    margin: 20px;
    font-weight: bold;
}
nav a:hover {
    color: rgb(237, 79, 158);
}
.dishes{
    text-align: center;
    color: rgba(239, 225, 225, 0.903);
    margin: 30px;
}
.dish2{
    display: flex;
    color:rgb(7, 9, 11);
    justify-content: space-around;
    align-items:stretch;
    gap:15px;
    padding:0 20px;
}
.dish3{
    background-color: white;
    flex:1;
    width: 15%;
    padding: 8px;
    text-align: center;
    border: 1px solid rgb(62, 9, 69);
    box-sizing:border-box;
}
.dish3 h3{
    color:#222;
    margin:12px 0 6px;
}
.dish p{
    color:#222;
    margin:0 0 10px;
}
.imag{
    width:100%;
    height:180px;
    overflow:hidden;
}
.imag img{
    width:100%;
    heigth:100%;
    object-fit:cover;
    display:block;
}
footer{
    background-color: rgb(33, 192, 246);
    color:white;
    text-align:left;
    padding:35px;
    margin-top:40px;
    margin-bottom:0px;
}

admin.html
<html>
<head>
    <title>ADMIN</title>
    <link rel="stylesheet" href="page3.css">
</head>
<body>
    <header>
        <h1>OUR ADMINS</h1>
    <nav>
        <a href="Home.html"><b><u>HOME</u></b></a>
        <a href="menu.html"><b><u>MENU</u></b></a>
        <a href="admin.html"><b><u>ADMINISTRATION</u></b></a>
        <a href="contact.html"><b><u>CONTACT</u></b></a>
    </nav>
    <h2 class="heading">Our Management Team</h2>
    <div class="food-container">
        <div class="dish3">
            <img src="WhatsApp Image 2026-12-11 at 9.43.49 PM.jpeg">
            <h3>Havanthika S</h3>
            <p>FOUNDER</p>
        </div>
        <div class="dish3">
            <img src="vijay 1.jpg">
            <h3>Vijay</h3>
            <p>CO-FOUNDER</p>
        </div>
        <div class="dish3">
            <img src="vijay 2.jpg">
            <h3>Vijay Deverakonda</h3>
            <p>CEO</p>
        </div>
        <br><br>
        <div class="dish3">
            <img src="virot 1.jpg">
            <h3>Virat Koli</h3>
            <p>MANAGER</p>
        </div>
        <div class="dish3">
            <img src="suriya.jpg">
            <h3>Suriya</h3>
            <p>ASST MANAGER</p>
        </div>
        <div class="dish3">
            <img src="salman.jpg">
            <h3>Dulquer Salmaan</h3>
            <p>HEAD CHEF</p>
        </div><br><br>
    </div>
    <footer>
        <h3>HAVANTHIKA S(26018964)</h3>
    </footer>
</body>
</html>

page3.css
body
{
    margin: 0;
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
header {
    background-color:rgb(248, 241, 241);
    color: blue;
    text-align: center;
    padding: 20px;
}
nav {
    background-color: rgb(204, 34, 161);
    text-align: center;
    padding: 20px;
}
nav a {
    color: rgb(98, 214, 253);
    text-decoration: none;
    margin: 20px;
    font-weight: bold;
}
nav a:hover {
    color:purple;
}
.heading{
    text-align: center;
    color: blue;
    margin: 30px;
}
.food-container{
    background: linear-gradient(-45deg,black,indigo,magenta);
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}
.dish3{
    background-color: white;
    width: 170px;
    height:auto;
    margin: 15px;
    padding: 10px;
    text-align: center;
    border: 1px solid brown;
}
.dish3 img{
    width: 100%;
    height: 180px;
    object-fit: cover;
    display:block;
}
.dish3 h3{
     color:rgb(2, 9, 8);
     margin:12px 0 4px;
     font-size:16px;
}
.dish3 p{
    margin:0;
    color:gold
}
footer{
    background-color: darkcyan;
    color:white;
    text-align:left;
    padding:30px;
    margin-top:auto;
}

contact.html
<html>
<head>
    <title>Contact</title>
    <link rel="stylesheet" href="page4.css">
</head>
<body>
<center>
<nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMINISTRATION</a>
    <a href="contact.html">CONTACT</a>
</nav>
<h1>CONTACT</h1>

<div class="contact-info">

    <h2>Visit us at:</h2>

    <p>
        Anu Restaurant<br>
        123, Anna nagar ,<br>
        Riverside Street, CA 173081<br>
        India
    </p>

    <h2>Phone:</h2>
    <p>+91 98765 43210</p>

    <h2>Email ID:</h2>
    <p>anu@gmail.com</p>

</div>
</center>
<footer>
    Havanthika S(26018964)
</footer>

</body>
</html>

page4.css
body {
    margin: 0;
    padding: 0;
    background-image:url(bg.png);
    background-color: rgb(76, 199, 251);}   
header {
    background-color: rgb(115, 89, 171);
    color: rgb(255, 255, 255);
    text-align: center;
    padding: 20px;
}
nav {
    background-color: rgb(1, 0, 1);
    text-align: center;
    padding: 10px;
}
nav a {
    color: rgb(11, 217, 228);
    text-decoration: none;
    margin: 20px;
    font-weight: bold;
}
nav a:hover {
    color:rgb(18, 6, 2);
}
.details{
    background-color: white;
    width: 60%;
    margin: 40px auto;
    padding: 30px;
    text-align: center;
    border: 10px solid 
    rgb(12, 0, 12);
    <img src=""
}
.details h2 {
    color: brown;
}
.details h3 {
    color:chocolate;
}
footer {
    background-color: darkcyan;
    color: white;
    text-align:left;
    padding: 15px;
    margin-top: 30px;
}

```

## OUTPUT:
![alt text](<Screenshot (130).png>)
![alt text](<Screenshot (131).png>)
![alt text](<Screenshot (132).png>)
![alt text](<Screenshot (133).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
