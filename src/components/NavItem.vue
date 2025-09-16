<template>
  <li :class="['li0' + item.id, { 'has-dropdown': item.items }]">
    <a 
      :href="item.link" 
      @click.prevent="handleClick"
      @mouseenter="handleMouseEnter"
      @mouseleave="handleMouseLeave"
    >
      <span class="img"><i :class="'fa-solid ' + item.icon"></i></span>
      <span class="txt">
        <span>{{ item.title }}</span>
        {{ item.subtitle }}
      </span>
    </a>
  </li>
</template>

<script>
export default {
  name: 'NavItem',
  props: {
    item: Object,
    isMobile: Boolean
  },
//   methods: {
//     handleClick() {
//       if (this.item.items && this.isMobile) {
//         this.$emit('show-panel', this.item.items);
//       } else if (!this.item.items || this.item.link !== '#') {
//         window.open(this.item.link, '_blank');
//       }
//     },
//     handleMouseEnter() {
//       if (!this.isMobile && this.item.items) {
//         this.$emit('show-panel', this.item.items);
//       }
//     },
//     handleMouseLeave() {
//       if (!this.isMobile && this.item.items) {
//         // The parent component will handle hiding the panel
//       }
//     }
//   }

methods: {
  handleMouseEnter() {
    if (!this.isMobile && this.item.items) {
      this.$emit('show-panel', this.item.items);
      this.$emit('cancel-hide'); // cancel any hide timeout
    }
  },
  handleMouseLeave() {
    if (!this.isMobile && this.item.items) {
      this.$emit('schedule-hide'); // schedule panel to hide
    }
  },
  handleClick() {
    if (this.isMobile && this.item.items) {
      this.$emit('show-panel', this.item.items);
    } else if (!this.item.items || this.item.link !== '#') {
      window.open(this.item.link, '_blank');
    }
  }
}

}
</script>

<style scoped>
.navi > li { 
  position: relative; 
  width: 220px; 
}
.navi > li > a {
  display: flex;
  justify-content: center; 
  align-items: center; 
  text-decoration: none; 
  color: #fff;
  padding: 20px 15px; 
  border-radius: 10px; 
  box-shadow: 0 4px 15px rgba(0,0,0,.3);
  transition: all .3s ease; 
  position: relative; 
  z-index: 10;
}
.navi > li > a:hover { 
  transform: translateY(-10px); 
  box-shadow: 0 10px 20px rgba(0,0,0,.4);
}

.img { 
  font-size: 40px; 
  margin-right: 10px; 
  color: #fff; 
}
.txt { 
  text-align: center; 
  line-height: 1; 
}
.txt span:first-child { 
  display: block; 
  font-size: 18px; 
  font-weight: bold; 
  margin-bottom: 5px; 
}

.li01 { background: linear-gradient(to bottom, #1e3c72 0%, #2a5298 100%); }
.li02 { background: linear-gradient(to bottom, #267871 0%, #136a8a 100%); }
.li03 { background: linear-gradient(to bottom, #93291e 0%, #ed213a 100%); }
.li04 { background: linear-gradient(to bottom, #654ea3 0%, #eaafc8 100%); }

@media (max-width: 768px) {
  .li01, .li02, .li03, .li04 {
    border: 1px solid #38393b;
  }
  
  .navi > li { 
    width: 100%; 
    margin-bottom: 0; 
  }
  .navi > li > a { 
    min-height: 60px; 
    justify-content: center; 
  }
  .img { 
    font-size: 25px; 
    margin-bottom: 10px; 
  }
  
  .navi > li > a:hover { 
    transform: none; 
    box-shadow: 0 4px 15px rgba(0,0,0,.3); 
  }
}
</style>