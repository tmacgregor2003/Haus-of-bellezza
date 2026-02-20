<!DOCTYPE html>  
<html lang="en">  
<html lang="en">  
<head>  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Haus of Bellezza | Luxury Lash Studio Brisbane</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Poppins:wght@300;400;500&display=swap" rel="stylesheet">  
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Poppins:wght@300;400;500&display=swap" rel="stylesheet">  
  
<style>  
  
:root {  
:root {  
 --beige-main: #d4b996;   /* matched to your logo */  
 --beige-light: #f5efe8;  
 --dark: #1e1e1e;  
 --white: #ffffff;  
}  
}  
  
body {  
body {  
 margin: 0;  
 font-family: 'Poppins', sans-serif;  
 font-family: 'Poppins', sans-serif;  
 background-color: var(--beige-light);  
 background-color: var(--beige-light);  
 color: var(--dark);  
}  
}  
  
/* Hero Section */  
/* Hero Section */  
.hero {  
.hero {  
 background-color: var(--beige-light);  
 background-color: var(--beige-light);  
 padding: 100px 20px 60px;  
 text-align: center;  
 text-align: center;  
}  
}  
  
.arch {  
 background-color: var(--beige-main);  
 background-color: var(--beige-main);  
 max-width: 600px;  
 margin: auto;  
 margin: auto;  
 border-top-left-radius: 300px;  
 border-top-left-radius: 300px;  
 border-top-right-radius: 300px;  
 padding: 60px 20px 40px;  
 padding: 60px 20px 40px;  
}  
}  
  
