# Ex.07 Restaurant Website
## Date:07.12.2026
## NAME: DHARSHA.S
## REFERENCE.NO: 26014588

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
Publish the website in the given URL.

## PROGRAM:
'''
<!DOCTYPE html>
<html>
<head>
    <title>Food Paradise - Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>FOOD PARADISE</h1>
    <p>Delicious Food, Happy Moments!</p>
</header>

<nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMINISTRATION</a>
    <a href="contact.html">CONTACT US</a>
</nav>

<img src="images/banner.jpg" class="banner">

<div class="container">
    <h2>Welcome to Food Paradise</h2>

    <p>
        Welcome to Food Paradise! We serve delicious,
        fresh and quality food for everyone.
        Enjoy tasty meals with your family and friends.
    </p>

    <h2>Our Specialities</h2>

    <p>Fresh Ingredients | Best Taste | Friendly Service</p>
</div>

<footer>
    <p>Created by Dharsha | Food Paradise © 2026</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <title>Food Paradise - Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>OUR MENU</h1>
    <p>Delicious Food, Happy Moments!</p>
</header>

<nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="administration.html">ADMINISTRATION</a>
    <a href="contact.html">CONTACT US</a>
</nav>

<div class="container">
    <h2>Our Delicious Food Items</h2>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1563379091339-03246963d96a?w=400">
        <h3>Chicken Biryani</h3>
        <p>₹180</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1603133872878-684f208fb84b?w=400">
        <h3>Veg Fried Rice</h3>
        <p>₹120</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1668236543090-82eba5ee5976?w=400">
        <h3>Masala Dosa</h3>
        <p>₹80</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=400">
        <h3>Paneer Butter Masala</h3>
        <p>₹160</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1579751626657-72bc17010498?w=400">
        <h3>Pizza</h3>
        <p>₹200</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400">
        <h3>Burger</h3>
        <p>₹100</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=400">
        <h3>Idli</h3>
        <p>₹40</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=400">
        <h3>Parotta</h3>
        <p>₹50</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1528735602780-2552fd46c7af?w=400">
        <h3>Sandwich</h3>
        <p>₹90</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1501446529957-6226bd447c46?w=400">
        <h3>Ice Cream</h3>
        <p>₹60</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=400">
        <h3>Chocolate Cake</h3>
        <p>₹100</p>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1600271886742-f049cd451bba?w=400">
        <h3>Fresh Juice</h3>
        <p>₹70</p>
    </div>

</div>

<footer>
    <p>Created by Dharsha | Food Paradise © 2026</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <title>Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>OUR ADMINISTRATION</h1>
    <p>Meet Our Team</p>
</header>

<nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="administration.html">ADMINISTRATION</a>
    <a href="contact.html">CONTACT US</a>
</nav>

<div class="container">

    <h2>Our Management Team</h2>

    <div class="person">
        <img src="https://randomuser.me/api/portraits/men/32.jpg">
        <h3>Arun Kumar</h3>
        <p>Managing Director</p>
    </div>

    <div class="person">
        <img src="https://randomuser.me/api/portraits/women/44.jpg">
        <h3>Priya</h3>
        <p>Restaurant Manager</p>
    </div>

    <div class="person">
        <img src="https://randomuser.me/api/portraits/men/45.jpg">
        <h3>Rahul</h3>
        <p>Head Chef</p>
    </div>

    <div class="person">
        <img src="https://randomuser.me/api/portraits/women/68.jpg">
        <h3>Anitha</h3>
        <p>Assistant Manager</p>
    </div>

    <div class="person">
        <img src="https://randomuser.me/api/portraits/men/52.jpg">
        <h3>Vijay</h3>
        <p>Customer Relations Officer</p>
    </div>

    <div class="person">
        <img src="https://randomuser.me/api/portraits/women/65.jpg">
        <h3>Divya</h3>
        <p>Accounts Manager</p>
    </div>

</div>

<footer>
    <p>Created by Dharsha | Food Paradise © 2026</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <title>Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>CONTACT US</h1>
</header>

<nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMINISTRATION</a>
    <a href="contact.html">CONTACT US</a>
</nav>

<div class="container">

    <h2>Get In Touch With Us</h2>

    <h3>Restaurant Name: Food Paradise</h3>

    <p><b>Address:</b> 25, Anna Nagar, Chennai, Tamil Nadu</p>

    <p><b>Phone:</b> +91 98765 43210</p>

    <p><b>Email:</b> foodparadise@gmail.com</p>

    <p><b>Opening Hours:</b> 10 AM to 10 PM</p>

</div>

<footer>
    <p>Created by Dharsha | Food Paradise © 2026</p>
</footer>

</body>
</html>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #fff8ef;
}

header {
    background-color: #713b25;
    color: white;
    text-align: center;
    padding: 20px;
}

nav {
    background-color: #d97736;
    text-align: center;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    padding: 15px;
    font-weight: bold;
}

nav a:hover {
    background-color: #713b25;
}

.container {
    text-align: center;
    padding: 20px;
}

h2 {
    color: #713b25;
}

.food, .person {
    display: inline-block;
    width: 220px;
    margin: 15px;
    padding: 15px;
    background-color: white;
    border-radius: 10px;
    box-shadow: 0 2px 8px #ccc;
    vertical-align: top;
}

.food img, .person img {
    width: 200px;
    height: 160px;
    object-fit: cover;
    border-radius: 8px;
}

.food h3, .person h3 {
    color: #713b25;
}

footer {
    background-color: #713b25;
    color: white;
    text-align: center;
    padding: 15px;
}

'''

## OUTPUT:
## ![alt text](<Screenshot 2026-12-13 224951.png>)
## ![alt text](<Screenshot 2026-12-13 225028.png>)
## ![alt text](<Screenshot 2026-12-13 225101.png>)
## ![alt text](<Screenshot 2026-12-13 225114.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
