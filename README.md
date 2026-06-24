```css
/* =========================
   Tablet Devices (≤ 768px)
========================= */

@media (max-width: 768px) {

    .navbar {
        flex-direction: column;
        align-items: center;
        gap: 15px;
    }

    .nav-links {
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    .hero {
        padding: 60px 20px;
        text-align: center;
    }

    .hero h2 {
        font-size: 2rem;
    }

    .hero p {
        font-size: 1rem;
    }

    .product-container,
    .service-container,
    .features {
        grid-template-columns: repeat(2, 1fr);
        gap: 20px;
    }

    .cart-item {
        flex-direction: column;
        text-align: center;
    }

    .cart-item img {
        width: 120px;
    }

}

/* =========================
   Mobile Devices (≤ 480px)
========================= */

@media (max-width: 480px) {

    .logo {
        font-size: 1.8rem;
    }

    .nav-links {
        flex-direction: column;
        gap: 10px;
    }

    .hero {
        padding: 40px 15px;
    }

    .hero h2 {
        font-size: 1.7rem;
    }

    .hero p {
        font-size: 0.95rem;
    }

    .product-container,
    .service-container,
    .features {
        grid-template-columns: 1fr;
    }

    .product-card,
    .service-card,
    .feature-card {
        width: 100%;
    }

    .search-box input {
        width: 100%;
    }

    .cart-item {
        padding: 15px;
    }

    .cart-item img {
        width: 100px;
    }

    .checkout-btn,
    .btn,
    button {
        width: 100%;
    }

    footer {
        text-align: center;
        font-size: 14px;
    }

}

/* =========================
   Large Screens (≥ 1200px)
========================= */

@media (min-width: 1200px) {

    .container {
        width: 90%;
        max-width: 1400px;
        margin: auto;
    }

    .product-container {
        grid-template-columns: repeat(3, 1fr);
    }

}
```
```css
/* Google Font */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap');

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#f5f7fa;
    color:#333;
}

/* Navbar */
.navbar{
    background:#1e293b;
    color:white;
    padding:20px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    font-size:2rem;
    font-weight:600;
}

.nav-links{
    display:flex;
    list-style:none;
    gap:25px;
}

.nav-links a{
    text-decoration:none;
    color:white;
    font-size:1rem;
    transition:0.3s;
}

.nav-links a:hover,
.nav-links .active{
    color:#38bdf8;
}

/* Hero Section */
.hero{
    background-color:#0a2640;
    background-image:linear-gradient(rgba(0,0,0,.45),rgba(0,0,0,.45)), url("../images/banner.svg");
    background-size:cover;
    background-position:center;
    background-repeat:no-repeat;
    min-height:80vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    color:white;
}

.hero-content h2{
    font-size:3rem;
    margin-bottom:15px;
}

.product-card img{
    display:block;
    margin:0 auto;
}

.hero-content p{
    font-size:1.1rem;
    margin-bottom:20px;
}

.btn{
    display:inline-block;
    padding:12px 25px;
    background:#0ea5e9;
    color:white;
    text-decoration:none;
    border-radius:8px;
    transition:0.3s;
}

.btn:hover{
    background:#0284c7;
}

/* Products */
.featured-products,
.products-section{
    padding:70px 8%;
}

.featured-products h2,
.products-section h2,
.services h2,
.about-section h2,
.cart-section h2{
    text-align:center;
    margin-bottom:40px;
}

.product-container{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:25px;
}

.product-card{
    background:white;
    padding:20px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,.1);
    text-align:center;
    transition:.3s;
}

.product-card:hover{
    transform:translateY(-8px);
}

.product-card img{
    width:100%;
    height:220px;
    object-fit:cover;
    border-radius:10px;
}

.product-card h3{
    margin:15px 0;
}

.product-card p{
    color:#0ea5e9;
    font-size:1.2rem;
    font-weight:600;
}

button{
    margin-top:15px;
    padding:10px 18px;
    border:none;
    background:#0ea5e9;
    color:white;
    border-radius:8px;
    cursor:pointer;
}

button:hover{
    background:#0284c7;
}

/* Services */
.services{
    padding:70px 8%;
    background:white;
}

.service-container{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.service-card{
    background:#f8fafc;
    padding:30px;
    text-align:center;
    border-radius:15px;
    box-shadow:0 5px 10px rgba(0,0,0,.08);
}

/* About */
.about-section{
    padding:70px 8%;
}

.about-section p{
    line-height:1.8;
    margin-bottom:20px;
}

.about-section ul{
    margin-left:20px;
    line-height:2;
}

.features{
    margin-top:30px;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.feature-card{
    background:white;
    padding:25px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,.1);
}

/* Search Box */
.search-box{
    text-align:center;
    margin-bottom:30px;
}

.search-box input{
    width:350px;
    max-width:100%;
    padding:12px;
    border:1px solid #ddd;
    border-radius:8px;
}

/* Cart */
.cart-section{
    padding:70px 8%;
}

.cart-item{
    background:white;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:20px;
    margin-bottom:20px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,.08);
}

.cart-item img{
    width:120px;
    border-radius:10px;
}

.cart-summary{
    margin-top:30px;
    text-align:right;
}

.checkout-btn{
    padding:12px 25px;
}

/* Footer */
footer{
    background:#1e293b;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:50px;
}
```
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About Us | E-Commerce Catalog</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <h1 class="logo">ShopEase</h1>
            <ul class="nav-links">
                <li><a href="index.html">Home</a></li>
                <li><a href="products.html">Products</a></li>
                <li><a href="cart.html">Cart</a></li>
                <li><a href="about.html" class="active">About</a></li>
            </ul>
        </nav>
    </header>

    <!-- About Section -->
    <section class="about-section">
        <div class="container">
            <h2>About ShopEase</h2>
            <p>
                Welcome to ShopEase, your one-stop destination for discovering
                quality products at affordable prices. Our E-Commerce Product
                Catalog is designed to provide a seamless shopping experience
                with fast performance and a responsive interface.
            </p>

            <h3>Our Mission</h3>
            <p>
                We aim to deliver a modern and user-friendly platform that helps
                customers browse products efficiently and enjoy a smooth shopping
                experience.
            </p>

            <h3>What We Offer</h3>
            <ul>
                <li>📱 Electronics and Mobile Devices</li>
                <li>💻 Laptops and Accessories</li>
                <li>🎧 Audio Products and Headphones</li>
                <li>🛒 Easy Cart Management</li>
                <li>⚡ Fast and Responsive Website</li>
            </ul>

            <h3>Why Choose Us?</h3>
            <div class="features">
                <div class="feature-card">
                    <h4>High Quality Products</h4>
                    <p>Carefully selected products with excellent value.</p>
                </div>

                <div class="feature-card">
                    <h4>Responsive Design</h4>
                    <p>Optimized for mobile, tablet, and desktop devices.</p>
                </div>

                <div class="feature-card">
                    <h4>Fast Performance</h4>
                    <p>Built with modern web technologies for speed.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 ShopEase. All Rights Reserved.</p>
    </footer>

