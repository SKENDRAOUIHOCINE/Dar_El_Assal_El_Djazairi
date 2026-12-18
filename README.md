<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#17452e">
<title>DAR EL ASSAL | Boutique de miel algérien</title>
<style>
:root{--green:#17452e;--green2:#24623f;--gold:#d6a63b;--cream:#fff8e9;--ink:#263329;--muted:#68736a;--line:#eadfc8}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#fffdf8;color:var(--ink)}
header{background:linear-gradient(120deg,#123b28,#28603e);color:#fff;padding:18px 5vw 26px}
.top{display:flex;align-items:center;justify-content:space-between;gap:15px;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:12px}.seal{width:54px;height:54px;border:2px solid var(--gold);border-radius:50%;display:grid;place-items:center;font-size:28px;background:#ffffff12}
.brand h1{font-family:Georgia,serif;margin:0;font-size:clamp(22px,4vw,32px);letter-spacing:1px}.brand small{display:block;color:#f2d991;margin-top:3px}
.lang button,.cartbtn{border:1px solid #e8d39c;color:white;background:#ffffff12;padding:9px 13px;border-radius:22px;cursor:pointer}
.lang button.active{background:var(--gold);color:#172c1d;font-weight:bold}
.hero{padding:35px 0 18px;max-width:850px}.hero h2{font-family:Georgia,serif;font-size:clamp(30px,5vw,48px);line-height:1.1;margin:0 0 12px}.hero p{font-size:17px;line-height:1.6;color:#f4ead5;margin:0 0 18px}
.badges{display:flex;gap:10px;flex-wrap:wrap}.badge{background:#ffffff16;border:1px solid #ffffff38;padding:8px 12px;border-radius:20px;font-size:13px}
main{max-width:1150px;margin:auto;padding:28px 5vw 60px}
.sectionhead{display:flex;justify-content:space-between;align-items:end;gap:15px;flex-wrap:wrap;margin-bottom:18px}.sectionhead h2{font-family:Georgia,serif;color:var(--green);margin:0;font-size:28px}.sectionhead p{margin:5px 0 0;color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.card{border:1px solid var(--line);border-radius:17px;overflow:hidden;background:white;box-shadow:0 5px 18px #45320d0a;display:flex;flex-direction:column}
.cardtop svg{height:104px;width:auto;filter:drop-shadow(0 5px 5px rgba(60,30,0,.25))}.cardtop{height:118px;background:radial-gradient(circle at 50% 40%,#fff1c5,#f7e3ae 55%,#e9d19a);display:grid;place-items:center;font-size:55px}
.cardbody{padding:15px;display:flex;flex-direction:column;gap:9px;flex:1}.card h3{margin:0;color:var(--green);font-size:18px}.arabic{font-size:18px;direction:rtl}.desc{font-size:13px;color:var(--muted);min-height:32px;line-height:1.4}
.price{font-weight:bold;color:#8b5c0a;font-size:17px}.subprice{font-size:12px;color:var(--muted)}
.controls{display:flex;gap:8px;margin-top:auto}.controls select{min-width:0;flex:1;border:1px solid var(--line);border-radius:8px;padding:9px;background:#fff}.add{background:var(--green);color:#fff;border:0;border-radius:9px;padding:10px 13px;cursor:pointer;font-weight:bold}
.layout{display:grid;grid-template-columns:1.25fr .75fr;gap:22px;margin-top:35px;align-items:start}
.panel{border:1px solid var(--line);border-radius:16px;padding:18px;background:white}.panel h2{margin:0 0 14px;color:var(--green);font-family:Georgia,serif}
.cartline{display:flex;justify-content:space-between;gap:10px;border-bottom:1px solid #f0eadf;padding:10px 0;font-size:14px}.cartline button{border:0;background:none;color:#a23b2d;cursor:pointer}.empty{color:var(--muted);font-size:14px;padding:10px 0}
.total{display:flex;justify-content:space-between;font-weight:bold;font-size:18px;margin-top:15px;color:var(--green)}
form{display:grid;gap:10px}label{font-size:13px;font-weight:bold;color:#445248}input,select,textarea{width:100%;padding:11px;border:1px solid var(--line);border-radius:9px;font:inherit;background:#fff}textarea{min-height:72px;resize:vertical}.hint{font-size:12px;color:var(--muted);line-height:1.45}
.submit{background:var(--gold);color:#1c2b20;border:0;padding:13px;border-radius:10px;font-weight:bold;font-size:15px;cursor:pointer}
.notice{background:#fff6df;border:1px solid #f0d99c;border-radius:11px;padding:12px;font-size:13px;line-height:1.5;margin-top:12px}
footer{background:#143b29;color:#eee5d2;padding:24px 5vw;text-align:center;font-size:13px;line-height:1.7}
@media(max-width:800px){.layout{grid-template-columns:1fr}.hero{padding-top:25px}}
</style>
</head>
<body>
<header>
 <div class="top">
  <div class="brand"><div class="seal">🍯</div><div><h1>DAR EL ASSAL</h1><small>دار العسل · Miel & produits de la ruche</small></div></div>
  <div class="top"><div class="lang"><button class="active" data-lang="fr">FR</button> <button data-lang="ar">ع</button> <button data-lang="en">EN</button></div><button class="cartbtn" onclick="document.getElementById('commande').scrollIntoView({behavior:'smooth'})">🛒 <span id="cartcount">0</span></button></div>
 </div>
 <div class="hero">
  <h2 data-t="heroTitle">La richesse de la nature algérienne, chez vous.</h2>
  <p data-t="heroText">Découvrez nos variétés de miel et nos produits de la ruche. Choisissez vos articles, composez votre panier et envoyez votre demande de commande en quelques étapes.</p>
  <div class="badges"><span class="badge" data-t="badgePrice">Miel : 4 500 DA / kg</span><span class="badge" data-t="badgeDelivery">Livraison dans les 69 wilayas</span><span class="badge" data-t="badgePayment">Paiement à la livraison</span></div>
 </div>
</header>
<main>
 <div class="sectionhead"><div><h2 data-t="catalog">Notre catalogue</h2><p data-t="catalogSub">Sélectionnez le format et ajoutez vos produits au panier.</p></div></div>
 <div class="grid" id="products"></div>
 <div class="layout" id="commande">
  <section class="panel"><h2 data-t="yourOrder">Votre panier</h2><div id="cart"><div class="empty" data-t="empty">Votre panier est vide.</div></div><div class="total"><span data-t="productsTotal">Total produits</span><span id="subtotal">0 DA</span></div><div class="notice" data-t="deliveryNotice">Les frais de livraison varient selon la wilaya. Ils seront confirmés avant validation définitive de la commande.</div></section>
  <section class="panel"><h2 data-t="orderDetails">Informations de commande</h2>
   <form id="orderForm">
    <label><span data-t="fullName">Nom et prénom</span><input name="name" required autocomplete="name"></label>
    <label><span data-t="phone">Téléphone</span><input name="phone" type="tel" required autocomplete="tel" placeholder="05 / 06 / 07 ..."></label>
    <label><span data-t="wilaya">Wilaya</span><input name="wilaya" required list="wilayas" placeholder="Votre wilaya"><datalist id="wilayas"></datalist></label>
    <label><span data-t="commune">Commune</span><input name="commune" required></label>
    <label><span data-t="address">Adresse de livraison</span><textarea name="address" required></textarea></label>
    <label><span data-t="notes">Remarques (facultatif)</span><textarea name="notes"></textarea></label>
    <button class="submit" type="submit" data-t="sendOrder">Envoyer ma demande de commande</button>
   </form>
   <p class="hint" data-t="privacy">Vos coordonnées sont utilisées uniquement pour traiter votre demande de commande. N'envoyez pas d'informations bancaires.</p>
   <div id="result" class="notice" hidden></div>
  </section>
 </div>
</main>
<footer>🍯 <strong>DAR EL ASSAL – دار العسل</strong><br><span data-t="footer">L'authenticité de la nature algérienne chez vous.</span><br>Algérie · Livraison selon disponibilité du transporteur</footer>
<script>
const WHATSAPP_NUMBER = "213556371384"; // À renseigner : indicatif + numéro, chiffres uniquement, ex. 213XXXXXXXXX
const products = [
 {id:"sidr",fr:"Miel de Sidr",ar:"عسل السدر",en:"Sidr honey",emoji:"🌼",type:"honey",kg:6000,c:"#8F4A0E"},
 {id:"roquette",fr:"Miel de roquette",ar:"عسل الجرجير",en:"Rocket flower honey",emoji:"🌿",type:"honey",kg:4500,c:"#E0B13A"},
 {id:"montagne",fr:"Miel de montagne",ar:"عسل الجبلي",en:"Mountain honey",emoji:"🏔️",type:"honey",kg:4500,c:"#C9801A"},
 {id:"eucalyptus",fr:"Miel d'eucalyptus",ar:"عسل الكاليتوس",en:"Eucalyptus honey",emoji:"🌳",type:"honey",kg:4500,c:"#B8691A"},
 {id:"orange",fr:"Miel d'oranger",ar:"عسل البرتقال",en:"Orange blossom honey",emoji:"🍊",type:"honey",kg:3500,c:"#F5C842"},
 {id:"labinah",fr:"Miel de Labinah",ar:"عسل اللبينة",en:"Labinah honey",emoji:"🌸",type:"honey",kg:4500,c:"#D99A22"},
 {id:"chardon",fr:"Miel de chardon de chamelle",ar:"عسل شوك الإبل",en:"Camel-thorn honey",emoji:"🌺",type:"honey",kg:3500,c:"#E9A92B"},
 {id:"force",fr:"Mélange Force",ar:"خلطة القوة",en:"Strength blend",emoji:"🍯",type:"other",kg:10000,sizes:[250,500,1000],c:"#4A2A0C"},
 {id:"pollen",fr:"Pollen d'abeille",ar:"حبوب الطلع",en:"Bee pollen",emoji:"🐝",type:"other",f:[[250,300]],c:"#F2B705"},
 {id:"propolis",fr:"Propolis",ar:"العكبر",en:"Propolis",emoji:"🟤",type:"other",f:[[10,500]],c:"#6B3E12"},
];
const translations = {
 fr:{heroTitle:"La richesse de la nature algérienne, chez vous.",heroText:"Découvrez nos variétés de miel et nos produits de la ruche. Choisissez vos articles, composez votre panier et envoyez votre demande de commande en quelques étapes.",badgePrice:"Miel : dès 3 500 DA / kg",badgeDelivery:"Livraison dans les 69 wilayas",badgePayment:"Paiement à la livraison",catalog:"Notre catalogue",catalogSub:"Sélectionnez le format et ajoutez vos produits au panier.",yourOrder:"Votre panier",empty:"Votre panier est vide.",productsTotal:"Total produits",deliveryNotice:"Les frais de livraison varient selon la wilaya. Ils seront confirmés avant validation définitive de la commande.",orderDetails:"Informations de commande",fullName:"Nom et prénom",phone:"Téléphone",wilaya:"Wilaya",commune:"Commune",address:"Adresse de livraison",notes:"Remarques (facultatif)",sendOrder:"Envoyer ma demande de commande",privacy:"Vos coordonnées sont utilisées uniquement pour traiter votre demande de commande. N'envoyez pas d'informations bancaires.",footer:"L'authenticité de la nature algérienne chez vous.",add:"Ajouter",select:"Format",askPrice:"Prix sur demande",perKg:"Prix au kilo",perSize:"Prix selon le format",added:"Ajouté au panier.",needCart:"Ajoutez au moins un produit avant d'envoyer la commande.",orderCopied:"Votre demande est prête. Le récapitulatif a été copié si votre navigateur le permet. Contactez la boutique pour confirmer les frais de livraison et la disponibilité.",remove:"Retirer",format:"Format",qty:"Qté",total:"Total",otherNote:"Tarif à confirmer"},
 ar:{heroTitle:"خيرات الطبيعة الجزائرية إلى باب بيتكم.",heroText:"اكتشفوا أنواع العسل ومنتجات الخلية. اختاروا منتجاتكم وأضيفوها إلى السلة ثم أرسلوا طلبكم بسهولة.",badgePrice:"العسل: ابتداءً من 3500 دج / كغ",badgeDelivery:"توصيل إلى 69 ولاية",badgePayment:"الدفع عند الاستلام",catalog:"كتالوج منتجاتنا",catalogSub:"اختاروا الوزن ثم أضيفوا المنتج إلى السلة.",yourOrder:"سلة المشتريات",empty:"السلة فارغة.",productsTotal:"مجموع المنتجات",deliveryNotice:"تختلف تكلفة التوصيل حسب الولاية، ويتم تأكيدها قبل تثبيت الطلب نهائياً.",orderDetails:"معلومات الطلب",fullName:"الاسم واللقب",phone:"رقم الهاتف",wilaya:"الولاية",commune:"البلدية",address:"عنوان التوصيل",notes:"ملاحظات (اختياري)",sendOrder:"إرسال طلب الشراء",privacy:"تُستخدم معلوماتكم لمعالجة الطلب فقط. لا ترسلوا معلومات مصرفية.",footer:"أصالة الطبيعة الجزائرية في كل قطرة.",add:"أضف",select:"الوزن",askPrice:"السعر عند الطلب",perKg:"السعر للكيلوغرام",perSize:"السعر حسب الوزن",added:"تمت الإضافة إلى السلة.",needCart:"أضيفوا منتجاً واحداً على الأقل قبل إرسال الطلب.",orderCopied:"طلبكم جاهز. تم نسخ التفاصيل إن كان المتصفح يسمح بذلك. يرجى التواصل مع المتجر لتأكيد التوصيل والتوفر.",remove:"حذف",format:"الوزن",qty:"الكمية",total:"المجموع",otherNote:"السعر يُحدد عند الطلب"},
 en:{heroTitle:"The richness of Algerian nature, delivered to you.",heroText:"Discover our honey varieties and hive products. Choose your items, build your basket and send your order request in a few steps.",badgePrice:"Honey: from 3,500 DZD / kg",badgeDelivery:"Delivery across 69 wilayas",badgePayment:"Cash on delivery",catalog:"Our catalogue",catalogSub:"Choose a size and add products to your basket.",yourOrder:"Your basket",empty:"Your basket is empty.",productsTotal:"Products total",deliveryNotice:"Delivery fees vary by wilaya. They will be confirmed before the order is finalized.",orderDetails:"Order information",fullName:"Full name",phone:"Phone number",wilaya:"Wilaya",commune:"Commune",address:"Delivery address",notes:"Notes (optional)",sendOrder:"Send order request",privacy:"Your details are used only to process your order. Do not send bank details.",footer:"The authenticity of Algerian nature in every drop.",add:"Add",select:"Size",askPrice:"Price on request",perKg:"Price per kilo",perSize:"Price per size",added:"Added to basket.",needCart:"Add at least one product before sending your order.",orderCopied:"Your request is ready. The summary was copied if your browser allows it. Contact the shop to confirm delivery fees and availability.",remove:"Remove",format:"Size",qty:"Qty",total:"Total",otherNote:"Price to be confirmed"}
};
let lang="fr", cart=[];
function t(k){return translations[lang][k]||k}
function jar(p){const g="g"+p.id;return `<svg viewBox="0 0 120 130" role="img" aria-label="${p.fr}"><defs><linearGradient id="${g}" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#fff" stop-opacity=".25"/><stop offset=".45" stop-color="#000" stop-opacity="0"/><stop offset="1" stop-color="#2A1200" stop-opacity=".55"/></linearGradient></defs><rect x="34" y="20" width="52" height="12" fill="#EADFC7"/><rect x="18" y="30" width="84" height="94" rx="22" fill="${p.c}"/><rect x="18" y="30" width="84" height="94" rx="22" fill="url(#${g})"/><rect x="18" y="30" width="84" height="94" rx="22" fill="none" stroke="#fff" stroke-opacity=".45" stroke-width="2"/><rect x="26" y="42" width="7" height="62" rx="3.5" fill="#fff" fill-opacity=".4"/><rect x="30" y="6" width="60" height="18" rx="5" fill="#C9A227"/><rect x="30" y="6" width="60" height="5" rx="2.5" fill="#fff" fill-opacity=".35"/><rect x="36" y="60" width="48" height="40" rx="7" fill="#FFF6DC" stroke="#8A4B00" stroke-opacity=".5"/><text x="60" y="88" font-size="24" text-anchor="middle">${p.emoji}</text></svg>`}
function sl(s){s=Number(s);return s>=1000?(s/1000)+" kg":s+" g"}
function opts(p){return p.f?p.f.map(x=>x[0]):(p.sizes||[250,500,1000,2000,3000,5000])}
function unitPrice(p,size){size=Number(size);return p.kg?p.kg*size/1000:p.f.find(x=>x[0]===size)[1]}
function money(n){return Math.round(n).toLocaleString("fr-FR")+" DA"}
function productName(p){return p[lang]||p.fr}
function renderProducts(){
 document.getElementById("products").innerHTML=products.map(p=>{const sz=opts(p);return `<article class="card"><div class="cardtop">${jar(p)}</div><div class="cardbody"><h3>${p.fr}</h3><div class="arabic">${p.ar}</div><div class="desc">${t(p.kg?"perKg":"perSize")}</div><div class="price">${p.kg?money(p.kg)+" / kg":money(p.f[0][1])+" / "+sl(p.f[0][0])}</div><div class="subprice">${sz.map(sl).join(" · ")}</div><div class="controls"><select id="size-${p.id}" aria-label="${t("select")}">${sz.map(v=>`<option value="${v}">${sl(v)}</option>`).join("")}</select><button class="add" onclick="add('${p.id}')">${t("add")}</button></div></div></article>`}).join("");
}
function add(id){let p=products.find(x=>x.id===id), size=document.getElementById("size-"+id).value;let existing=cart.find(x=>x.id===id&&x.size===size);if(existing)existing.qty++;else cart.push({id,size,qty:1});renderCart();}
function removeItem(i){cart.splice(i,1);renderCart()}
function linePrice(item){let p=products.find(x=>x.id===item.id);return unitPrice(p,item.size)*item.qty}
function renderCart(){
 let el=document.getElementById("cart"),count=cart.reduce((a,x)=>a+x.qty,0);document.getElementById("cartcount").textContent=count;
 if(!cart.length){el.innerHTML=`<div class="empty">${t("empty")}</div>`;document.getElementById("subtotal").textContent="0 DA";return}
 el.innerHTML=cart.map((x,i)=>{let p=products.find(y=>y.id===x.id),price=linePrice(x);let size=typeof x.size==="number"||/^\d+$/.test(x.size)?(Number(x.size)>=1000?Number(x.size)/1000+" kg":x.size+" g"):x.size;return `<div class="cartline"><div><strong>${productName(p)}</strong><br>${t("format")}: ${size} · ${t("qty")}: ${x.qty}<br>${price===null?t("askPrice"):money(price)}</div><button onclick="removeItem(${i})">${t("remove")}</button></div>`}).join("");
 let total=cart.reduce((a,x)=>a+(linePrice(x)||0),0);document.getElementById("subtotal").textContent=money(total)+(cart.some(x=>linePrice(x)===null)?" + produits à confirmer":"");
}
function setLang(l){lang=l;document.documentElement.lang=l;document.documentElement.dir=l==="ar"?"rtl":"ltr";document.querySelectorAll("[data-t]").forEach(el=>el.textContent=t(el.dataset.t));document.querySelectorAll(".lang button").forEach(b=>b.classList.toggle("active",b.dataset.lang===l));renderProducts();renderCart();}
document.querySelectorAll(".lang button").forEach(b=>b.addEventListener("click",()=>setLang(b.dataset.lang)));
document.getElementById("orderForm").addEventListener("submit",async e=>{
 e.preventDefault();if(!cart.length){alert(t("needCart"));return}
 const f=new FormData(e.target),total=cart.reduce((a,x)=>a+(linePrice(x)||0),0);
 let lines=cart.map(x=>{let p=products.find(y=>y.id===x.id);return `${p.fr} (${p.ar}) | ${x.size} | x${x.qty} | ${linePrice(x)===null?t("askPrice"):money(linePrice(x))}`}).join("\n");
 let summary=`DAR EL ASSAL - DEMANDE DE COMMANDE\nNom: ${f.get("name")}\nTéléphone: ${f.get("phone")}\nWilaya: ${f.get("wilaya")}\nCommune: ${f.get("commune")}\nAdresse: ${f.get("address")}\nProduits:\n${lines}\nTotal produits (hors livraison): ${money(total)}\nNotes: ${f.get("notes")||"-"}\nPaiement souhaité: à la livraison\nFrais de livraison: à confirmer selon la wilaya.`;
 let result=document.getElementById("result");result.hidden=false;result.textContent=t("orderCopied");
 try{await navigator.clipboard.writeText(summary)}catch(err){}
 if(WHATSAPP_NUMBER){window.open("https://wa.me/"+WHATSAPP_NUMBER+"?text="+encodeURIComponent(summary),"_blank")}
 else {let blob=new Blob([summary],{type:"text/plain;charset=utf-8"}),url=URL.createObjectURL(blob),a=document.createElement("a");a.href=url;a.download="demande-commande-DAR-EL-ASSAL.txt";a.click();URL.revokeObjectURL(url)}
});
const wilayaNames=["Adrar","Chlef","Laghouat","Oum El Bouaghi","Batna","Béjaïa","Biskra","Béchar","Blida","Bouira","Tamanrasset","Tébessa","Tlemcen","Tiaret","Tizi Ouzou","Alger","Djelfa","Jijel","Sétif","Saïda","Skikda","Sidi Bel Abbès","Annaba","Guelma","Constantine","Médéa","Mostaganem","M'Sila","Mascara","Ouargla","Oran","El Bayadh","Illizi","Bordj Bou Arréridj","Boumerdès","El Tarf","Tindouf","Tissemsilt","El Oued","Khenchela","Souk Ahras","Tipaza","Mila","Aïn Defla","Naâma","Aïn Témouchent","Ghardaïa","Relizane","Timimoun","Bordj Badji Mokhtar","Ouled Djellal","Béni Abbès","In Salah","In Guezzam","Touggourt","Djanet","El M'Ghair","El Meniaa","Aflou","Barika","Ksar Chellala","Messaad","Aïn Oussera","Bou Saâda","El Abiodh Sidi Cheikh","El Kantara","Bir El Ater","Kheneg"];
document.getElementById("wilayas").innerHTML=wilayaNames.map(x=>`<option value="${x}">`).join("");
renderProducts();renderCart();
</script>
</body></html>

