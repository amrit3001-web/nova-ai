
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>NOVA AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090711;color:white;font-family:Arial}
header{height:65px;background:#100d1b;border-bottom:1px solid #302440;display:flex;align-items:center;justify-content:space-between;padding:0 16px}
.logo{font-size:23px;color:#c084fc;font-weight:bold}
button{cursor:pointer;border:0;border-radius:10px;padding:11px;background:#292039;color:white}
.layout{display:flex;height:calc(100vh - 65px)}
aside{width:220px;background:#100d1b;padding:12px;border-right:1px solid #302440;overflow:auto}
.new{width:100%;background:#8738d1;margin-bottom:15px}
.chatitem{display:flex;justify-content:space-between;gap:5px;margin:7px 0}
.chatitem button:first-child{flex:1;text-align:left;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.active{background:#49305f}
main{flex:1;max-width:850px;margin:auto;padding:18px;display:flex;flex-direction:column;min-width:0}
#messages{flex:1;overflow:auto;padding-bottom:15px}
.msg{padding:13px;margin:12px 0;border-radius:13px;white-space:pre-wrap;line-height:1.5}
.user{background:#302044;margin-left:25px}
.bot{background:#171224;margin-right:25px}
.welcome{text-align:center;margin:auto}
.welcome h1{font-size:30px}
.purple{color:#c084fc}
.chatbox{background:#171224;border:1px solid #49345e;border-radius:15px;padding:10px}
textarea{width:100%;background:transparent;border:0;outline:0;color:white;resize:none;font-size:16px;min-height:55px}
.actions{display:flex;justify-content:space-between}
#send{background:#9333ea}
small{color:#a69ab9}
@media(max-width:550px){
 aside{width:145px;padding:8px}
 main{padding:10px}
 .logo{font-size:19px}
}
</style>
</head>
<body>
<header>
<div class="logo">✦ NOVA AI</div>
<button onclick="toggleHistory()">☰ History</button>
</header>
<div class="layout">
<aside id="sidebar">
<button class="new" onclick="newChat()">＋ New Chat</button>
<small>YOUR CHATS</small>
<div id="history"></div>
</aside>
<main>
<div id="messages"></div>
<div class="chatbox">
<textarea id="input" placeholder="Ask NOVA anything..."></textarea>
<div class="actions">
<button onclick="newChat()">＋ New</button>
<button id="send" onclick="sendMessage()">➤ Send</button>
</div>
</div>
</main>
</div>
<script>
let chats=JSON.parse(localStorage.getItem("nova_chats")||"[]");
let current=null;

function save(){
 localStorage.setItem("nova_chats",JSON.stringify(chats));
 renderHistory();
}
function newChat(){
 current=Date.now().toString();
 chats.unshift({id:current,title:"New Chat",messages:[]});
 save();
 renderMessages();
}
function selectChat(id){
 current=id;
 renderMessages();
 renderHistory();
}
function deleteChat(id){
 chats=chats.filter(c=>c.id!==id);
 if(current===id)current=null;
 save();
 renderMessages();
}
function renderHistory(){
 const h=document.getElementById("history");
 h.innerHTML="";
 chats.forEach(c=>{
  const div=document.createElement("div");
  div.className="chatitem";
  const b=document.createElement("button");
  b.textContent=c.title;
  if(c.id===current)b.classList.add("active");
  b.onclick=()=>selectChat(c.id);
  const d=document.createElement("button");
  d.textContent="×";
  d.onclick=()=>deleteChat(c.id);
  div.append(b,d);
  h.appendChild(div);
 });
}
function renderMessages(){
 const box=document.getElementById("messages");
 box.innerHTML="";
 const chat=chats.find(c=>c.id===current);
 if(!chat){
  box.innerHTML='<div class="welcome"><div class="purple" style="font-size:48px">✦</div><h1>Welcome to NOVA AI</h1><p><small>Your Personal AI Assistant</small></p></div>';
  return;
 }
 chat.messages.forEach(m=>{
  const div=document.createElement("div");
  div.className="msg "+m.role;
  div.textContent=m.text;
  box.appendChild(div);
 });
 box.scrollTop=box.scrollHeight;
}
function sendMessage(){
 const input=document.getElementById("input");
 const text=input.value.trim();
 if(!text)return;
 if(!current)newChat();
 const chat=chats.find(c=>c.id===current);
 chat.messages.push({role:"user",text});
 if(chat.messages.length===1)chat.title=text.slice(0,25);
 chat.messages.push({role:"bot",text:"I am NOVA AI. My real AI connection is being set up. Please wait for the next update!"});
 input.value="";
 save();
 renderMessages();
}
function toggleHistory(){
 const s=document.getElementById("sidebar");
 s.style.display=s.style.display==="none"?"block":"none";
}
renderHistory();
renderMessages();
</script>
</body>
</html>
