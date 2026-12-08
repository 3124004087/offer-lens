<script setup lang="ts">
import { RouterLink, RouterView, useRoute } from 'vue-router'
import { computed } from 'vue'

const route = useRoute()

/** 侧边导航（结果页、面试题页属于二级页，不放进导航） */
const navs = [
  { name: 'workbench', label: '工作台', to: '/', icon: 'M4 5h16v4H4zM4 11h9v8H4zM15 11h5v8h-5z' },
  {
    name: 'history',
    label: '历史记录',
    to: '/history',
    icon: 'M12 7v5l3 2M21 12a9 9 0 1 1-3-6.7M21 4v4h-4',
  },
  {
    name: 'settings',
    label: '设置',
    to: '/settings',
    icon: 'M4 7h10M18 7h2M4 17h2M10 17h10M14 4v6M6 14v6',
  },
]

const activeName = computed(() => route.name as string)
</script>

<template>
  <div class="shell">
    <aside class="sidebar">
      <RouterLink to="/" class="brand">
        <span class="brand-mark">OL</span>
        <span class="brand-name">OfferLens</span>
      </RouterLink>

      <nav class="nav">
        <RouterLink
          v-for="item in navs"
          :key="item.name"
          :to="item.to"
          class="nav-item"
          :class="{ active: activeName === item.name }"
        >
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path :d="item.icon" />
          </svg>
          <span class="nav-label">{{ item.label }}</span>
        </RouterLink>
      </nav>

      <div class="side-foot text-xs text-3">
        <RouterLink to="/about" class="about-link">关于</RouterLink>
        <p>简历 × JD 智能匹配</p>
        <p>数据仅保存在本地</p>
      </div>
    </aside>

    <div class="body">
      <main class="shell-main">
        <div class="container">
          <RouterView v-slot="{ Component }">
            <Transition name="fade" mode="out-in">
              <component :is="Component" />
            </Transition>
          </RouterView>
        </div>
      </main>

      <footer class="shell-footer">
        <div class="container text-xs text-3">
          OfferLens · 简历 × JD 智能匹配 · 数据全部保存在你的浏览器本地
        </div>
      </footer>
    </div>
  </div>
</template>

<style scoped>
.shell {
  display: flex;
  min-height: 100%;
}

.sidebar {
  position: sticky;
  top: 0;
  align-self: flex-start;
  flex-shrink: 0;
  width: 220px;
  height: 100vh;
  display: flex;
  flex-direction: column;
  gap: 28px;
  padding: 22px 14px 18px;
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: saturate(180%) blur(16px);
  border-right: 1px solid rgba(230, 232, 242, 0.8);
  box-shadow: 4px 0 24px rgba(70, 70, 150, 0.05);
  z-index: 10;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 8px;
  font-weight: 600;
  letter-spacing: -0.01em;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: 11px;
  background: var(--grad-primary);
  box-shadow: var(--shadow-glow);
  color: #fff;
  font-size: 12px;
  font-weight: 700;
}

.brand-name {
  font-size: 17px;
  background: var(--grad-primary);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.nav {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.nav-item {
  position: relative;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: var(--radius);
  color: var(--c-text-2);
  transition: background 0.2s, color 0.2s, box-shadow 0.2s;
}

.nav-icon {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
}

.nav-item:hover {
  background: rgba(99, 102, 241, 0.07);
  color: var(--c-primary-dark);
}

.nav-item.active {
  background: var(--grad-primary);
  color: #fff;
  font-weight: 500;
  box-shadow: var(--shadow-glow);
}

.side-foot {
  margin-top: auto;
  padding: 0 8px;
  line-height: 1.8;
}

.about-link {
  display: inline-block;
  margin-bottom: 6px;
  color: var(--c-primary);
  text-decoration: underline;
  text-underline-offset: 3px;
}

.about-link:hover {
  color: var(--c-primary-dark);
}

.body {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.shell-main {
  flex: 1;
  padding: 32px 0 48px;
}

.shell-footer {
  display: none;
  padding: 18px 0 28px;
  text-align: center;
}

/* 窄屏：侧边栏变回顶部导航 */
@media (max-width: 820px) {
  .shell {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
    height: var(--header-h);
    flex-direction: row;
    align-items: center;
    gap: 12px;
    padding: 0 14px;
    border-right: 0;
    border-bottom: 1px solid rgba(230, 232, 242, 0.8);
    align-self: stretch;
  }

  .brand-name {
    display: none;
  }

  .nav {
    flex-direction: row;
    gap: 2px;
  }

  .nav-item {
    padding: 7px 12px;
  }

  .nav-icon {
    display: none;
  }

  .side-foot {
    display: none;
  }

  .shell-main {
    padding: 18px 0 24px;
  }

  .shell-footer {
    display: block;
  }
}
</style>