</body>
</html>
```
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shopping Cart | ShopEase</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <h1 class="logo">ShopEase</h1>
            <ul class="nav-links">
                <li><a href="index.html">Home</a></li>
                <li><a href="products.html">Products</a></li>
                <li><a href="cart.html" class="active">Cart</a></li>
                <li><a href="about.html">About</a></li>
            </ul>
        </nav>
    </header>

    <!-- Cart Section -->
    <section class="cart-section">
        <h2>Shopping Cart</h2>

        <div id="cart-items"></div>

        <div class="cart-summary">
            <h3>Total: ₹<span id="total-price">0</span></h3>
            <button class="checkout-btn">Proceed to Checkout</button>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 ShopEase. All Rights Reserved.</p>
    </footer>

    <script>
        const cartItemsContainer = document.getElementById("cart-items");
        const totalPriceElement = document.getElementById("total-price");

        let cart = JSON.parse(localStorage.getItem("cart")) || [];

        function displayCart() {

            if (cart.length === 0) {
                cartItemsContainer.innerHTML =
                    "<h3>Your cart is empty 🛒</h3>";
                totalPriceElement.textContent = "0";
                return;
            }

            cartItemsContainer.innerHTML = "";
            let total = 0;

            cart.forEach((item, index) => {

                total += item.price;

                cartItemsContainer.innerHTML += `
                    <div class="cart-item">
                        <img src="${item.image}" alt="${item.name}">
                        <div class="cart-info">
                            <h3>${item.name}</h3>
                            <p>₹${item.price}</p>
                        </div>
                        <button onclick="removeItem(${index})">
                            Remove
                        </button>
                    </div>
                `;
            });

            totalPriceElement.textContent = total;
        }

        function removeItem(index) {
            cart.splice(index, 1);
            localStorage.setItem("cart", JSON.stringify(cart));
            displayCart();
        }

        displayCart();
    </script>

</body>
</html>
```
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ShopEase | Home</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <h1 class="logo">ShopEase</h1>

            <ul class="nav-links">
                <li><a href="index.html" class="active">Home</a></li>
                <li><a href="products.html">Products</a></li>
                <li><a href="cart.html">Cart</a></li>
                <li><a href="about.html">About</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <h2>Welcome to ShopEase</h2>
            <p>
                Discover the latest electronics, accessories, and gadgets
                at unbeatable prices.
            </p>
            <a href="products.html" class="btn">Shop Now</a>
        </div>
    </section>

    <!-- Featured Products -->
    <section class="featured-products">
        <h2>Featured Products</h2>

        <div class="product-container">

            <div class="product-card">
                <img src="images/phone.svg" alt="iPhone 15">
                <h3>iPhone 15</h3>
                <p>₹79,999</p>
                <button onclick="addToCart('iPhone 15',79999,'images/phone.svg')">
                    Add to Cart
                </button>
            </div>

            <div class="product-card">
                <img src="images/laptop.svg" alt="MacBook Air">
                <h3>MacBook Air</h3>
                <p>₹99,999</p>
                <button onclick="addToCart('MacBook Air',99999,'images/laptop.svg')">
                    Add to Cart
                </button>
            </div>

            <div class="product-card">
                <img src="images/headphones.svg" alt="Headphones">
                <h3>Wireless Headphones</h3>
                <p>₹2,999</p>
                <button onclick="addToCart('Wireless Headphones',2999,'images/headphones.svg')">
                    Add to Cart
                </button>
            </div>

        </div>
    </section>

    <!-- Why Choose Us -->
    <section class="services">
        <h2>Why Choose ShopEase?</h2>

        <div class="service-container">

            <div class="service-card">
                <h3>🚚 Fast Delivery</h3>
                <p>Quick and secure shipping across India.</p>
            </div>

            <div class="service-card">
                <h3>🔒 Secure Payments</h3>
                <p>Safe and trusted payment methods.</p>
            </div>

            <div class="service-card">
                <h3>⭐ Quality Products</h3>
                <p>Premium products with the best prices.</p>
            </div>

        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 ShopEase. All Rights Reserved.</p>
    </footer>

    <script>
        function addToCart(name, price, image) {

            let cart = JSON.parse(localStorage.getItem("cart")) || [];

            cart.push({
                name: name,
                price: price,
                image: image
            });

            localStorage.setItem("cart", JSON.stringify(cart));

            alert("Product added to cart successfully!");
        }
    </script>

