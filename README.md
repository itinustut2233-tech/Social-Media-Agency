<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<title>Social Media Agency</title>
<style>
body {
    font-family: 'Arial', sans-serif;
    margin:0; padding:0;
    background: linear-gradient(135deg, #f0f2f5, #d9e2ec);
    color: #333; text-align:center;
}
header {
    background:#1f1f2e url('https://i.ibb.co/3r8RJ2X/social-media-agency-banner.jpg') no-repeat center/cover;
    color:#fff; padding:25px;
}
header img { height:60px; }
h1 { margin:10px 0 0 0; font-size:2em; text-shadow:1px 1px 5px #00000050; }
#login, #admin, #shop { display:none; padding:30px 20px; }
input, label { margin:5px 0; padding:8px; width:250px; border:1px solid #ccc; border-radius:5px; }
button {
    padding:8px 15px; background:#ff4081; color:white; border:none; cursor:pointer; border-radius:5px; margin-top:5px;
    transition:0.3s;
}
button:hover { background:#e60073; }
.card {
    background: rgba(255,255,255,0.95); padding:15px; margin:15px;
    border-radius:10px; display:inline-block; width:220px;
    box-shadow:0 4px 10px rgba(0,0,0,0.15);
    transition:transform 0.3s, box-shadow 0.3s;
}
.card:hover { transform:translateY(-5px); box-shadow:0 8px 20px rgba(0,0,0,0.2); }
.card img { width:100%; border-radius:8px; }
#popup { position:fixed; bottom:20px; left:20px; background:#111; color:white; padding:12px 18px; border-radius:10px; display:none; font-weight:bold; }
#dropZone { border:2px dashed #ff4081; padding:15px; margin:10px 0; border-radius:10px; cursor:pointer; transition:background 0.3s; }
#dropZone.hover { background:#ffe6f2; }
#list p { display:flex; justify-content:space-between; align-items:center; margin:5px 0; background:#f9f9f9; padding:5px 10px; border-radius:5px; }
#list img { height:40px; margin:0 10px; }
</style>
</head>
<body>

<header>
  <img src="https://i.ibb.co/7QpKsCX/logo.png" alt="Logo">
  <h1>🔥 Social Media Agency</h1>
</header>

<!-- LOGIN -->
<div id="login">
<h2>Admin Login</h2>
<input id="user" placeholder="Username"><br>
<input id="pass" type="password" placeholder="Password"><br><br>
<button onclick="login()">Login</button>
</div>

<!-- ADMIN -->
<div id="admin">
<h2>Admin Panel</h2>
<input id="name" placeholder="Product Name"><br>
<input id="img" placeholder="Image URL"><br>
<div id="dropZone">Drag & Drop Image Here</div>
<button onclick="addProduct()">Add Product</button>
<button onclick="logout()">Logout</button>
<h3>Product List</h3>
<div id="list"></div>
<hr>
<button onclick="showShop()">Go To Shop</button>
</div>

<!-- SHOP -->
<div id="shop" style="min-height:100vh; padding-top:20px;">
<h2>🔥 Social Media Agency Shop</h2>
<button onclick="showLogin()">Admin Login</button>
<div id="products"></div>
</div>

<div id="popup"></div>

<script>
const loginDiv = document.getElementById("login");
const adminDiv = document.getElementById("admin");
const shopDiv = document.getElementById("shop");
const productsBox = document.getElementById("products");
const listDiv = document.getElementById("list");
const popup = document.getElementById("popup");
const number = "8801836753899";
const dropZone = document.getElementById("dropZone");

// 20 ready products with live image URLs
let defaultProducts = [
{name:"🔥 Facebook 1K Followers",img:"https://i.ibb.co/3W0hYQF/fb.jpg"},
{name:"🔥 Facebook 10K Followers",img:"https://i.ibb.co/3W0hYQF/fb.jpg"},
{name:"💰 FB Page Monetization",img:"https://i.ibb.co/3W0hYQF/fb.jpg"},
{name:"▶️ YouTube 1K Subscribers",img:"https://i.ibb.co/Y2y5m6k/yt.jpg"},
{name:"⏱️ YouTube 4K Watch Time",img:"https://i.ibb.co/Y2y5m6k/yt.jpg"},
{name:"💸 YouTube Monetization",img:"https://i.ibb.co/Y2y5m6k/yt.jpg"},
{name:"📸 Instagram 1K Followers",img:"https://i.ibb.co/2t7Z8wK/insta.jpg"},
{name:"🔥 Instagram 5K Followers",img:"https://i.ibb.co/2t7Z8wK/insta.jpg"},
{name:"✔️ Instagram Blue Tick",img:"https://i.ibb.co/2t7Z8wK/insta.jpg"},
{name:"🎵 TikTok 1K Followers",img:"https://i.ibb.co/0jqHpnp/tiktok.jpg"},
{name:"🔥 TikTok 10K Followers",img:"https://i.ibb.co/0jqHpnp/tiktok.jpg"},
{name:"🚀 TikTok Viral Course",img:"https://i.ibb.co/0jqHpnp/tiktok.jpg"},
{name:"🤖 AI Tools Premium",img:"https://i.ibb.co/Z1Z8z9T/ai.jpg"},
{name:"🧠 ChatGPT Premium Guide",img:"https://i.ibb.co/Z1Z8z9T/ai.jpg"},
{name:"🎨 Canva Pro Access",img:"https://i.ibb.co/Z1Z8z9T/ai.jpg"},
{name:"🌐 Website Templates",img:"https://i.ibb.co/7QpKsCX/web.jpg"},
{name:"🛒 Shopify Store Setup",img:"https://i.ibb.co/7QpKsCX/web.jpg"},
{name:"🧩 WordPress Theme",img:"https://i.ibb.co/7QpKsCX/web.jpg"},
{name:"💼 Freelancing Course",img:"https://i.ibb.co/9Vx9H1k/course.jpg"},
{name:"📊 Digital Marketing Masterclass",img:"https://i.ibb.co/9Vx9H1k/course.jpg"}
];
let products = JSON.parse(localStorage.getItem("products")) || defaultProducts;

// Page Controls
function showLogin(){loginDiv.style.display="block";adminDiv.style.display="none";shopDiv.style.display="none";}
function showAdmin(){loginDiv.style.display="none";adminDiv.style.display="block";shopDiv.style.display="none";loadProducts();}
function showShop(){loginDiv.style.display="none";adminDiv.style.display="none";shopDiv.style.display="block";renderProducts();}

// Login
function login(){if(document.getElementById("user").value==="admin" && document.getElementById("pass").value==="1234"){localStorage.setItem("admin","true");showAdmin();}else{alert("Wrong!");}}
function logout(){localStorage.removeItem("admin");showShop();}

// Admin Product Functions
function addProduct(){const n=document.getElementById("name").value;const i=document.getElementById("img").value;if(n&&i){products.push({name:n,img:i});localStorage.setItem("products",JSON.stringify(products));loadProducts();}}
function loadProducts(){listDiv.innerHTML="";products.forEach((p,i)=>{listDiv.innerHTML+=`<p>${p.name} <img src="${p.img}"> <button onclick="del(${i})">Delete</button></p>`;});}
function del(i){products.splice(i,1);localStorage.setItem("products",JSON.stringify(products));loadProducts();}

// Render Shop with COVID filter
function renderProducts(){
    productsBox.innerHTML="";
    products.forEach(p=>{
        if(!/covid/i.test(p.name)){ 
            let msg=encodeURIComponent("Hi, ami "+p.name+" nite chai. Price koto?");
            productsBox.innerHTML+=`<div class="card"><img src="${p.img}"><h3>${p.name}</h3><p style="color:red;">🔥 Inbox for Price</p><p style="color:orange;">⚡ Limited Offer</p><a href="https://wa.me/${number}?text=${msg}"><button>Message Now</button></a></div>`;
        }
    });
}

// Drag & Drop Image Upload
dropZone.addEventListener("dragover",e=>{e.preventDefault();dropZone.classList.add("hover");});
dropZone.addEventListener("dragleave",e=>{dropZone.classList.remove("hover");});
dropZone.addEventListener("drop",e=>{e.preventDefault();dropZone.classList.remove("hover");const file=e.dataTransfer.files[0];if(file){const reader=new FileReader();reader.onload=function(){document.getElementById("img").value=reader.result;};reader.readAsDataURL(file);}});

// Fake Popup
setInterval(()=>{
    const n=["Rahim","Karim","Sohan"];
    const p=["Followers","AI Tools","Subscribers"];
    popup.innerHTML="🔥 "+n[Math.floor(Math.random()*3)]+" ordered "+p[Math.floor(Math.random()*3)];
    popup.style.display="block";
    setTimeout(()=>popup.style.display="none",3000);
},5000);

// Init
if(localStorage.getItem("admin")==="true"){showAdmin();}else{showShop();}
</script>

</body>
</html>
