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
    <title>Tasty Bites Restaurant</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #fff5eb;
        }

        header {
            background-color: #8b2500;
            color: white;
            text-align: center;
            padding: 25px;
        }

        header h1 {
            margin: 0;
            font-size: 35px;
        }

        header p {
            font-size: 16px;
        }

        h2 {
            text-align: center;
            color: #8b2500;
            margin-top: 30px;
        }

        .menu {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            padding: 20px;
        }

        .food {
            background-color: white;
            width: 200px;
            padding: 15px;
            text-align: center;
            border-radius: 12px;
            box-shadow: 0 3px 10px #ccc;
        }

        .food .emoji {
            font-size: 55px;
        }

        .food h3 {
            color: #8b2500;
        }

        .food p {
            font-weight: bold;
            color: #555;
        }

        button {
            background-color: #e85d04;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
        }

        button:hover {
            background-color: #b83b00;
        }

        .cart {
            background-color: white;
            max-width: 500px;
            margin: 20px auto;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 3px 10px #ccc;
        }

        .cart h2 {
            margin-top: 5px;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #ddd;
            padding: 10px 0;
            gap: 10px;
        }

        .remove {
            background-color: #dc3545;
            padding: 6px 10px;
        }

        .total {
            text-align: right;
            color: #8b2500;
            font-size: 20px;
            font-weight: bold;
            margin-top: 20px;
        }

        .order {
            width: 100%;
            background-color: #218838;
            margin-top: 15px;
            font-size: 17px;
        }

        footer {
            background-color: #8b2500;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 30px;
        }
    </style>
</head>

<body>

<header>
    <h1>🍽️ TASTY BITES</h1>
    <p>Delicious Food, Happy Moments!</p>
</header>

<h2>Our Food Menu</h2>

<div class="menu">

    <div class="food">
        <div class="emoji">🍔</div>
        <h3>Burger</h3>
        <p>₹120</p>
        <button onclick="addToCart('Burger',120)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <div class="emoji">🍕</div>
        <h3>Pizza</h3>
        <p>₹250</p>
        <button onclick="addToCart('Pizza',250)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <div class="emoji">🍝</div>
        <h3>Pasta</h3>
        <p>₹180</p>
        <button onclick="addToCart('Pasta',180)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <div class="emoji">🍟</div>
        <h3>French Fries</h3>
        <p>₹90</p>
        <button onclick="addToCart('French Fries',90)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <div class="emoji">🥪</div>
        <h3>Sandwich</h3>
        <p>₹100</p>
        <button onclick="addToCart('Sandwich',100)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <div class="emoji">🥤</div>
        <h3>Milkshake</h3>
        <p>₹80</p>
        <button onclick="addToCart('Milkshake',80)">
            Add to Cart
        </button>
    </div>

</div>

<div class="cart">

    <h2>🛒 Your Cart</h2>

    <div id="cartItems">
        Your cart is empty!
    </div>

    <div class="total">
        Total: ₹<span id="total">0</span>
    </div>

    <button class="order" onclick="placeOrder()">
        Place Order
    </button>

</div>

<footer>
    <p>Thank you for visiting Tasty Bites! ❤️</p>
</footer>

<script>

    let cart = [];

    function addToCart(name, price) {

        let item = cart.find(food => food.name === name);

        if (item) {
            item.quantity++;
        }
        else {
            cart.push({
                name: name,
                price: price,
                quantity: 1
            });
        }

        displayCart();
    }

    function displayCart() {

        let cartItems = document.getElementById("cartItems");
        let total = 0;

        cartItems.innerHTML = "";

        if (cart.length === 0) {
            cartItems.innerHTML = "Your cart is empty!";
        }

        cart.forEach((item, index) => {

            let amount = item.price * item.quantity;
            total += amount;

            cartItems.innerHTML += `
                <div class="cart-item">
                    <span>
                        ${item.name} x ${item.quantity}
                        = ₹${amount}
                    </span>

                    <button class="remove"
                    onclick="removeItem(${index})">
                        Remove
                    </button>
                </div>
            `;
        });

        document.getElementById("total").innerText = total;
    }

    function removeItem(index) {

        cart.splice(index, 1);

        displayCart();
    }

    function placeOrder() {

        if (cart.length === 0) {
            alert("Please add some food to your cart!");
        }
        else {

            let total = 0;

            cart.forEach(item => {
                total += item.price * item.quantity;
            });

            alert(
                "Thank you for ordering!\n" +
                "Your total bill is ₹" + total
            );

            cart = [];
            displayCart();
        }
    }

</script>

</body>
</html>
'''

## OUTPUT:
## ![alt text](<Screenshot 2026-12-13 135348.png>)
## ![alt text](<Screenshot 2026-12-13 135408.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
