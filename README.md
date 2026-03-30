<!DOCTYPE html><html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Multi Chat</title><style>
body {
font-family: Arial, sans-serif;
margin:0;
padding:0;
background:#0f172a;
color:white;
}

header{
padding:15px;
background:#020617;
text-align:center;
font-size:24px;
font-weight:bold;
}

.container{
display:flex;
height:100vh;
}

.sidebar{
width:220px;
background:#020617;
padding:10px;
border-right:1px solid #1e293b;
}

.sidebar button{
width:100%;
padding:12px;
margin-bottom:10px;
background:#1e293b;
border:none;
color:white;
cursor:pointer;
border-radius:8px;
}

.sidebar button:hover{
background:#334155;
}

.chat{
flex:1;
display:flex;
flex-direction:column;
}

.messages{
flex:1;
padding:20px;
overflow-y:auto;
}

.input-box{
display:flex;
padding:15px;
background:#020617;
border-top:1px solid #1e293b;
}

input{
flex:1;
padding:12px;
border-radius:10px;
border:none;
margin-right:10px;
}

button.send{
padding:12px 20px;
border:none;
border-radius:10px;
background:#3b82f6;
color:white;
cursor:pointer;
}

.message{
margin-bottom:15px;
padding:10px;
background:#1e293b;
border-radius:10px;
}

.user{
background:#2563eb;
}

.ai{
background:#1e293b;
}

</style></head>
<body><header>🤖 AI Multi Chat</header><div class="container"><div class="sidebar">
<button onclick="setAI('chatgpt')">ChatGPT</button>
<button onclick="setAI('gemini')">Gemini</button>
<button onclick="setAI('deepseek')">DeepSeek</button>
<button onclick="setAI('openchat')">OpenChat</button>
</div><div class="chat">
<div class="messages" id="messages"></div><div class="input-box">
<input type="text" id="input" placeholder="Напишите сообщение...">
<button class="send" onclick="sendMessage()">Отправить</button>
</div>
</div></div><script>
let currentAI = 'chatgpt';

function setAI(ai){
currentAI = ai;
addMessage('system','Вы выбрали: '+ai);
}

function addMessage(type,text){
const messages = document.getElementById('messages');
const div = document.createElement('div');

div.className = 'message ' + (type === 'user' ? 'user':'ai');
div.innerText = text;

messages.appendChild(div);
messages.scrollTop = messages.scrollHeight;
}

async function sendMessage(){
const input = document.getElementById('input');
const text = input.value;

if(!text) return;

addMessage('user',text);
input.value = '';

let response = "";

if(currentAI === 'chatgpt'){
response = await fakeAI("ChatGPT",text);
}

if(currentAI === 'gemini'){
response = await fakeAI("Gemini",text);
}

if(currentAI === 'deepseek'){
response = await fakeAI("DeepSeek",text);
}

if(currentAI === 'openchat'){
response = await fakeAI("OpenChat",text);
}

addMessage('ai',response);
}

async function fakeAI(name,text){
return name + " ответ: " + text;
}

</script></body>
</html>
