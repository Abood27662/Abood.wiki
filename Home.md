<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>D45 Store - Checkout</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }
        header {
            background-color: #333;
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav {
            background-color: #444;
            color: white;
            padding: 10px 0;
            text-align: center;
        }
        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            padding: 10px 15px;
        }
        nav a:hover {
            background-color: #555;
            border-radius: 5px;
        }
        .container {
            padding: 20px;
        }
        .cart-summary {
            background-color: #fff;
            padding: 20px;
            border-radius: 5px;
            border: 1px solid #ddd;
            margin-bottom: 20px;
        }
        .payment-method {
            background-color: #fff;
            border: 1px solid #ddd;
            padding: 20px;
            border-radius: 5px;
            margin-top: 20px;
            display: none; /* Hidden by default */
            text-align: center;
        }
        .payment-method h3 {
            color: #333;
        }
        .payment-method p {
            margin: 15px 0;
            font-size: 18px;
        }
        .payment-method .address {
            font-size: 16px;
            background-color: #f1f1f1;
            padding: 10px;
            border-radius: 5px;
            font-family: monospace;
            word-wrap: break-word;
        }
        .payment-method .button {
            background-color: #5cb85c;
            color: white;
            padding: 10px 15px;
            border: none;
            cursor: pointer;
            border-radius: 5px;
        }
        .payment-method .button:hover {
            background-color: #4cae4c;
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px 0;
        }
    </style>
</head>
<body>

<header>
    <h1>Checkout - D45 Store</h1>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="cart.html">Cart</a>
    <a href="contact.html">Contact</a>
</nav>

<div class="container">
    <!-- Cart Summary -->
    <div class="cart-summary">
        <h2>Your Cart</h2>
        <p>Product 1: Smartphone - $999</p>
        <p>Product 2: Wristwatch - $199</p>
        <h3>Total: $1198</h3>
        <button onclick="confirmPurchase()">Confirm Purchase</button>
    </div>

    <!-- Payment Method Section (Hidden by Default) -->
    <section class="payment-method" id="paymentSection">
        <h3>Complete Payment via Bitcoin</h3>
        <p>Please send the payment to the following Bitcoin address:</p>
        <div class="address">
            1PU89WeNeAQRXjdoGVdN3ppS4QgG34pTuJ
        </div>
        <p>Once you've sent the payment, click "Payment Complete" below to confirm.</p>
        <button class="button" onclick="paymentComplete()">Payment Complete</button>
    </section>
</div>

<footer>
    <p>All rights reserved &copy; 2022 - D45 Store</p>
</footer>

<script>
    // Function to confirm purchase and show payment section
    function confirmPurchase() {
        // Hide the cart summary and show the payment section
        document.querySelector('.cart-summary').style.display = 'none';
        document.getElementById('paymentSection').style.display = 'block';
    }

    // Function to mark payment as complete
    function paymentComplete() {
        alert("Payment has been confirmed. Thank you for your purchase!");
        // Here, you can add additional actions such as sending data to a server or updating the order status.
    }
</script>

</body>
</html>
