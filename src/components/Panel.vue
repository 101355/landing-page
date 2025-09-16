<template>
  <!-- Desktop Panel -->
  <div 
    v-if="!isMobile && showPanel" 
    class="bottom-panel show"
    @mouseenter="$emit('cancel-hide')"
    @mouseleave="$emit('schedule-hide')"
  >
    <div class="inner">
      <ul class="ulList">
        <li v-for="(item, index) in currentPanelContent" :key="index">
          <span class="ms" :style="{ backgroundColor: item.typeColor || '#ff3366' }">{{ item.type }}</span>
          <img src="https://dronp55n0wpu3.cloudfront.net/dfg.png" alt=""/>
          <span class="url">{{ item.text }}</span>
          <a :href="item.url" target="_blank">{{ item.buttonText }}</a>
        </li>
      </ul>
    </div>
  </div>

  <!-- Mobile Panel -->
  <div v-else-if="isMobile && showPanel" class="mobile-panel show" @click.self="close">
    <div class="close-btn" @click="close">×</div>
    <div class="panel-title">Panel Title</div>
    <div class="mobile-content">
      <ul class="ulList">
        <li v-for="(item, index) in currentPanelContent" :key="index">
          <span class="ms" :style="{ backgroundColor: item.typeColor || '#ff3366' }">{{ item.type }}</span>
          <img src="https://dronp55n0wpu3.cloudfront.net/dfg.png" alt=""/>
          <span class="url">{{ item.text }}</span>
          <a :href="item.url" target="_blank">{{ item.buttonText }}</a>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Panel',
  props: {
    isMobile: Boolean,
    currentPanelContent: Array,
    showPanel: Boolean
  },
  methods: {
    close() {
      this.$emit('close-panel');
    }
  }
}
</script>

<style scoped>
.bottom-panel {
  position: absolute;
  bottom: 100px;
  left: 50%;
  transform: translateX(-50%) scale(0.95);
  opacity: 0;
  transition: all 0.3s ease;
  z-index: 20;
  width: 90%;
  max-width: 800px;
}

.bottom-panel.show {
  transform: translateX(-50%) scale(1);
  opacity: 1;
}

.bottom-panel .inner {
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0,0,0,.35);
  max-height: 42vh;
  overflow: auto;
  padding: 15px;
  background: rgba(0, 0, 0, 0.8);
}

.mobile-panel {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) scale(0.9);
  opacity: 0;
  transition: all 0.3s ease;
  width: 90%;
  max-width: 600px;
  z-index: 30;
  background: rgba(0, 0, 0, 0.9);
  border-radius: 10px;
  padding: 20px;
}

.mobile-panel.show {
  transform: translate(-50%, -50%) scale(1);
  opacity: 1;
}

.mobile-panel .close-btn {
  position: absolute;
  top: 15px;
  right: 15px;
  background: #ffcc00;
  color: #1e3c72;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  cursor: pointer;
}

.mobile-panel .panel-title {
  text-align: center;
  margin-bottom: 15px;
  font-size: 18px;
  color: #ffcc00;
}

.ulList { 
  list-style: none; 
}
.ulList li { 
  display: flex; 
  align-items: center; 
  padding: 10px 5px; 
  border-bottom: 1px solid rgba(255,255,255,.1); 
}
.ulList li:last-child { 
  border-bottom: none; 
}
.ms { 
  padding: 2px 8px; 
  border-radius: 10px; 
  font-size: 12px; 
  margin-right: 8px; 
  white-space: nowrap; 
  animation: pulse 2s infinite; 
}
.ulList img { 
  width: 20px; 
  height: 20px; 
  margin-right: 8px; 
}
.url { 
  flex-grow: 1; 
  font-size: 14px; 
  white-space: nowrap; 
  overflow: hidden; 
  text-overflow: ellipsis; 
}
.ulList a { 
  background-color: #ffcc00; 
  color: #1e3c72; 
  padding: 5px 10px; 
  border-radius: 5px; 
  text-decoration: none; 
  font-size: 12px; 
  font-weight: bold; 
  white-space: nowrap; 
  transition: all .2s ease; 
}
.ulList a:hover { 
  background-color: #ffdd55; 
  transform: scale(1.05); 
}

@media (max-width: 768px) {
  .mobile-panel .ulList li {
    flex-wrap: wrap;
    justify-content: space-between;
  }
  
  .mobile-panel .ms {
    margin-bottom: 5px;
  }
}
</style>