.logo {  
.logo {  
 width: 200px;  
 width: 200px;  
 margin-bottom: 20px;  
}  
  
.hero h1 {  
.hero h1 {  
 font-family: 'Playfair Display', serif;  
 font-size: 42px;  
 font-size: 42px;  
 margin: 10px 0 5px;  
 margin: 10px 0 5px;  
}  
}  
  
.hero p {  
 font-size: 16px;  
}  
  
.btn {  
.btn {  
 background-color: var(--dark);  
 background-color: var(--dark);  
 color: white;  
 color: white;  
 padding: 12px 28px;  
 border-radius: 30px;  
 border-radius: 30px;  
 border: none;  
 border: none;  
 cursor: pointer;  
 margin-top: 20px;  
 margin-top: 20px;  
}  
}  
  
section {  
section {  
 padding: 80px 20px;  
 padding: 80px 20px;  
 text-align: center;  
}  
  
h2 {  
h2 {  
 font-family: 'Playfair Display', serif;  
 font-family: 'Playfair Display', serif;  
 font-size: 32px;  
 margin-bottom: 40px;  
 margin-bottom: 40px;  
}  
}  
  
.services {  
 display: flex;  
 display: flex;  
 flex-wrap: wrap;  
 justify-content: center;  
 gap: 30px;  
 gap: 30px;  
}  
  
.card {  
.card {  
 background: white;  
 padding: 35px;  
 padding: 35px;  
 border-radius: 20px;  
 width: 260px;  
 width: 260px;  
 box-shadow: 0 15px 35px rgba(0,0,0,0.05);  
}  
  
.booking-form {  
.booking-form {  
 max-width: 500px;  
 margin: auto;  
 text-align: left;  
}  
}  
  
.booking-form input,  
.booking-form input,  
.booking-form select {  
 width: 100%;  
 width: 100%;  
 padding: 12px;  
 padding: 12px;  
 margin-bottom: 15px;  
 margin-bottom: 15px;  
 border-radius: 10px;  
 border-radius: 10px;  
 border: 1px solid #ddd;  
 border: 1px solid #ddd;  
}  
}  
  
.deposit-box {  
.deposit-box {  
 background: var(--beige-main);  
 padding: 15px;  
 border-radius: 10px;  
 border-radius: 10px;  
 margin-bottom: 15px;  
 margin-bottom: 15px;  
 font-weight: 500;  
 font-weight: 500;  
}  
}  
  
footer {  
 background: var(--dark);  
 background: var(--dark);  
 color: white;  
 color: white;  
 padding: 40px;  
 padding: 40px;  
 text-align: center;  
 text-align: center;  
}  
}  
  
@media (max-width: 768px) {  
@media (max-width: 768px) {  
 .services {  
   flex-direction: column;  
   flex-direction: column;  
   align-items: center;  
 }  
}  
}  
  
</style>  
</style>  
</head>  
</head>  
  
<body>  
  
<section class="hero">  
 <div class="arch">  
 <div class="arch">  
   <img src="logo.png" alt="Haus of Bellezza Logo" class="logo">  
   <img src="logo.png" alt="Haus of Bellezza Logo" class="logo">  
   <h1>Luxury Lash Studio</h1>  
   <h1>Luxury Lash Studio</h1>  
   <p>Brisbane</p>  
   <p>Brisbane</p>  
   <button class="btn" onclick="document.getElementById('booking').scrollIntoView()">Book Appointment</button>  
 </div>  
 </div>  
</section>  
</section>  
  
<section>  
<section>  
 <h2>Lash Services</h2>  
 <h2>Lash Services</h2>  
 <div class="services">  
 <div class="services">  
   <div class="card">  
   <div class="card">  
     <h3>Classic</h3>  
     <p>Full Set – $60</p>  
     <p>Full Set – $60</p>  
     <p>Infill – $40</p>  
     <p>Infill – $40</p>  
   </div>  
   </div>  
   <div class="card">  
     <h3>Volume</h3>  
     <h3>Volume</h3>  
     <p>Full Set – $80</p>  
     <p>Full Set – $80</p>  
     <p>Infill – $60</p>  
     <p>Infill – $60</p>  
   </div>  
   </div>  
   <div class="card">  
   <div class="card">  
     <h3>Mega Volume</h3>  
     <h3>Mega Volume</h3>  
     <p>Full Set – $100</p>  
     <p>Infill – $80</p>  
     <p>Infill – $80</p>  
   </div>  
 </div>  
 </div>  
</section>  
</section>  
  
<section id="booking">  
 <h2>Secure Your Appointment</h2>  
  
 <div class="booking-form">  
 <div class="booking-form">  
   <input type="text" placeholder="Full Name" required>  
   <input type="email" placeholder="Email Address" required>  
   <input type="email" placeholder="Email Address" required>  
   <input type="tel" placeholder="Phone Number" required>  
   <input type="tel" placeholder="Phone Number" required>  
  
   <select id="service" onchange="calculateDeposit()" required>  
   <select id="service" onchange="calculateDeposit()" required>  
     <option value="">Select Service</option>  
     <option value="classic60">Classic Full Set - $60</option>  
     <option value="classic60">Classic Full Set - $60</option>  
     <option value="classic40">Classic Infill - $40</option>  
     <option value="classic40">Classic Infill - $40</option>  
     <option value="volume80">Volume Full Set - $80</option>  
     <option value="volume80">Volume Full Set - $80</option>  
     <option value="volume60">Volume Infill - $60</option>  
     <option value="mega100">Mega Volume Full Set - $100</option>  
     <option value="mega100">Mega Volume Full Set - $100</option>  
     <option value="mega80">Mega Volume Infill - $80</option>  
     <option value="mega80">Mega Volume Infill - $80</option>  
   </select>  
  
   <div class="deposit-box" id="depositBox">  
   <div class="deposit-box" id="depositBox">  
     Deposit required: $0  
     Deposit required: $0  
   </div>  
   </div>  
  
   <button class="btn" onclick="redirectToPayment()">Pay Deposit</button>  
 </div>  
 </div>  
</section>  
</section>  
  
<footer>  
<footer>  
 <p>Brisbane | 0434 108 822 | @hausofbellezza</p>  
 <p>Brisbane | 0434 108 822 | @hausofbellezza</p>  
 <p>© 2026 Haus of Bellezza</p>  
 <p>© 2026 Haus of Bellezza</p>  
</footer>  
  
<script>  
<script>  
  
const services = {  
const services = {  
 classic60: { price: 60, link: "YOUR_STRIPE_LINK_18" },  
 classic40: { price: 40, link: "YOUR_STRIPE_LINK_12" },  
 volume80: { price: 80, link: "YOUR_STRIPE_LINK_24" },  
 volume60: { price: 60, link: "YOUR_STRIPE_LINK_18" },  
 volume60: { price: 60, link: "YOUR_STRIPE_LINK_18" },  
 mega100: { price: 100, link: "YOUR_STRIPE_LINK_30" },  
 mega80: { price: 80, link: "YOUR_STRIPE_LINK_24" }  
};  
};  
  
function calculateDeposit() {  
function calculateDeposit() {  
 const selected = document.getElementById("service").value;  
 if (services[selected]) {  
   const deposit = services[selected].price * 0.3;  
   document.getElementById("depositBox").innerHTML =  
     "Deposit required (30%): $" + deposit.toFixed(2);  
 }  
 }  
}  
}  
  
function redirectToPayment() {  
 const selected = document.getElementById("service").value;  
 const selected = document.getElementById("service").value;  
 if (services[selected]) {  
   window.location.href = services[selected].link;  
   window.location.href = services[selected].link;  
 } else {  
 } else {  
   alert("Please select a service.");  
 }  
 }  
}  
  
</script>  
</script>  
  
</body>  
</body>  
</html>  
