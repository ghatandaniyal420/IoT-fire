<template>

<div class="topbar">

  <div class="status">
    <span class="online">● ONLINE</span>
    <span class="update">Last update: 19:29:55</span>
  </div>

  <div class="user">
    Admin User
  </div>

</div>

</template>

<style scoped>

.topbar{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:15px 25px;
  background:white;
  border-bottom:1px solid #eee;
}

.online{
  color:#27c281;
  font-weight:bold;
  margin-right:15px;
}

.update{
  color:#777;
}

.user{
  font-weight:bold;
}

</style>