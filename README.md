# Ex.05 Complex Problem: Restaurant Website
## Date:27.11.2026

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
1.home.html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <title>My web page</title>
        <link href="style1.css" rel="stylesheet">
    </head>
        <body align ="center" bgcolor="#F5F5DC">
            
            <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>
            </nav>
            
            <h1>SAKURA SPICE</h1>
        
        <div class="container">
             <div class="image">
                 <img src="sakura.avif" alt="Sakura Spice" width="700" height="600" align="left">
             </div>

            <div class="content">

            <h2>Indo-Japanese Fusion!</h2>

            <p><b>Welcome to our restaurant!
                <br>
                いらっしゃいませ (Irasshaimase)
            </b>
            </p>

            <p>
                <b>A beautiful blend of two cultures and flavours.</b>
            </p>

            <p>
                <b>"Indulge in a culinary journey that combines the best of Indian and Japanese cuisines"</b>
                <br>
                
                <b>Two Cultures, One Flavour
                <br>
                Where India meets Japan!</b>
            </p>
            <p>
                <b>インドと日本の味をひとつに
                    <br>

Bringing the flavours of India and Japan together.</b>
            </p>

           </div>

    </div>
            
           
            <footer>
                &copy; Deepshika.S - 26008136 (All rights reserved)
            </footer>

        </body>
   
</html>

2.style1.css
body
{
    margin: 0;
    background-color:F5EBD7;
    padding: 20px;
    font-family: Georgia, serif;
    text-align: center;
}
nav
{
    background-color: maroon;
    padding: 10px;
    text-align: center;
    position:fixed;
    top:0;
    left:0;
    width: 100%;

}
nav a
{
    color:white;
    margin: 30px;
    font-size: 18px;
    text-decoration: none;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    
   
}
h1
{
    color:maroon;
    text-align:center;
    font-size: 38px;
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif
    padding: 20px;
}


.container {
    display: flex;
    align-items: center;
    justify-content: space-around;
    padding: 10px;
    font-size: 18px;
    font-family:'Courier New', Courier, monospace
}
.image {
    width: 65%;
}
.image img {
    width: 100%;
    height: 500px;
    object-fit: cover;
    border-radius: 18px;
}
.content {
    width: 50%;
    text-align: center;
    padding: 10px;
}

h2
{
    font-size: 28px;
    color:maroon;
    text-align:center;
}
.content p {
    font-size: 20px;
    line-height: 1.8;
}
footer
{
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 20px;
    position:fixed;
    bottom:0;
    width: 100%;
    left:0;
}
3.menu.html
<!DOCTYPE html>
<html>
    <head>
        <title>My web page2</title>
        <link href="style2.css" rel="stylesheet">
    </head>
    <body>
        
        <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>

        </nav>
        <div class="food">
            <h1>MENU</h1>
            <div class="menu-item">
                <img src="wasaabi.png" alt="Wasaabi">
                <h2>Wasaabi chaat</h2>
                <p>A delicious blend of spices and flavors.</p>
                <p>Price:₹180</p>
            </div>
            <div class="menu-item">
                <img src="sushi.png" alt="Sushi">
                <h2>Tandoori Sushi</h2>
                <p>Fresh and flavorful Indo-Japanese delicacy.</p>
                <p>Price:₹250</p>
            </div>
            <div class="menu-item">
                <img src="Ramen.png" alt="Ramen">
                <h2>Curry Ramen</h2>
                <p>A comforting bowl of Indo-Japanese noodles in broth.</p>
                <p>Price:₹200</p>
            </div>
            <div class="menu-item">
                <img src="tempura.jpg" alt="Tempura">
                <h2>Tempura Pakora</h2>
                <p>Crispy and flavorful fusion of Japanese and Indian cuisine.</p> 
                <p>Price:₹150</p> 
            </div>
            <div class="menu-item">
                <img src="teriyaki.png" alt="Teriyaki">
                <h2>Teriyaki paneer skewers</h2>
                <p>A total flavor overload of Teriyaki and paneer.</p>
                <p>Price:₹220</p>

            </div> 
            <div class="menu-item">
                <img src="curry1.png" alt="Curry">
                <h2>Miso Butter Naan</h2>
                <p>A delightful combination of miso paste and buttery naan.</p>
                <p>Price:₹180</p>
            </div>        
        
        <footer>
                &copy; Deepshika.S - 26008136 (All rights reserved)
        </footer>

        
        
    </body>
