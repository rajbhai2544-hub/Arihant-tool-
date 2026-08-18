l<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Arihant Tool - Online Toy Store</title>

<style>
*{box-sizing:border-box}

body{
  margin:0;
  font-family:Arial,sans-serif;
  color:#222;
  background:
    radial-gradient(circle at top left,#fff3b0aa,transparent 35%),
    radial-gradient(circle at bottom right,#ffc1e3aa,transparent 35%),
    linear-gradient(135deg,#e0f7ff,#fff0f7,#fffbe6);
  background-attachment:fixed;
}

/* HEADER */
header{
  background:linear-gradient(135deg,#ff512f,#dd2476,#6a5cff);
  color:white;
  padding:20px 15px;
  text-align:center;
  box-shadow:0 4px 15px #777;
}

header h1{
  margin:0;
  font-size:30px;
}

header p{
  margin:6px 0 0;
}

/* SEARCH */
.search-box{
  max-width:700px;
  margin:20px auto;
  padding:0 15px;
}

#search{
  width:100%;
  padding:16px 20px;
  border:2px solid #ff512f;
  border-radius:35px;
  font-size:17px;
  outline:none;
  background:white;
  box-shadow:0 5px 18px #aaa;
  transition:.25s;
}

#search:focus{
  border-color:#6a5cff;
  box-shadow:0 5px 22px #888;
  transform:scale(1.01);
}

/* MAIN */
.container{
