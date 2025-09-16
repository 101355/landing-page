<template>
  <div class="header">
    <h1>永利集团</h1>
    <h2>延续经典 缔造奢华</h2>
  </div>
</template>

<script>
export default {
  name: 'Header'
}
</script>

<style scoped>
.header { 
  text-align: center; 
  margin-bottom: 30px; 
  width: 100%; 
}
.header h1 { 
  font-size: 36px; 
  font-weight: bold; 
  margin-bottom: 5px; 
  color: #ffcc00; 
  text-shadow: 0 0 10px rgba(255, 204, 0, 0.5); 
}
.header h2 { 
  font-size: 20px; 
  font-weight: normal; 
  margin-bottom: 20px; 
  letter-spacing: 5px; 
}

@media (max-width: 768px) {
  .header h1 { font-size: 28px; }
  .header h2 { font-size: 16px; letter-spacing: 3px; }
}
</style>