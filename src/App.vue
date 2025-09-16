<template>
  <div id="app">
    <Header />
    <!-- <Navigation :navItems="navItems" /> -->
    <Navigation 
      :navItems="navItems" 
      :isMobile="isMobile"
      @show-panel="openPanel"
      @cancel-hide="cancelHide"
      @schedule-hide="scheduleHide"
    />
    <Footer />
    <Panel 
      :isMobile="isMobile" 
      :currentPanelContent="currentPanelContent" 
      :showPanel="showPanel"
      @close-panel="closePanel"
    />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import Navigation from './components/Navigation.vue'
import Footer from './components/Footer.vue'
import Panel from './components/Panel.vue'

export default {
  name: 'App',
  components: { Header, Navigation, Footer, Panel },
  data() {
    return {
      isMobile: window.innerWidth <= 768,
      showPanel: false,
      currentPanelContent: null,
      navItems: [
        {
          id: 1,
          icon: 'fa-house-chimney-window',
          title: '进入官网',
          subtitle: 'ENTER INDEX',
          link: '#',
          items: [
            { type: '检测中', text: '强烈推荐APP下載', url: 'https://84xz.app', buttonText: '下載APP' },
            { type: '检测中', text: '易记官网84.gd', url: 'https://84xz.app', buttonText: '下載APP' },
            { type: '检测中', text: '易记官网84.je', url: 'https://84xz.app', buttonText: '下載APP' },
            { type: '检测中', text: '易记域名84.mw', url: 'https://84xz.app', buttonText: '立即游载' },
            { type: '检测中', text: '易记域名84.ec', url: 'https://84xz.app', buttonText: '立即游载' },
            { type: '检测中', text: '易记域名84.sc', url: 'https://84xz.app', buttonText: '立即游载' }
          ]
        },
        { id: 2, icon: 'fa-mobile-screen-button', title: 'APP下载', subtitle: 'APP DOWNLOAD', link: 'https://84xz.app', items: null },
        { id: 3, icon: 'fa-window-restore', title: '专用浏览器', subtitle: 'Dedicated browser', link: '#', items: [
            { type: '浏览器', text: '寰宇浏览器', url: 'https://www.ub66.com/', buttonText: '点击下载' },
            { type: '浏览器', text: '寰宇浏览器', url: 'https://www.ub66.com/', buttonText: '点击下载' }
          ]
        },
        { id: 4, icon: 'fa-headset', title: '在线客服', subtitle: 'ONLINE SERVICE', link: 'https://www.84kf.cc', items: null }
      ]
    }
  },
  methods: {
    handleResize() {
      this.isMobile = window.innerWidth <= 768;
    },
    openPanel(content) {
      if (content) {
        this.currentPanelContent = content;
        this.showPanel = true;
      } else {
        this.showPanel = false;
        this.currentPanelContent = null;
      }
    },
    closePanel() {
      this.showPanel = false;
      this.currentPanelContent = null;
    },
    cancelHide() {
      if (this.hideTimeout) {
        clearTimeout(this.hideTimeout);
        this.hideTimeout = null;
      }
    },
    scheduleHide() {
      this.hideTimeout = setTimeout(() => {
        this.closePanel();
      }, 300); // small delay for smoother hover
    }
  },
  mounted() {
    window.addEventListener('resize', this.handleResize);

    // Simulate detection status changes
    setInterval(() => {
      const statuses = ['检测中', '安全', '危险', '警告'];
      const colors = ['#ff3366', '#33cc33', '#ff3366', '#ff9900'];

      this.navItems.forEach(item => {
        if (item.items) {
          item.items.forEach(subItem => {
            if (Math.random() > 0.7) {
              const i = Math.floor(Math.random() * statuses.length);
              subItem.type = statuses[i];
              subItem.typeColor = colors[i];
            }
          });
        }
      });
    }, 3000);
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.handleResize);
  }
}
</script>


<style>
/* Global styles from the original HTML */
* { margin: 0; padding: 0; box-sizing: border-box; font-family: "Microsoft YaHei", Arial, sans-serif; }
body {
  background-image: url('/image/photo.jpg');
  background-size: cover;
  background-position: center;
  color: #fff; 
  min-height: 100vh; 
}

@keyframes pulse { 
  0% { opacity: .6; } 
  50% { opacity: 1; } 
  100% { opacity: .6; } 
}

/* Mobile styles */
@media (max-width: 768px) {
  body {
    background-image: url('/image/bg.jpg');
  }
}
</style>