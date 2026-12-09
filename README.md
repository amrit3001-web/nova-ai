
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>NOVA AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090711;color:white;font-family:Arial,sans-serif}
header{
 height:65px;background:#100d1b;border-bottom:1px solid #302440;
 display:flex;align-items:center;justify-content:space-between;
 padding:0 14px;position:sticky;top:0;z-index:5
}
.logo{font-size:22px;font-weight:bold;color:#c084fc}
.header-btn{background:#251b35;color:white;border:1px solid #49345e;padding:11px 13px;border-radius:10px;font-size:14px}
.layout{height:calc(100dvh - 65px);display:flex}
main{flex:1;max-width:850px;width:100%;margin:auto;padding:18px;display:flex;flex-direction:column;min-width:0}
#welcome{text-align:center;margin:auto}
#welcome .star{font-size:55px;color:#c084fc}
#welcome h1{font-size:30px;margin:10px}
.sub{color:#a99ab9;font-size:14px}
#messages{flex:1;overflow-y:auto;padding-bottom:15px}
.msg{padding:13px 15px;margin:12px 0;border-radius:14px;white-space:pre-wrap;line-height:1.5;overflow-wrap:anywhere}
.user{background:#302044;margin-left:25px}
.bot{background:#171224;margin-right:25px}
.chatbox{background:#171224;border:1px solid #49345e;border-radius:16px;padding:12px}
textarea{width:100%;background:transparent;color:white;border:0;outline:none;resize:none;font-size:16px;min-height:55px}
.actions{display:flex;justify-content:space-between;align-items:center}
.actions button{border:0;border-radius:10px;padding:11px;background:#292039;color:white}
#send{background:#9333ea;font-weight:bold}
#shade{display:none;position:fixed;inset:65px 0 0;background:#0009;z-index:7}
#sidebar{
 display:none;position:fixed;z-index:8;top:65px;bottom:0;left:0;
 width:min(300px,85vw);background:#100d1b;
 border-right:1px solid #49345e;padding:15px;overflow-y:auto
}
#sidebar.open{display:block}
#shade.open{display:block}
.sidehead{display:flex;justify-content:space-between;align-items:center;margin-bottom:15px}
.new{width:100%;background:#8738d1!important;color:white!important;margin-bottom:18px}
.chatrow{display:flex;gap:6px;margin:8px 0}
.chatrow button{border:0;border-radius:9px;padding:11px;background:#211a31;color:white}
.chatname{flex:1;text-align:left;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.chatname.active{background:#49305f}
.delete{color:#ff9b9b!important}
#historyEmpty{color:#9589a5;font-size:13px;padding:10px}
footer{text-align:center;color:#776d85;font-size:11px;padding:10px}
</style>
</head>
<body>

<header>
 <div class="logo">✦ NOVA AI</div>
 <button class="header-btn" onclick="toggleHistory()">☰ History</button>
</header>

<div id="shade" onclick="toggleHistory()"></div>

<aside id="sidebar">
 <div class="sidehead">
  <b>Chat History</b>
  <button onclick="toggleHistory()">✕</button>
 </div>
 <button class="new" onclick="newChat()">＋ New Chat</button>
 <div id="history"></div>
</aside>

<div class="layout">
<main>
 <section id="welcome">
  <div class="star">✦</div>
  <h1>Welcome to NOVA AI</h1>
  <p class="sub">Your Personal AI Assistant</p>
  <p class="sub">Ask anything. Explore everything.</p>
 </section>

 <div id="messages"></div>

 <section class="chatbox">
  <textarea id="input" placeholder="Ask NOVA anything..."></textarea>
  <div class="actions">
   <button onclick="newChat()">＋ New</button>
   <button id="send" onclick="sendMessage()">➤ Send</button>
  </div>
 </section>
 <footer>✦ NOVA AI · Your Personal AI Assistant</footer>
</main>
</div>

<script>
let chats=[];
try{
 chats=JSON.parse(localStorage.getItem("nova_chats")||"[]");
 if(!Array.isArray(chats))chats=[];
}catch(e){chats=[]}

let current=null;

function save(){
 try{localStorage.setItem("nova_chats",JSON.stringify(chats))}
 catch(e){alert("Storage full. Please delete some old chats.")}
 renderHistory();
}

function toggleHistory(){
 document.getElementById("sidebar").classList.toggle("open");
 document.getElementById("shade").classList.toggle("open");
}

function closeHistory(){
 document.getElementById("sidebar").classList.remove("open");
 document.getElementById("shade").classList.remove("open");
}

function newChat(){
 current=null;
 renderMessages();
 renderHistory();
 closeHistory();
 document.getElementById("input").focus();
}

function renderHistory(){
 const box=document.getElementById("history");
 box.innerHTML="";
 if(chats.length===0){
  box.innerHTML='<div id="historyEmpty">Your previous chats will appear here.</div>';
  return;
 }
 chats.slice().reverse().forEach(chat=>{
  const row=document.createElement("div");
  row.className="chatrow";
  const name=document.createElement("button");
  name.className="chatname"+(chat.id===current?" active":"");
  name.textContent=chat.title||"New Chat";
  name.onclick=()=>selectChat(chat.id);
  const del=document.createElement("button");
  del.className="delete";
  del.textContent="×";
  del.onclick=()=>deleteChat(chat.id);
  row.append(name,del);
  box.appendChild(row);
 });
}

function selectChat(id){
 current=id;
 renderMessages();
 renderHistory();
 closeHistory();
}

function deleteChat(id){
 if(!confirm("Delete this chat?"))return;
 chats=chats.filter(c=>c.id!==id);
 if(current===id)current=null;
 save();
 renderMessages();
}

function renderMessages(){
 const box=document.getElementById("messages");
 const welcome=document.getElementById("welcome");
 box.innerHTML="";
 const chat=chats.find(c=>c.id===current);
 welcome.style.display=chat&&chat.messages.length?"none":"block";
 if(!chat)return;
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

 if(!current){
  current=Date.now().toString();
  chats.push({id:current,title:text.slice(0,30),messages:[]});
 }

 const chat=chats.find(c=>c.id===current);
 chat.messages.push({role:"user",text:text});
 if(chat.messages.length===1)chat.title=text.slice(0,30);

 chat.messages.push({
  role:"bot",
  text:"Hello! I am NOVA AI. My real AI connection is still being developed. This is a preview response."
 });

 input.value="";
 save();
 renderMessages();
}

document.getElementById("input").addEventListener("keydown",function(e){
 if(e.key==="Enter"&&!e.shiftKey){
  e.preventDefault();
  sendMessage();
 }
});

renderHistory();
renderMessages();
</script>
</body>
</html>