</html>
4.style2.css
body
{

    background-image: url("back.jpg");
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
    background-attachment: fixed;
    padding: 20px;
    font-family: Georgia, serif;
    text-align: center;
}
nav
{
    background-color: maroon;
    padding: 10px;
    text-align: center;
    position:fixed;
    top:0;
    left:0;
    width: 100%;

}
nav a
{
    color:white;
    margin: 30px;
    font-size: 18px;
    text-decoration: none;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;

}
.food h1
{
    color:#FFF0DC;
    font-size: 40px;
    margin: 30px;
}

.menu-item
{
    background-color: white;
    display: inline-block;
    width: 170px;
    margin: 20px;
    padding: 10px;
    border-radius: 15px;
    border: 2px solid #800000;
    height: 380px;
    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
    background-color: #FFF0DC;
    vertical-align: top;

}

/* Food images */
.menu-item img
{
    width: 170px;
    height: 190px;
    border-radius: 12px;

}
.menu-item h2
{
    color: maroon;
}



footer
{
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 20px;
    position:fixed;
    bottom:0;
    width: 100%;
    left:0;
}
5.admin.html
<html>
    <head>
        
        <body>
            <link href="style3.css" rel="stylesheet">
            <title>My web page3</title>

            
        </body>
         <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>
        </nav>
              <h1>ADMINISTRATION TEAM</h1>
              <div class="admin">
                <div class="admin-item">
                    <img src="deepshika.jpeg" alt="Deepshika">
                    <h2>Deepshika.S</h2>
                    <p>CEO</p>
                </div>
                <div class="admin-item">
                    <img src="virat.jpg" alt="Virat Kohli">
                    <h2>Virat Kohli</h2>
                    <p>Marketing Manager</p>
                </div>
                <div class="admin-item">
                    <img src="smriti.jpg" alt="Smriti Mandhanna">
                    <h2>Smriti Mandhanna</h2>
                    <p>Operations Manager</p>
                </div>
                <div class="admin-item">
                    <img src="siva.jpg" alt="Sivakarthikeyan">
                    <h2>Sivakarthikeyan</h2>
                    <p>HR Manager</p>
                </div>
                <div class="admin-item">
                    <img src="steve.jpg" alt="Steve">
                    <h2>Steve</h2>
                    <p>Executive chef</p>
                </div>
                <div class="admin-item">
                    <img src="kl rahul.jpg" alt="KL Rahul">
                    <h2>KL Rahul</h2>
                    <p>Customer Service Manager</p>
                </div>
                <div class="content">
                    <p><b>"The dedicated team behind every flavor,experience and smile"</b></p>
                </div>
                   
              </div>
        <footer>
                &copy; Deepshika.S - 26008136 (All rights reserved)
        </footer>

          
    </head>
</html>
6.style3.css
body
{
    margin: 0;
    background-color:F5EBD7;
    padding: 50px;
    font-family: Georgia, serif;
    text-align: center;
    
}
h1{
    color:maroon;
    text-align:center;
    font-size: 60px;
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif
    padding: 20px;
}
nav
{
    background-color: maroon;
    padding: 10px;
    text-align: center;
    position:fixed;
    top:0;
    left:0;
    width: 100%;

}
nav a
{
    color:white;
    margin: 30px;
    font-size: 18px;
    text-decoration: none;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
   
}
.admin-item
{
    background-color:EBF2F7;
    display: inline-block;
    width: 170px;
    margin: 20px;
    padding: 10px;
    border-radius: 24px;
    border: 2px solid #800000;
    height: 330px;
    font-size: 13px;
    
    vertical-align: top;
    font-family:Verdana, Geneva, Tahoma, sans-serif;
    

}
.admin-item img
{
    width: 170px;
    height: 200px;
    border-radius: 12px;
    
}
.admin-item h2
{
    color: maroon;
}
.content{
    color:#800000;
    font-size: 30px;
    
}

