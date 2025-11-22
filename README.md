# Nice-looking-
ادوات و مستحضرات تجميل
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عالم الجمال والإبداع</title>
<style>
body { font-family: Arial, sans-serif; margin:0; padding:0; background:#f0f0f5; }
header { background:#ff3399; color:white; text-align:center; padding:20px 0; position:sticky; top:0; z-index:1000; }
h1 { margin:0; display:inline-block; }
nav { display:flex; flex-wrap:wrap; justify-content:center; margin:10px 0; gap:10px; }
nav button { padding:10px 15px; cursor:pointer; border:none; border-radius:5px; color:white; font-weight:bold; transition:0.3s; }
nav button:hover { opacity:0.8; }
#slider { position:relative; max-width:100%; height:350px; overflow:hidden; margin-bottom:20px; border-radius:10px; }
#slider img { width:100%; height:350px; object-fit:cover; position:absolute; top:0; left:0; opacity:0; transition:opacity 1s ease-in-out; }
.slider-text { position:absolute; top:20%; left:10%; color:white; font-size:2em; text-shadow:2px 2px 6px rgba(0,0,0,0.7); }
.slider-button { margin-top:15px; padding:10px 20px; background:#33cc33; color:white; border:none; cursor:pointer; border-radius:5px; font-weight:bold; transition:0.3s; }
.slider-button:hover { background:#28a428; }
#loginForm { display:none; margin:20px auto; padding:20px; width:90%; max-width:350px; background:#fff; border-radius:8px; box-shadow:0 0 10px rgba(0,0,0,0.1); }
input, select { width:90%; padding:8px; margin:5px 0; }
.category { display:none; padding:10px; border-radius:8px; margin:10px; }
.product { border:1px solid #ccc; padding:15px; margin:10px; display:inline-block; width:200px; background:white; border-radius:8px; box-shadow:2px 2px 8px rgba(0,0,0,0.1); vertical-align:top; transition:0.3s; }
.product:hover { transform:scale(1.05); }
.product img { width:100%; border-radius:5px; margin-bottom:5px; }
table { margin:20px auto; border-collapse:collapse; width:90%; max-width:800px; }
th, td { border:1px solid #ccc; padding:10px; text-align:center; }
th { background:#ff3399; color:white; }
footer { background:#333; color:white; text-align:center; padding:15px; margin-top:30px; }
button.action { background:#33cc33; border-radius:5px; padding:10px; color:white; border:none; cursor:pointer; margin:5px; transition:0.3s; }
button.action:hover { background:#28a428; }
button.danger { background:#cc3333; border-radius:5px; padding:10px; color:white; border:none; cursor:pointer; margin:5px; transition:0.3s; }
button.danger:hover { background:#a82828; }
.offer-product { display:inline-block; width:200px; margin:10px; background:white; border-radius:10px; padding:10px; box-shadow:2px 2px 8px rgba(0,0,0,0.1); transition:0.3s; }
.offer-product:hover { transform:scale(1.05); }
</style>
</head>
<body>

<header>
<h1>عالم الجمال والإبداع</h1>
</header>

<nav id="navButtons"></nav>

<div id="slider">
<img src="images/banner1.jpg">
<div class="slider-text">عروض اليوم - تخفيض 20% <br><button class="slider-button" onclick="showCategory('مستحضرات تجميل')">تسوق الآن</button></div>

<img src="images/banner2.jpg">
<div class="slider-text">أحدث مستحضرات التجميل <br><button class="slider-button" onclick="showCategory('مستحضرات تجميل')">تسوق الآن</button></div>

<img src="images/banner3.jpg">
<div class="slider-text">أفضل العطور <br><button class="slider-button" onclick="showCategory('عطور')">تسوق الآن</button></div>
</div>

<div id="loginForm">
<h3>تسجيل الدخول</h3>
<input type="text" id="username" placeholder="اسم المستخدم"><br>
<input type="password" id="password" placeholder="كلمة المرور"><br>
<button onclick="login()" class="action">دخول</button>
</div>

<div id="categories"></div>

<h2>سلة التسوق / الفاتورة</h2>
<label>اختر منطقة التسليم:</label>
<select id="deliveryArea">
<option value="">-- اختر المنطقة --</option>
<option value="صنعاء">صنعاء</option>
<option value="عدن">عدن</option>
<option value="تعز">تعز</option>
<option value="حضرموت">حضرموت</option>
</select>

<label>طريقة الدفع:</label>
<select id="paymentMethod">
<option value="">-- اختر طريقة الدفع --</option>
<option value="نقداً عند التسليم">نقداً عند التسليم</option>
<option value="بطاقة ائتمان">بطاقة ائتمان</option>
</select>

<table>
<thead>
<tr>
<th>المنتج</th>
<th>السعر</th>
<th>الكمية</th>
<th>الإجمالي</th>
<th>إجراء</th>
</tr>
</thead>
<tbody id="cart"></tbody>
</table>

<p id="total">الإجمالي الكلي: 0 ريال</p>
<button class="action" onclick="showCartSummary()">عرض الملخص</button>
<button class="danger" onclick="clearCart()">مسح السلة</button>

<div id="cartSummary" style="display:none; margin-top:20px; padding:15px; background:#fff; border-radius:8px;">
<h3>ملخص الطلب</h3>
<div id="summaryItems" style="display:flex; flex-wrap:wrap; gap:10px;"></div>
<p id="summarySubtotal"></p>
<p id="summaryDelivery"></p>
<p id="summaryTotal" style="font-weight:bold;"></p>
<p id="summaryArea"></p>
<p id="summaryPayment"></p>
<button class="action" onclick="confirmVisualOrder()">تأكيد الطلب</button>
</div>

<div id="sellProductForm" style="margin:20px; padding:15px; background:#fff; border-radius:8px;">
<h3>بيع منتجك على الموقع</h3>
<input type="text" id="sellerName" placeholder="اسمك"><br>
<input type="text" id="productName" placeholder="اسم المنتج"><br>
<input type="number" id="productPrice" placeholder="السعر (ريال)"><br>
<input type="number" id="productQty" placeholder="الكمية المتاحة" min="1"><br>
<input type="text" id="productDesc" placeholder="وصف المنتج"><br>
<label>اختر صورة المنتج:</label>
<input type="file" id="productImgFile" accept="image/*"><br>
<button class="action" onclick="addUserProduct()">رفع المنتج</button>
</div>

<h2>منتجات الزوار</h2>
<div id="userProducts" style="display:flex; flex-wrap:wrap; gap:10px;"></div>

<footer>جميع الحقوق محفوظة © عالم الجمال والإبداع</footer>

<script>
// بانر متحرك
let slideIndex = 0;
const slides = document.querySelectorAll("#slider img");
const texts = document.querySelectorAll("#slider .slider-text");
function showSlide(){ slides.forEach((img,i)=>img.style.opacity=(i===slideIndex?1:0)); texts.forEach((txt,i)=>txt.style.opacity=(i===slideIndex?1:0)); slideIndex=(slideIndex+1)%slides.length; }
showSlide();
setInterval(showSlide,4000);

// المنتجات الأساسية
const data = {
"مستحضرات تجميل":[
{name:"كريم وجه", price:100, img:"images/product1.jpg"},
{name:"روج", price:50, img:"images/product2.jpg"}
],
"عطور":[
{name:"عطر نسائي", price:200, img:"images/product3.jpg"},
{name:"عطر رجالي", price:250, img:"images/product4.jpg"}
]
};

// إنشاء الأقسام
const nav=document.getElementById('navButtons');
Object.keys(data).forEach(cat=>{
  const btn=document.createElement('button');
  btn.textContent=cat;
  btn.style.backgroundColor=(cat==="مستحضرات تجميل")?"#ff66b2":"#3399ff";
  btn.onclick=()=>showCategory(cat);
  nav.appendChild(btn);
});

const loginBtn=document.createElement('button'); loginBtn.textContent="تسجيل الدخول"; loginBtn.style.backgroundColor="#ff99cc"; loginBtn.onclick=()=>document.getElementById('loginForm').style.display='block'; nav.appendChild(loginBtn);

// عرض الأقسام
const categoriesDiv=document.getElementById('categories');
Object.keys(data).forEach(cat=>{
  const div=document.createElement('div'); div.id=cat; div.className="category";
  const h2=document.createElement('h2'); h2.textContent=cat; div.appendChild(h2);
  data[cat].forEach((prod,i)=>{
    const pDiv=document.createElement('div'); pDiv.className="product";
    pDiv.innerHTML=`<img src="${prod.img}" alt="${prod.name}"><h3>${prod.name}</h3><p>السعر: ${prod.price} ريال</p>
    <label>الكمية: <input type="number" id="qty_${cat}_${i}" value="1" min="1"></label><br>
    <button onclick="addToCart('${prod.name}', ${prod.price}, document.getElementById('qty_${cat}_${i}').value)" class="action">أضف للسلة</button>`;
    div.appendChild(pDiv);
  });
  categoriesDiv.appendChild(div);
});

// سلة التسوق
let cartItems=JSON.parse(localStorage.getItem('cart'))||[];
updateCart();

function addToCart(name, price, qty){
  qty=parseInt(qty);
  const existing=cartItems.find(item=>item.name===name);
  if(existing){existing.quantity+=qty; existing.total=existing.quantity*existing.price;}
  else{cartItems.push({name, price, quantity:qty, total:price*qty});}
  saveCart(); updateCart();
}

function updateCart(){
  const cartList=document.getElementById('cart'); cartList.innerHTML='';
  let grandTotal=0;
  cartItems.forEach((item,index)=>{
    const tr=document.createElement('tr');
    tr.innerHTML=`<td>${item.name}</td><td>${item.price}</td><td>${item.quantity}</td><td>${item.total}</td>
    <td><button class="danger" onclick="removeItem(${index})">حذف</button></td>`;
    cartList.appendChild(tr);
    grandTotal+=item.total;
  });
  document.getElementById('total').textContent='الإجمالي الكلي: '+grandTotal+' ريال';
}

function removeItem(index){ cartItems.splice(index,1); saveCart(); updateCart(); }
function saveCart(){ localStorage.setItem('cart', JSON.stringify(cartItems)); }
function clearCart(){ if(confirm("هل تريد مسح السلة؟")){ cartItems=[]; saveCart(); updateCart(); } }
function showCategory(cat){ document.querySelectorAll('.category').forEach(c=>c.style.display='none'); document.getElementById(cat).style.display='block'; }
function login(){ const user=document.getElementById('username').value; const pass=document.getElementById('password').value; if(user && pass){ alert("تم تسجيل الدخول باسم: "+user); } else alert("الرجاء إدخال اسم المستخدم وكلمة المرور"); }

// رفع منتجات الزوار
let userProducts=[];
function addUserProduct(){
  const name=document.getElementById('productName').value;
  const price=parseFloat(document.getElementById('productPrice').value);
  const qty=parseInt(document.getElementById('productQty').value);
  const desc=document.getElementById('productDesc').value;
  const file=document.getElementById('productImgFile').files[0];
  if(!name||!price||!qty||!desc||!file){ alert("يرجى تعبئة كل الحقول واختيار الصورة"); return; }
  const reader=new FileReader();
  reader.onload=function(e){
    const imgSrc=e.target.result;
    const product={name, price, quantity:qty, desc, img:imgSrc};
    userProducts.push(product);
    displayUserProducts();
  };
  reader.readAsDataURL(file);
}

function displayUserProducts(){
  const div=document.getElementById('userProducts'); div.innerHTML='';
  userProducts.forEach((prod,index)=>{
    const pDiv=document.createElement('div'); pDiv.className="product";
    const finalPrice=prod.price*1.05; // 5٪ عمولة
    pDiv.innerHTML=`<img src="${prod.img}" alt="${prod.name}"><h3>${prod.name}</h3><p>السعر: ${finalPrice.toFixed(2)} ريال (شامل عمولة الموقع)</p>
    <p>${prod.desc}</p>
    <label>الكمية: <input type="number" id="userQty_${index}" value="1" min="1"></label><br>
    <button class="action" onclick="addUserCart(${index}, document.getElementById('userQty_${index}').value)">أضف للسلة</button>`;
    div.appendChild(pDiv);
  });
}

function addUserCart(index, qty){
  qty=parseInt(qty);
  const prod=userProducts[index];
  const finalPrice=prod.price*1.05;
  const existing=cartItems.find(item=>item.name===prod.name);
  if(existing){existing.quantity+=qty; existing.total=existing.quantity*existing.price;}
  else{cartItems.push({name:prod.name, price:finalPrice, quantity:qty, total:finalPrice*qty});}
  saveCart(); updateCart();
}

// ملخص الطلب
function showCartSummary(){
  if(cartItems.length===0){ alert("السلة فارغة!"); return; }
  const summary=document.getElementById('cartSummary'); summary.style.display='block';
  const itemsDiv=document.getElementById('summaryItems'); itemsDiv.innerHTML='';
  let subtotal=0;
  cartItems.forEach(item=>{
    const div=document.createElement('div');
    div.innerHTML=`${item.name} x ${item.quantity} = ${item.total} ريال`;
    itemsDiv.appendChild(div);
    subtotal+=item.total;
  });
  const area=document.getElementById('deliveryArea').value || "غير محدد";
  const payment=document.getElementById('paymentMethod').value || "غير محدد";
  document.getElementById('summarySubtotal').textContent='الإجمالي قبل التسليم: '+subtotal.toFixed(2)+' ريال';
  document.getElementById('summaryDelivery').textContent='تكلفة التسليم: حسب المنطقة';
  document.getElementById('summaryTotal').textContent='الإجمالي الكلي: '+subtotal.toFixed(2)+' ريال';
  document.getElementById('summaryArea').textContent='منطقة التسليم: '+area;
  document.getElementById('summaryPayment').textContent='طريقة الدفع: '+payment;
}

function confirmVisualOrder(){ alert("شكراً على الشراء! سيتم تجهيز طلبك."); cartItems=[]; saveCart(); updateCart(); document.getElementById('cartSummary').style.display='none'; }
</script>

</body>
</html>
