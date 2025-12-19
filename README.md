<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hatıra Odası</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}

body{
  background:radial-gradient(circle at top, #0a1a3a, #020814);
  color:#fff;
  font-family:Arial, sans-serif;
  height:100vh;
  overflow:hidden;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
}

/* Edit butonu */
button{
  position:absolute;
  top:20px;
  padding:6px 16px;
  border:none;
  border-radius:20px;
  cursor:pointer;
  background:#4fd1ff;
  color:#000;
  z-index:10;
}

/* Noktalar */
.room{
  display:grid;
  grid-template-columns:repeat(6, 1fr);
  gap:20px;
  z-index:2;
}

.dot{
  width:16px;
  height:16px;
  background:#ff5fd2;
  border-radius:50%;
  cursor:pointer;
  transition:transform .3s, box-shadow .3s;
}

.dot:hover{
  transform:scale(1.5);
  box-shadow:0 0 15px #ff5fd2;
}

/* Mesaj */
.message{
  position:absolute;
  bottom:15%;
  max-width:80%;
  text-align:center;
  background:rgba(0,0,0,.5);
  padding:16px 22px;
  border-radius:18px;
  font-size:18px;
  z-index:3;
}

/* Kalpler */
.heart{
  position:absolute;
  color:#ff6bdc;
  font-size:18px;
  animation:float 7s linear infinite;
  opacity:.7;
}

@keyframes float{
  from{transform:translateY(100vh) scale(1);opacity:1}
  to{transform:translateY(-10vh) scale(1.6);opacity:0}
}
</style>
</head>

<body>

<button onclick="toggleEdit()" id="btn">✏️ Düzenle</button>

<div class="room" id="room"></div>

<div class="message editable" id="msg">
Bir noktaya dokun.
</div>

<script>
let edit=false;

const memories=[
  "Seni ilk fark ettiğim an.",
  "Gülüşünün içimi ısıtması.",
  "Sesini duyunca her şeyin durması.",
  "Beni ben yapan his.",
  "Sana ait olan kalbim.",
  "Zamanın seninle anlam kazanması.",
  "Birlikte susabilmek.",
  "Adını içimden söylemem.",
  "Seni seçtiğim her an.",
  "Vazgeçmemeyi öğrenişim.",
  "Gözlerinde kayboluşum.",
  "En sakin halim.",
  "Kalbimin evi.",
  "Sen diye başlayan düşünceler.",
  "Hep sen.",
  "Bir mesajın yetmesi.",
  "Yanımdaymışsın gibi.",
  "Sessiz mutluluk.",
  "Kalbimin ritmi.",
  "Sana dair her şey.",
  "En güzel alışkanlığım.",
  "İyi ki dedirten.",
  "Yolumu aydınlatan.",
  "Birlik hissi.",
  "Kalpten gelen.",
  "Sana varan her yol.",
  "Gecenin en güzel düşüncesi.",
  "Sabahın ilk aklıma geleni.",
  "Beni tamamlayan.",
  "Benim hikâyem."
];

// 30 nokta oluştur
const room=document.getElementById("room");
for(let i=0;i<30;i++){
  const d=document.createElement("div");
  d.className="dot";
  d.onclick=()=>show(i);
  room.appendChild(d);
}

function show(i){
  const m=document.getElementById("msg");
  m.innerText=memories[i] || "Bu anı henüz yazılmadı.";
}

function toggleEdit(){
  edit=!edit;
  const m=document.getElementById("msg");
  m.contentEditable=edit;
  document.getElementById("btn").innerText= edit ? "✅ Bitir" : "✏️ Düzenle";
}

// Kalp animasyonu
setInterval(()=>{
  const h=document.createElement("div");
  h.className="heart";
  h.innerText="❤";
  h.style.left=Math.random()*100+"vw";
  h.style.fontSize=(Math.random()*14+14)+"px";
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),7000);
},300);
</script>

</body>
</html>