footer
{
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 20px;
    position:fixed;
    bottom:0;
    width: 100%;
    left:0;
    
}
7.contact.html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <body>
            <link href="style4.css" rel="stylesheet">
            <title>My web page4</title>

            
        </body>
            <nav>
                <a href="home.html">HOME</a>
                <a href="menu.html">MENU</a>
                <a href="admin.html">ADMIN</a>
                <a href="contact.html">CONTACT</a>
            </nav>
            <h1>CONTACT US</h1>
            <h2 align="left">Visit us at:</h2>
            <p align="left"><b>No. 24, Anna Salai, Teynampet, Chennai, Tamil Nadu – 600018.</b></p>
            <h2 align="left">Opening hours:</h2>
            <table border="1" align="left" cellpadding="10" cellspacing="0">
                <tr>
                    <th>Day</th>
                    <th>Opening Time</th>
                    <th>Closing Time</th>
                </tr>
                <tr>
                    <td>Monday - Friday</td>
                    <td>9:00 AM</td>
                    <td>8:00 PM</td>
                </tr>
                <tr>
                    <td>Saturday - Sunday</td>
                    <td>10:00 AM</td>
                    <td>6:00 PM</td>
                </tr>
            </table>
            <br><br><br><br><br><br><br>
            <h2 align="left">Contact Information:</h2>
            <p align="left"><b>Phone: +91 9876543210</b></p>
            <p align="left"><b>Email: deepshi2139@gmail.com</b></p>
            <h2 align="left">Reservations:</h2>
            <p align="left"><b>Please call us at +91 9876543210 or email us at deepshi2139@gmail.com to make a reservation.</b></p>
            <h3 align="left">Cuisine:</h3>
            <p align="left"><b>Indo-Japanese Fusion</b></p>
            <div class="content">
                <p><b> Thank you so much for visiting! Please come again!</b></p>
                <br>
                <p><b>We look forward to serving you!</b></p>
                <br>
                <p><b>ご来店ありがとうございました！またお越しくださいませ</b></p>
            </div>
            <footer>
                &copy; Deepshika.S - 26008136 (All rights reserved)
            </footer>

        </body>
    </head>
</html>
8.style4.css
body
{
    margin: 0;
    background-color:beige;
    padding: 50px;
    font-family: Georgia, serif;
    text-align: center;
    
}
nav
{
    background-color: maroon;
    padding: 10px;
    text-align: center;
    position:fixed;
    top:0;
    left:0;
    width: 100%;

}
nav a
{
    color:white;
    margin: 30px;
    font-size: 18px;
    text-decoration: none;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
   
}
h1
{
    color:maroon;
    text-align:center;
    font-size: 34px;
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif
    padding: 10px;

}
p
{
    font-size: 18px;
    font-family:'Courier New', Courier, monospace;
    text-align: left;
   
}
h2
{
    color:maroon;
    text-align:left;
    font-size: 30px;
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif
   

}
h3
{
    color:maroon;
    text-align:left;
    font-size: 18px;
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif
    padding: 10px;

}
.content
{
    background-color:F5EBD7;
    display: inline-block;
    width: 400px;
    margin: 20px;
    padding: 10px;
    border-radius: 24px;
    border: 2px solid #800000;
    height: 260px;
    font-size: 13px;
    position: fixed;       
    right: 50px;           
    bottom: 100px;
    top: 180px;
    
    vertical-align: top;
    font-family:Verdana, Geneva, Tahoma, sans-serif;
}
footer
{
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 20px;
    position:fixed;
    bottom:0;
    width: 100%;
    left:0;
}
```


## OUTPUT:
![](<Screenshot (64).png>)
![alt text](<Screenshot (62).png>)
![](<Screenshot (63).png>)
![alt text](<Screenshot (65).png>)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
