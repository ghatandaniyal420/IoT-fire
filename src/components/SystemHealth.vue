<template>

<div class="health">

<h3>System Health</h3>

<ul>

<li>
Device Status
<span class="green">Online</span>
</li>

<li>
Uptime
<span>12d 4h</span>
</li>

<li>
Signal Strength
<span>Good</span>
</li>

</ul>

</div>

</template>

<style scoped>

.health{
  background:white;
  padding:20px;
  border-radius:12px;
}

ul{
  padding:0;
  list-style:none;
}

li{
  display:flex;
  justify-content:space-between;
  padding:10px 0;
  border-bottom:1px solid #eee;
}

.green{
  color:#27c281;
}

</style>