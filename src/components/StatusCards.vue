<template>

<div class="cards">

  <div class="card">
    <h4>Current Status</h4>
    <h2 class="green">NORMAL</h2>
  </div>

  <div class="card">
    <h4>Last Fire Detected</h4>
    <h2>None</h2>
  </div>

  <div class="card">
    <h4>Pump State</h4>
    <h2>IDLE</h2>
  </div>

  <div class="card">
    <h4>Water Level</h4>
    <h2>45.3 cm</h2>
  </div>

</div>

</template>

<style scoped>

.cards{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
  margin-bottom:25px;
}

.card{
  background:white;
  padding:20px;
  border-radius:12px;
  box-shadow:0 2px 5px rgba(0,0,0,0.05);
}

.card h4{
  color:#777;
  font-size:14px;
}

.card h2{
  margin-top:10px;
}

.green{
  color:#27c281;
}

</style>