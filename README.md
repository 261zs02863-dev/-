# -<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My First Web Page</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:linear-gradient(135deg,#4facfe,#00f2fe);
    color:white;
    text-align:center;
}

.container{
    padding:100px 20px;
}

button{
    padding:12px 24px;
    font-size:18px;
    border:none;
    border-radius:8px;
    cursor:pointer;
    background:white;
    color:#2196f3;
}

button:hover{
    background:#f0f0f0;
}
</style>
</head>
<body>

<div class="container">
    <h1>はじめてのWebページ</h1>
    <p>HTML・CSS・JavaScriptで作成しました。</p>
    <button onclick="showMessage()">クリック</button>
</div>

<script>
function showMessage(){
    alert("ボタンがクリックされました！");
}
</script>

</body>
</html>
