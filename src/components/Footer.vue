<template>
  <div class="footer" v-if="isMobile">
    <p>为了您的隐私安全，请勿与"国家反诈中心"APP同设备使用</p>
  </div>
</template>

<script>
export default {
  name: 'Footer',
  props: {
    isMobile: Boolean
  }
}
</script>

<style scoped>
.footer { 
  text-align: center; 
  padding: 10px; 
  font-size: 12px; 
  color: #aaa; 
  border-top: 1px solid rgba(255,255,255,.1); 
  width: 100%; 
}

@media (min-width: 769px) {
  .footer {
    display: none;
  }
}
</style>