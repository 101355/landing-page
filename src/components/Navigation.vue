<template>
  <div class="main">
    <div class="mobile">
      <ul class="navi clearfix">
        <NavItem 
          v-for="item in navItems" 
          :key="item.id" 
          :item="item" 
          :isMobile="isMobile"
          @show-panel="openPanel"
          @cancel-hide="$emit('cancel-hide')"
          @schedule-hide="$emit('schedule-hide')"
        />
      </ul>
    </div>
  </div>
</template>

<script>
import NavItem from './NavItem.vue'

export default {
  name: 'Navigation',
  components: {
    NavItem
  },
  props: {
    navItems: Array,
    isMobile: Boolean
  },
  methods: {
    openPanel(content) {
      this.$emit('show-panel', content);
    }
  }
}
</script>

<style scoped>
.main {
  position: relative;
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.navi {
  display: flex;
  justify-content: center;
  gap: 20px;
  list-style: none;
}

@media (max-width: 768px) {
  .navi {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 6px;
  }
}
</style>