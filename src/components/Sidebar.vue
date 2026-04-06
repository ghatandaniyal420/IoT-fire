<template>
  <div class="sidebar">
    
    <div class="logo">
      🔥 <span>SmartFire</span>
      <p>Warehouse System</p>
    </div>

    <ul class="menu">
      <li class="active">Overview</li>
      <li>Live Monitor</li>
      <li>History</li>
      <li>Event Log</li>
      <li>Settings</li>
    </ul>

  </div>
</template>

<style scoped>

.sidebar{
  width:230px;
  height:100vh;
  background:#0f1b2d;
  color:white;
  padding:20px;
  display:flex;
  flex-direction:column;
}

.logo{
  font-size:20px;
  font-weight:bold;
  margin-bottom:40px;
}

.logo span{
  margin-left:5px;
}

.logo p{
  font-size:12px;
  color:#9aa4b2;
}

.menu{
  list-style:none;
  padding:0;
}

.menu li{
  padding:12px;
  margin-bottom:10px;
  border-radius:10px;
  cursor:pointer;
}

.menu li:hover{
  background:#1e2a3f;
}

.active{
  background:#ff2c2c;
}

</style>