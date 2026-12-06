# Ex.05 Complex Problem: Restaurant Website
## Date:06.12.26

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
<html>
    <head>
        <link href="home.css" rel="stylesheet">
    </head>
    <body class="body">
        <nav class="navi">
            <a href="home.html" >HOME</a>
            <a href="menu.html" >MENU</a>
            <a href="contact.html" >CONTACT</a>
            <a href="admin.html" >ADMIN</a>
        </nav>
        <h1 class="title">sam restaurant</h1>


<div class="cards">
    <img src="inside restaurant.png" height="250px" width="250px" >
    <img src="serving-food.jpg" height="250px" width="250px">
</div>

<p class="sub">
    Welcome to Sam Restaurant!
    Enjoy delicious food,
    Every visit is made special for you.
</p>
<footer class="foot">
     Developed By selvanmano &copy;
</footer>

    </body>
</html>


.body{
    background-image:url("restaurant-interior.jpg");
    background-repeat:no-repeat;
    background-size: cover;
}
.title{
    font-family:'Georgia', serif;
    color:#e9e9dd;
    font-weight: bold;
    font-size:80px;
    text-align: center;
    display:flex;
    justify-content:space-around;
    padding-top: 60px;
    
}
.sub{
    font-family: 'Georgia', serif;
    color:#fcf9f3;
    font-size:30px;
    text-align: center;
    margin: 10px 20px;
}
.navi{
    background-color: #137c62;
    display:flex;
    justify-content: space-around;
    position:fixed;
    left:0%;
    right: 0%;
    top:0%;
    padding:12px;
}
.navi a{
    display:flex;
    color:#e6e3de;
    justify-content:space-around;
    font-family: 'Georgia', serif;
    font-size:17px;
    font-weight:normal;
    letter-spacing:1.5px;
    text-decoration:none;
}
.navi a:hover{
    text-decoration:underline;
}
.foot{
    background-color: #183D32;
    padding-bottom:1%;
    text-align:center;
    position:fixed;
    color:#F5D7A1;
    left:0%;
    bottom:0%;
    right:0%;
}
.cards {
    display: flex;
    justify-content: center;   
    margin: 30px 0;
    padding: 60;
}

.cards img {
    width: 500px;              
    max-width: 90%;
    height: 350px;
    object-fit: cover;         
    border-radius: 15px;
    border: 3px solid #ffd889;
    padding: 5;
}


<html>
    <head>
        <link rel="stylesheet" href="menu.css">
    </head>
    <body class="body">
        <nav class="navi">
            <a href="home.html" >HOME</a>
            <a href="menu.html" >MENU</a>
            <a href="contact.html" >CONTACT</a>
            <a href="admin.html" >ADMIN</a>
        </nav>
        <h1>MENU</h1>
        <div class="cards">
            <div class="card">
                <img src="burger.png" height="250px" width="250px">
                <h3>Burger</h3>
                <p>Rs. 120</p>
            </div>
            <div class="card">
                <img src="piza.jpg" height="250px" width="250px">
                <h3>Piza</h3>
                <p>Rs. 150</p>
            </div>
            <div class="card">
                <img src="cold coffee.png" height="250px" width="250px">
                <h3>Cold coffee</h3>
                <p>Rs. 180</p>
            </div>
            <div class="card">
                <img src="french fires.png" height="300px" width="250px">
                <h3>French fires</h3>
                <p>Rs. 200</p>
            </div>
        </div>
        <footer class="foot">
            Designed And Developed By selvanmano &copy;
        </footer>
    </body>

</html>


.body{
    background-image: url("restaurant-interior.jpg");
    background-repeat:no-repeat;
    background-size:cover;
}
h1{
    text-align: center;
    padding-top: 10%;
    color: #F5E6CA;
    font-family: 'Georgia', serif;
    font-size: 45px;
    font-weight: bold;
}
.foot{
    background-color: #183D32;
    padding-bottom:1%;
    text-align:center;
    position:fixed;
    color:#F5D7A1;
    left:0%;
    bottom:0%;
    right:0%;
    font-family: 'Georgia', serif;
    font-size: 16px;
}
.navi{
    background-color: #183D32;
    display:flex;
    justify-content: space-around;
    position:fixed;
    left:0%;
    right: 0%;
    top:0%;
    padding:12px;
}
.navi a{
    display:flex;
    color:#F5D7A1;
    justify-content: space-around;
    text-decoration: none;
    font-family: 'Georgia', serif;
    font-size: 17px;
}
.navi a:hover{
    text-decoration:underline;
}


.cards {
    display: flex;
    gap: 15px;
    justify-content: space-around;
    margin-top: 80px;
    flex-wrap: wrap;       
}

.card {            
    display: flex;
    flex-direction: column;     
    align-items: center;        
    background-color: #FFF3DC;
    border: 1px solid #183D32;
    border-radius: 50%;
    padding: 20px;
    text-align: center;
}

.card img {
    width: 250px;
    height: 250px;
    object-fit: cover;
    border-radius: 50%;
}

.card h3 {
    color: #183D32;
    font-family: 'Georgia', serif;
    font-size: 23px;
    font-weight: bold;
}

