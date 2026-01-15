<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Love Me 💖</title>
<style>
body{
  margin:0;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:#ffd6e8;
  font-family: Arial, sans-serif;
}
.card{
  background:white;
  padding:30px;
  border-radius:20px;
  text-align:center;
  box-shadow:0 10px 30px rgba(0,0,0,0.2);
}
button{
  padding:12px 25px;
  font-size:18px;
  border:none;
  border-radius:12px;
  margin:10px;
  cursor:pointer;
}
.yes{
  background:#ff4d6d;
  color:white;
}
.no{
  background:#adb5bd;
}
</style>
</head>
<body>

<div class="card">
  <h2>Do you love me? 💕</h2>
  <button class="yes" onclick="yesClick()">Yes</button>
  <button class="no" onclick="noClick()">No</button>
</div>

<script>
let messages = ["No 😐","Are you sure? 🤨","Think again 😏","Don't break my heart 💔"];
let i = 0;

function noClick(){
  let no = document.querySelector(".no");
  let yes = document.querySelector(".yes");
  no.innerText = messages[i % messages.length];
  i++;
  yes.style.fontSize = (parseFloat(getComputedStyle(yes).fontSize) * 1.4) + "px";
}

function yesClick(){
  document.body.innerHTML = "<h1 style='color:#ff4d6d'>💖 Knew you would say YES! 💖</h1>";
}
</script>

</body>
</html>
