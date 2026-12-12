
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d18">
<title>CIPHER</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#080d18;color:#eaf3ff;
 font-family:Arial,sans-serif;
}
header{
 padding:22px;background:#101a2b;
 border-bottom:1px solid #263b56;
}
.logo{font-size:27px;font-weight:bold;letter-spacing:6px;color:#5ccaff}
.sub{font-size:10px;color:#7894ad;letter-spacing:3px}
main{padding:20px;max-width:600px;margin:auto}
.card{
 background:#111d30;border:1px solid #263d59;
 border-radius:14px;padding:17px;margin:12px 0;
}
input{
 width:100%;padding:14px;background:#080f1c;
 border:1px solid #34506c;color:white;
 border-radius:9px;margin:8px 0;
}
button{
 background:#168bc4;color:white;border:0;
 padding:13px;border-radius:9px;width:100%;
 font-weight:bold;margin-top:8px;
}
nav{
 position:fixed;bottom:0;left:0;right:0;
 display:flex;background:#101a2b;
 border-top:1px solid #263b56;
}
nav button{background:none;color:#9bb5ce;margin:0;border-radius:0}
nav button:focus{color:#5ccaff}
.page{display:none}
.page.active{display:block}
.person{
 padding:16px;border-bottom:1px solid #263b56;
 display:flex;justify-content:space-between;
 cursor:pointer;
}
small{color:#7794b0}
#messages{
 height:48vh;overflow-y:auto;
 display:flex;flex-direction:column;gap:10px;
}
.msg{
 background:#1b2c43;padding:12px;
 border-radius:12px;max-width:80%;align-self:flex-start;
}
.mine{background:#087eb5;align-self:flex-end}
</style>
</head>
<body>
<header>
 <div class="logo">CIPHER</div>
 <div class="sub">PRIVATE COMMUNICATION SYSTEM</div>
</header>

<main>
<section id="login" class="page active">
 <div style="text-align:center;margin-top:70px">
 <h1>ACCESS SYSTEM</h1>
 <small>AUTHORIZED USERS ONLY</small>
 </div>
 <div class="card">
 <input id="username" placeholder="ユーザー名">
 <button onclick="login()">LOGIN</button>
 </div>
</section>

<section id="home" class="page">
 <h2>COMMUNICATION</h2>
 <div class="card">
 <small>STATUS</small>
 <h3 style="color:#54dca7">SYSTEM ONLINE</h3>
 </div>
 <h3>FRIENDS</h3>
 <div id="friends"></div>
 <div class="card">
 <input id="friendName" placeholder="友達の名前">
 <button onclick="addFriend()">友達を追加</button>
 </div>
</section>

<section id="chat" class="page">
 <button onclick="show('home')">← 戻る</button>
 <h2 id="chatTitle">TALK</h2>
 <div id="messages"></div>
 <input id="messageInput" placeholder="メッセージを入力">
 <button onclick="sendMessage()">送信</button>
</section>

<section id="profile" class="page">
 <h2>MY PROFILE</h2>
 <div class="card">
 <h3 id="profileName"></h3>
 <small>CIPHER MEMBER</small>
 </div>
 <button onclick="show('home')">ホームに戻る</button>
 <button onclick="logout()">ログアウト</button>
</section>
</main>

<nav id="nav" style="display:none">
 <button onclick="show('home')">HOME</button>
 <button onclick="show('profile')">PROFILE</button>
</nav>

<script>
let currentUser="";
let selected="";
let friends=[];
let chats={};

function login(){
 const name=document.getElementById("username").value.trim();
 if(!name)return alert("名前を入力してください");
 currentUser=name;
 document.getElementById("profileName").textContent=name;
 document.getElementById("nav").style.display="flex";
 show("home");
 renderFriends();
}
function show(id){
 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
 document.getElementById(id).classList.add("active");
}
function addFriend(){
 const name=document.getElementById("friendName").value.trim();
 if(!name)return;
 if(name===currentUser)return alert("自分は追加できません");
 if(friends.includes(name))return;
 friends.push(name);
 chats[name]=[];
 document.getElementById("friendName").value="";
 renderFriends();
}
function renderFriends(){
 document.getElementById("friends").innerHTML="";
 friends.forEach(name=>{
  const div=document.createElement("div");
  div.className="person";
  const label=document.createElement("span");
  label.textContent="●  "+name;
  const status=document.createElement("small");
  status.textContent="OPEN";
  div.append(label,status);
  div.onclick=()=>openChat(name);
  document.getElementById("friends").appendChild(div);
 });
}
function openChat(name){
 selected=name;
 document.getElementById("chatTitle").textContent=name;
 renderMessages();
 show("chat");
}
function sendMessage(){
 const input=document.getElementById("messageInput");
 const value=input.value.trim();
 if(!value)return;
 chats[selected].push({text:value,mine:true});
 input.value="";
 renderMessages();
}
function renderMessages(){
 const area=document.getElementById("messages");
 area.innerHTML="";
 (chats[selected]||[]).forEach(m=>{
  const div=document.createElement("div");
  div.className="msg"+(m.mine?" mine":"");
  div.textContent=m.text;
  area.appendChild(div);
 });
 area.scrollTop=area.scrollHeight;
}
function logout(){
 currentUser="";
 document.getElementById("nav").style.display="none";
 show("login");
}
</script>
</body>
</html>