</body>
</html>
```
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Products | ShopEase</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <h1 class="logo">ShopEase</h1>

            <ul class="nav-links">
                <li><a href="index.html">Home</a></li>
                <li><a href="product.html" class="active">Products</a></li>
                <li><a href="cart.html">Cart</a></li>
                <li><a href="about.html">About</a></li>
            </ul>
        </nav>
    </header>

    <!-- Products Section -->
    <section class="products-section">
        <h2>Our Products</h2>

        <div class="search-box">
            <input
                type="text"
                id="searchInput"
                placeholder="Search products..."
                onkeyup="searchProducts()">
        </div>

        <div class="product-container" id="productContainer">

            <!-- Product 1 -->
            <div class="product-card">
                <img src="images/phone.svg" alt="iPhone 15">
                <h3>iPhone 15</h3>
                <p>₹79,999</p>
                <button onclick="addToCart('iPhone 15',79999,'images/phone.svg')">
                    Add to Cart
                </button>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <img src="images/laptop.svg" alt="MacBook Air">
                <h3>MacBook Air</h3>
                <p>₹99,999</p>
                <button onclick="addToCart('MacBook Air',99999,'images/laptop.svg')">
                    Add to Cart
                </button>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <img src="images/headphones.svg" alt="Wireless Headphones">
                <h3>Wireless Headphones</h3>
                <p>₹2,999</p>
                <button onclick="addToCart('Wireless Headphones',2999,'images/headphones.svg')">
                    Add to Cart
                </button>
            </div>

        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 ShopEase. All Rights Reserved.</p>
    </footer>

    <script>

        function addToCart(name, price, image) {

            let cart = JSON.parse(localStorage.getItem("cart")) || [];

            cart.push({
                name: name,
                price: price,
                image: image
            });

            localStorage.setItem("cart", JSON.stringify(cart));

            alert("Product added to cart!");
        }

        function searchProducts() {

            let input = document.getElementById("searchInput").value.toLowerCase();

            let cards = document.querySelectorAll(".product-card");

            cards.forEach(card => {

                let title = card.querySelector("h3").textContent.toLowerCase();

                if (title.includes(input)) {
                    card.style.display = "block";
                } else {
                    card.style.display = "none";
                }

            });

        }

    </script>

</body>
</html>
```
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Products | ShopEase</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <h1 class="logo">ShopEase</h1>

            <ul class="nav-links">
                <li><a href="index.html">Home</a></li>
                <li><a href="product.html" class="active">Products</a></li>
                <li><a href="cart.html">Cart</a></li>
                <li><a href="about.html">About</a></li>
            </ul>
        </nav>
    </header>

    <!-- Products Section -->
    <section class="products-section">
        <h2>Our Products</h2>

        <div class="search-box">
            <input
                type="text"
                id="searchInput"
                placeholder="Search products..."
                onkeyup="searchProducts()">
        </div>

        <div class="product-container" id="productContainer">

            <!-- Product 1 -->
            <div class="product-card">
                <img src="images/phone.svg" alt="iPhone 15">
                <h3>iPhone 15</h3>
                <p>₹79,999</p>
                <button onclick="addToCart('iPhone 15',79999,'images/phone.svg')">
                    Add to Cart
                </button>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <img src="images/laptop.svg" alt="MacBook Air">
                <h3>MacBook Air</h3>
                <p>₹99,999</p>
                <button onclick="addToCart('MacBook Air',99999,'images/laptop.svg')">
                    Add to Cart
                </button>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <img src="images/headphones.svg" alt="Wireless Headphones">
                <h3>Wireless Headphones</h3>
                <p>₹2,999</p>
                <button onclick="addToCart('Wireless Headphones',2999,'images/headphones.svg')">
                    Add to Cart
                </button>
            </div>

        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 ShopEase. All Rights Reserved.</p>
    </footer>

    <script>

        function addToCart(name, price, image) {

            let cart = JSON.parse(localStorage.getItem("cart")) || [];

            cart.push({
                name: name,
                price: price,
                image: image
            });

            localStorage.setItem("cart", JSON.stringify(cart));

            alert("Product added to cart!");
        }

        function searchProducts() {

            let input = document.getElementById("searchInput").value.toLowerCase();

            let cards = document.querySelectorAll(".product-card");

            cards.forEach(card => {

                let title = card.querySelector("h3").textContent.toLowerCase();

                if (title.includes(input)) {
                    card.style.display = "block";
                } else {
                    card.style.display = "none";
                }

            });

        }

    </script>

</body>
</html>
```