.card p {
    color: #8B5E3C;
    font-family: 'Georgia', serif;
    font-size: 19px;
    font-weight: bold;
}

contact.html
<html>
    <head>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body class="body">
        <nav class="navi">
            <a href="home.html" >HOME</a>
            <a href="menu.html" >MENU</a>
            <a href="contact.html" >CONTACT</a>
            <a href="admin.html" >ADMIN</a>
        </nav>
        <h1>CONTACT</h1>
        <h2>Email:sam restaurant@gmail.com</h2>
        <h2>Ph.No:9003165xx</h2>
        <h2>address:Ambattur, Chennai</h2>
         <h2>Our Opening Hours</h2>
         <h2>Monday - Saturday: 10 AM - 10 PM</h2>
        <h2>Sunday: 11 AM - 9 PM</h2>
        <h2>Thank You For Visiting!</h2>
        <footer class="foot">
            Designed And Developed By selvanmano &copy;
        </footer>
    </body>



</html>


.navi{
    background-color: #244C40;
    display:flex;
    justify-content: space-around;
    position:fixed;
    left:0%;
    right: 0%;
    top:0%;
    padding:14px;
}
.navi a{
    display:flex;
    color:#FFE4B5;a
    justify-content: space-around;
    text-decoration: none;
    font-family: 'Trebuchet MS', sans-serif;
    font-size:18px;
}
.navi a:hover{
    text-decoration:underline;
}
.foot{
    background-color: #244C40;
    padding-bottom:0%;
    text-align:center;
    position:fixed;
    color:#b39355;
    left:0%;
    bottom:0%;
    right:0%;
    font-family: 'Trebuchet MS', sans-serif;
    font-size:14px;
}
.body{
    background-image:url(restaurant-interior.jpg);
    background-size: cover;
    background-repeat: no-repeat;
}
h1{
    text-align: center;
    padding-top: 5%;
    color: #FFF0D0;
    font-family: 'Palatino Linotype', serif;
    font-size:50px;
    font-weight:bold;
}
h2{
    color:#d6d3ce;
    text-align: center;
    text-decoration: underline;
    font-family: 'Palatino Linotype', serif;
    font-size:3.5em;
    font-weight:normal;
}

<html>
    <head>
        <link rel="stylesheet" href="admin.css">
    </head>
    <body class="body">
        <h1>ADMIN TEAM</h1>
        <nav class= "navi">
            <a href="home.html" >HOME</a>
            <a href="menu.html" >MENU</a>
            <a href="contact.html" >CONTACT</a>
            <a href="admin.html" >ADMIN</a>
        </nav>
        <div class="cards">
        <div class="card">
        <img src="sam.jpeg" height="300px" width="300px">
        <h3>Selvanmano</h3>
        <P>Founder</P>
        </div>
        <div class="card">
        <img src="chef dhanu.png" height="300px" width="300px">
        <h3>Dhanu</h3>
        <p>ceo</p>
        </div>
        <div class="card">
        <img src="sashi.png" height="300px" width="300px">
        <h3>Sashi</h3>
        <p>Cheif chef</p>
        </div>
        </div>
        <footer class="foot">
            Designed And Developed By selvanmano &copy;
        </footer>


    </body>







</html>


.navi{
    background-color: #183D32;
    display:flex;
    justify-content: space-around;
    position:fixed;
    left:0%;
    right: 0%;
    top:0%;
    padding:12px;
}
.navi a{
    display:flex;
    color:#F5D7A1;
    justify-content: space-around;
    text-decoration: none;
    font-family: 'Georgia', serif;
    font-size:17px;
}
.navi a:hover{
    text-decoration:underline;
}
.body{
    background-image:url(restaurant-interior.jpg);
    background-size: cover;
    background-repeat: no-repeat;
}
h1{
    text-align: center;
    padding-top: 5%;
    color: #F5E6CA;
    font-family: 'Georgia', serif;
    font-size:45px;
    font-weight:bold;
}
.foot{
    background-color: #183D32;
    padding-bottom:1%;
    text-align:center;
    position:fixed;
    color:#F5D7A1;
    left:0%;
    bottom:0%;
    right:0%;
    font-family: 'Georgia', serif;
    font-size:16px;
}
.cards {
    display: flex;
    gap: 5px;
    justify-content: space-around;
    margin-top: 100px;
    flex-wrap: wrap;       
}

.card {            
    display: flex;
    flex-direction: column;     
    align-items: center;
    padding: 50px;
    text-align: center;
}

.card img {
    width: 100%;
    height: 500px;
    image-size: cover;
    border-radius: 8px;
}

.card h3 {
    color: #ffffff;
    font-family: 'Georgia', serif;
    font-size: 5em;
    font-weight:bold;
}

.card p {
    color: #e4dede;
    font-family: 'Georgia', serif;
    font-size: 3em;
}
```


## OUTPUT:
![alt text](<Screenshot (86).png>)
 ![alt text](<Screenshot (85).png>) 
 ![alt text](<Screenshot (84).png>) 
 ![alt text](<Screenshot (83).png>)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
