<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>shop-zone.com</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css" integrity="sha512-Evv84Mr4kqVGRNSgIGL/F/aIDqQb7xQ2vcrdIwxfjThSH8CSR7PBEakCr51Ck+w+/U6swU2Im1vVX0SVk9ABhg==" crossorigin="anonymous" referrerpolicy="no-referrer" />
<!-- </head>
<body>
    <style>
        *{
    margin: 0;
    padding: 0;
    font-family: Arial, Helvetica, sans-serif;
    border: border-box;
    scroll-behavior: smooth; -->
}
.navbar{
    height: 80px;
color: white;
display: flex;
align-items: center;
background: linear-gradient(135deg, #232f3e 0%, #37475a 100%);
position: sticky;
top: 0;
<!-- }
.nav-logo{
   height: 50px;
    width: 100px;
    margin-right: 0px;
}
.logo{
    background-size: cover;
    height: 50px;
    width: 50px;
    margin: 0px 0px 0px 50px;
    background-color: #FFA725; -->
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
}
i{
    font-size: 1.5rem;
    font-style: normal;
}
 .border{
    border: 1px solid transparent; 
}

.add-first{
    color: #FFA725;
    font-size:1.8rem;
    margin-left: 15px;
    font-weight: 700;
}
.add-second{
    font-size: 1rem;
    margin-left: 3px;
}
.add-icon{
    display: flex;
}
.nav-search{
    display: flex;
    height: 40px;
    justify-content: space-evenly;
    border-radius: 4px;
    padding-left: 15px;
    margin-right: 10px;
}
.search-icon{
    height: 40px;
    width: 50px;
    background-color: #FFA725;
    border-top-right-radius: 5px;
    border-bottom-right-radius: 5px;
    color: #0f1111;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 1.2rem;
    cursor: pointer;
}
.search-input{
    font-size: 1rem; 
    border: none;
        width: 700px;
padding-left: 15px;
border-top-left-radius: 6px;
border-bottom-left-radius: 6px;

}

span{
    font-size: 0.347rem;
}
.nav-second{
    font-size: 0.85rem;
    font-weight: 700;
    width: 100% ;
    height: 50px;
    background-color: #37475a;
    display: flex;
    align-items: center;
border-top: 1px solid white;
}
.nav-options{
    display: flex;
    margin-left: 20px;
    font-size: 1rem;
font-weight: normal;
color: #f4ecec;
cursor: pointer;
}
.nav-options a:hover{
color: #FFA725;
    transition: color 0.4s;

}
.nav-icon-info{
    display: flex;
}
.nav-icon-info a{
    text-decoration: none;
    color: white;
    transition: color 0.4s;
}
.nav-icon-info a:hover{
    color: #FFA725;
}
.nav-cart{
   font-size: 1.9rem;
   display: flex;
   align-items: baseline;
color: #FFA725;
position: relative;
}
.nav-first{
    font-weight:700 ;
}
.cart{
    font-size: 0.85rem;
    font-weight: 700;
    display: flex;
}
.cart a{
    text-decoration: none;
    color: #ebdcdc;
    position: relative;
    right: 20px;
        transition: color 0.4s;

}
.cart a:hover{
    color: #FFA725;
}
.help-line,p{
    display: flex;
    margin-right:  15px;
}
.panel-option{
    display: flex;
    justify-content:space-evenly;
    justify-content: center;
}
.panel{
    display: flex;
    height: 40px;
    background-color: #222f3d;
    color: white;
     align-items: center;
}
a{
    margin-left: 20px;
}

.panel-all{
    font-size: 14px;
    font-weight: 700;
    margin-left: 5px;
}
.shopping-section{
    display: flex;
    justify-content: space-evenly;
    background-color: rgb(215, 215, 231);
}
.box-image{
    height: 300px;
    width: 310px;
    margin-top: 1rem;
background-size: cover;
overflow: hidden;
margin-bottom: 9px;
border-radius: 6px;
}
.box-content{
    margin-right: 1.2rem; 
    padding-left: 1.2rem;


}
.shop{
    font-size: 13px;
    color: #2162a1;
    font-weight: 700;
    text-decoration: none;
}
.box{
    height: 370px;
    border: 2px solid black;
    width: 23%;
    background-color: white;
    padding: 20px 0px 15px;
     box-shadow: 0 2px 10px rgb(173, 161, 161);
     border-radius: 8px;
     transition: 0.4s;
     cursor: pointer;
}
.box:hover{
    transform: scale(1.02);
}
body{
    background-color:  rgb(215, 215, 231);
}
.box-imagee{
    height: 310px;
    width: 310px;
    margin-top: 1rem;
background-size: cover;
}
.shop-end{
    height: 50px;
    background-color: #37475A;
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 13px;
}
.sign-in{
    text-align: center;
    margin-top: 15px;
    background-color:rgb(32, 223, 223);
    height: 70px;
}
button{
    width: 150px;
    height: 30px;
border-radius: 20px;
background-color: #FFCB61;
border: 1px solid #cab138;
margin-bottom: 3px;
padding-right: 15px;
padding-top: 2px;
text-decoration: none;
transition: 0.4s;
cursor: pointer;
}
button:hover{
    transform: scale(1.05);
}
.recommendations{
    padding-bottom: 5px;
}
.color{
    background-color:rgb(32, 223, 223);
    margin-top: 10px;
}

    .slider {
      position: relative;
      height: 610px;
      overflow: hidden;
      border-radius: 15px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.4);
    }

    .slides {
      display: flex;
      width: 100%;
      height: 100%;
      border-radius:none;
      transition: transform 0.6s ease-in-out;
    }

    .slides img {
      width: 100%;
      flex-shrink: 0;
      object-fit: cover;
    }

    /* Buttons */
    .btn {
      position: absolute;
      top: 50%;
      /* transform: translateY(-50%); */
      background: rgba(0,0,0,0.6);
      color: #fff;
      border: none;
      font-size: 2rem;
      cursor: pointer;
      border-radius: 50%;
      height: 50px;
      width: 50px;
    
    
    }

    .btn:hover { background: rgba(255,255,255,0.3); }

    .prev { left: 10px; 
    padding-left: 11px}
     .next { right: 10px;
     padding-left: 15px}

    
    .dots {
      position: absolute;
      bottom: 15px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 8px;
    }

    .dots button {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      border: none;
      background: rgba(255,255,255,0.5);
      cursor: pointer;
    }

    .dots button.active { background: #fff; }
    
.space{
    width: 100%;
    height: 50px;
    background-color:rgb(32, 223, 223);
}
.foot-panel1{
    background-color: #232F3E;
    height: 300px;
    color: white;
    display: flex;
    justify-content: space-evenly;
}

ul a{
    color: #dddddd;
    display: block;
    font-size: 14px;
    margin-top: 10px;
    cursor: pointer;
}
ul a:hover{
    color: #9ca3af;
}

ul{
    margin-top: 20px;
}
.spacee{
    width: 100%;
    height: 30px;
    background-color:rgb(32, 223, 223);
}

   
.foot-panel4{
    border: 0.01rem solid rgb(130, 130, 130);
    background-color: #232F3E;
    color: #dddddd;
    height: 60px;
    padding-top: 40px;
}
    .dots button.active { background: #fff; }
.copyright{
    font-size: 0.8rem;
    display: flex;
    justify-content: center;
    margin-bottom: 5px;
}
.pages{
    font-size: 0.8rem;
    display: flex;
justify-content: center;
}
    .dots button {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      border: none;
      background: rgba(255,255,255,0.5);
      cursor: pointer;
    }

h4{
    margin-left: 19px;
}
.top{
    text-decoration: none;
    color: white;
}
.Sign-in{
    text-decoration: none;
    color: #0f1111;
}

/* RESPONSIVE STYLES */
/* Tablet styles (768px to 1024px) */
@media screen and (max-width: 1024px) {
    .navbar {
        height: auto;
        min-height: 80px;
        padding: 10px;
        flex-wrap: wrap;
    }
    
    .logo {
        margin: 0px 0px 0px 20px;
    }
    
    .add-first {
        font-size: 1.5rem;
        margin-left: 10px;
    }
    
    .search-input {
        width: 400px;
    }
    
    .nav-icon-info {
        flex-wrap: wrap;
    }
    
    .nav-icon-info a {
        margin: 5px;
        font-size: 0.9rem;
    }
    
    .help-line {
        flex-wrap: wrap;
    }
    
    .nav-options {
        flex-wrap: wrap;
        margin-left: 10px;
    }
    
    .nav-options a {
        margin: 5px 10px;
        font-size: 0.9rem;
    }
    
    .slider {
        height: 400px;
        margin: 0 10px;
    }
    
    .shopping-section {
        flex-wrap: wrap;
        justify-content: center;
        gap: 20px;
        padding: 20px;
    }
    
    .box {
        width: 45%;
        min-width: 280px;
        margin-bottom: 20px;
    }
    
    .box-image {
        width: 100%;
        height: 200px;
    }
    
    .foot-panel1 {
        flex-wrap: wrap;
        height: auto;
        padding: 20px;
    }
    
    .foot-panel1 ul {
        width: 45%;
        margin-bottom: 20px;
    }
}

/* Mobile styles (max-width: 768px) */
@media screen and (max-width: 768px) {
    .navbar {
        flex-direction: column;
        height: auto;
        padding: 15px 10px;    
    .dots {
      position: absolute;
      bottom: 15px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 8px;
    }
    }
    
    .nav-logo {
        width: auto;
        margin-right: 0;
    }
    
    .logo {
        margin: 0px 0px 0px 10px;
        height: 40px;
        width: 40px;
    }
    
    .add-first {
        font-size: 1.3rem;
        margin-left: 10px;
    }
    
    .nav-search {
        width: 100%;
        margin: 15px 0;
        padding-left: 0;
    }
    
    .search-input {
        width: calc(100% - 50px);
        max-width: none;
    }
    
    .nav-icon-info {
        width: 100%;
        justify-content: space-around;
        margin: 10px 0;
    }
    
    .nav-icon-info a {
        margin: 0;
        font-size: 0.8rem;
    }
    
    .help-line {
        margin-right: 0;
    }
    
    .nav-cart {
        font-size: 1.5rem;
    }
    
    .nav-second {
        height: auto;
        padding: 10px 0;
    }
    
    .nav-options {
        flex-wrap: wrap;
        margin-left: 10px;
        gap: 10px;
    }
    
    .nav-options a {
        margin: 5px;
        font-size: 0.85rem;
    }
    
    .slider {
        height: 250px;
        margin: 0 5px;
        border-radius: 10px;
    }
    
    .btn {
        height: 40px;
        width: 40px;
        font-size: 1.5rem;
    }
    
    .prev {
        left: 5px;
        padding-left: 8px;
    }
    
    .next {
        right: 5px;
        padding-left: 12px;
    }
    
    .shopping-section {
        flex-direction: column;
        align-items: center;
        gap: 15px;
        padding: 15px;
    }
    
    .box {
        width: 95%;
        max-width: 350px;
        height: auto;
        margin-bottom: 15px;
    }
    
    .box-content {
        padding-left: 1rem;
        margin-right: 1rem;
    }
    
    .box-content h2 {
        font-size: 1.2rem;
    }
    
    .box-image {
        width: 100%;
        height: 200px;
    }
    
    .sign-in {
        padding: 0 15px;
        height: auto;
        padding-bottom: 15px;
    }
    
    .recommendations {
        font-size: 1.3rem;
        padding: 0 10px;
    }
    
    button {
        width: 120px;
        height: 35px;
    }
    
    .foot-panel1 {
        flex-direction: column;
        height: auto;
        padding: 20px 15px;
    }
    
    .foot-panel1 ul {
        width: 100%;
        margin-bottom: 25px;
    }
    
    .foot-panel1 h4 {
        margin-left: 0;
        font-size: 1.1rem;
    }
    
    .copyright,
    .pages {
        padding: 0 15px;
        text-align: center;
    }
    
    .copyright p,
    .pages p {
        font-size: 0.7rem;
    }
}

/* Extra small mobile styles (max-width: 480px) */
@media screen and (max-width: 480px) {
    .add-first {
        font-size: 1.1rem;
    }
    
    .nav-icon-info {
        flex-direction: column;
        gap: 10px;
    }
    
    .nav-icon-info a {
        font-size: 0.75rem;
    }
    
    .help-line {
        flex-direction: column;
        gap: 5px;
    }
    
    .nav-options {
        justify-content: center;
    }
    
    .slider {
        height: 200px;
    }
    
    .box {
        width: 98%;
    }
    
    .box-content h2 {
        font-size: 1rem;
    }
    
    .box-image {
        height: 180px;
    }
    
    .recommendations {
        font-size: 1.1rem;
        line-height: 1.3;
    }
    
    button {
        width: 100px;
        height: 32px;
        font-size: 0.85rem;
    }
    
    .foot-panel1 h4 {
        font-size: 1rem;
    }
    
    .foot-panel1 ul a {
        font-size: 0.85rem;
    }
}

/* Landscape orientation adjustments for mobile */
@media screen and (max-width: 768px) and (orientation: landscape) {
    .slider {
        height: 180px;
    }
    
    .navbar {
        padding: 10px;
    }
    
    .box-image {
        height: 150px;
    }
}


    </style>
    <header>
 <div class="navbar">
<div class="nav-logo border">
<div class="logo"><i>🛒</i></div>
</div>
<div class="nav-address ">
<div class="add-first"><p>Shop Zone</p></div>
<div class="add-icon">
</div>
</div>
<div class="nav-search" required>

<input placeholder="Search products, brands, and more..." class="search-input">
<div class="search-icon">
    <i class="fa-solid fa-magnifying-glass"></i>
</div>
</div>
<div class="nav-icon-info">
    <div class="nav-sign-in">
    <a href="Accounts.html">Accounts</a>
</div>
    <div class="nav-return">
        <a href="Shop.html">Shop</a>
    </div>
   <div class="help-line">
     <a href="Wishlist.html">  ♡ Wishlist</a>
    <a href="Contact-us.html">☎ Contact Us</a></div></div>
        <div class="nav-cart">
            <i class="fa-solid fa-cart-shopping"></i>
            <div class="cart"><a href="Cart.html">Cart</a></div></div>
</div>
</div>
<div class="nav-second">
    <div class="nav-options">
        <a>All Products</a>
        <a>Electronics</a>
        <a>Clothing</a>
        <a>Home & Garden</a>
        <a>Books</a>
        <a>Sports</a>
    </div>
</div>
<!-- Hero Section -->
  <div class="slider">
    <div class="slides">
      <img src="shoes.webp" alt="Slide 1">
      <img src="Beauty.png" alt="Slide 2">
            <img src="Electronics.png" alt="Slide 3">
      <img src="jewelry.png" alt="Slide 4">
      <img src="fashion.png" alt="Slide 5">

    </div>
    <button class="btn prev">&#10094;</button>
    <button class="btn next">&#10095;</button>
    <div class="dots"></div>
  </div>   
</div>
<div class="shopping-section">
    <div class="box1 box">
       <div class="box-content">
        <h2>📱 Electronics
        </h2>
        <div class="box-image"style='background-image:url("electronics.jpg")'></div>
        <a href="#Electronics"class="shop">Shop now</a>
       </div>
    </div>
    <div class="box2 box">
        <div class="box-content">
            <h2>👗 Trendy Wear</h2>
            <div class="box-image"style='background-image:url("Fashion.jpg")'></div>
            <a href="#Trendy Wear"class="shop">Shop now</a>
           </div>
    </div>
    <div class="box3 box">
        <div class="box-content">
            <h2>⌚ Watches & Jewelry</h2>
            <div class="box-image"style='background-image:url("Watches.jpg")'></div>
            <a href="#Watches & Jewelry"class="shop">Shop now</a>
           </div>
    </div>
    <div class="box4 box">
        <div class="box-content">
            <h2>👟 Shoes & Accessories</h2>
            <div class="box-image"style='background-image:url("Watches.jpg")'></div>
            <a href="#Shoes & Accessories"class="shop">Shop now</a>
           </div>
    </div>
</div>
<br>
<div class="shopping-section">
    <div class="box1 box">
       <div class="box-content">
        <h2> 💄 Beauty & Personal Care</h2>
        <div class="box-image"style='background-image:url("Care.jpg")'></div>
        <a href="#Beauty & Personal Care"class="shop">Shop now</a>
       </div>
    </div>
    <div class="box2 box">
        <div class="box-content">
            <h2>📚 Books & Stationery</h2>
            <div class="box-image"style='background-image:url("Books.jpg")'></div>
            <a href="#Books & Stationery"class="shop">Shop now</a>
           </div>
    </div>
    <div class="box3 box">
        <div class="box-content">
            <h2>🍳 Kitchen & Appliances</h2>
            <div class="box-image"style='background-image:url("Kitchens.jpg")'></div>
            <a href="#Kitchen & Appliances"class="shop">Shop now</a>
           </div>
    </div>
    <div class="box4 box">
        <div class="box-content">
            <h2>🛋 Furniture & Home Decor</h2>
            <div class="box-image"style='background-image:url("Furniture.jpg")'></div>
            <a href="#Furniture & Home Decor"class="shop">Shop now</a>
           </div>
    </div>
</div>

<br><br><br><div class="color">
    <div class="spacee"></div>
<hr>
<div class="sign-in">
    <div>
    <h2 class="recommendations">Sign in to unlock your personalized shopping experience</h2>
    <button><a href="sign.html"class="Sign-in">Sign in →</a></button>
</div>
</div>
</div><hr>
<div class="space"></div>
</header>
<footer>
    <div class="shop-end"><a href="#" class="top">Back to top</a></div>
    <div class="foot-panel1">
        <ul>
        <h4>Shop With Confidence</h4>
        <a>Your Account Dashboard</a>
        <a>Easy Returns & Exchanges</a>
<a>Secure Payments</a>
<a>Track Your Orders</a>
<a>Gift Cards & Vouchers</a>
</ul>
<ul>
    <h4>Need Help?</h4>
    	<a>Help Center</a>
        <a>FAQs</a>
        <a>Shipping & Delivery Info</a>
<a>Warranty & Servicee</a>
<a>Contact Support</a>
</ul>
<ul>
   <h4>Popular Categories</h3>
<a>Fashion & Accessories</a>
<a>Electronics & Gadgets</a>
<a>Home, Kitchen & Furniture</a>
<a>Books & Learning</a>
<a>Toys, Kids & Baby Care</a>
<a>Beauty & Wellness</a>
</ul>
<ul>
    <h4>Stay Connected</h3>
    <a>Facebook</a>
    <a>Instagram</a>
    <a>YouTube</a>
    <a>X (Twitter)</a>
    <a>LinkedIn</a>
</ul>
    </div>
    </div>
    <div class="foot-panel4">
    <div class="copyright">
        <p>© 2025 Shop Zone. Shopping made simple, secure & reliable.</p>
    </div>
    <div class="pages">
        <p>By continuing to use our site, you agree to our Terms of Service and Privacy Policy.</p>
    </div>
    </div>
</footer>
<script>
    // For slider animations //
    const slides = document.querySelector('.slides');
    const images = document.querySelectorAll('.slides img');
    const prev = document.querySelector('.prev');
    const next = document.querySelector('.next');
    const dotsContainer = document.querySelector('.dots');
    
    let index = 0;

    // Create dots
    images.forEach((_, i) => {
      const dot = document.createElement('button');
      if (i === 0) dot.classList.add('active');
      dot.addEventListener('click', () => moveToSlide(i));
      dotsContainer.appendChild(dot);
    });

    const dots = document.querySelectorAll('.dots button');

    function updateSlide() {
      slides.style.transform = `translateX(-${index * 100}%)`;
      dots.forEach((dot, i) => dot.classList.toggle('active', i === index));
    }

    function moveToSlide(i) {
      index = i;
      updateSlide();
    }

    function nextSlide() {
      index = (index + 1) % images.length;
      updateSlide();
    }

    function prevSlide() {
      index = (index - 1 + images.length) % images.length;
      updateSlide();
    }

    next.addEventListener('click', nextSlide);
    prev.addEventListener('click', prevSlide);

    // Auto play every 4s
    setInterval(nextSlide, 4000);
  </script>
</body>
</html>
