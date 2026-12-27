<template>
  <div id="basicLayout">
    <a-layout class="layout-shell">
      <a-layout-header class="header">
        <GlobalHeader />
      </a-layout-header>
      <a-layout class="layout-body">
        <GlobalSider class="sider" />
        <a-layout class="main-column">
          <a-layout-content class="content">
            <div class="content-inner">
              <router-view />
            </div>
          </a-layout-content>
          <a-layout-footer class="footer">
            <span>聚像智能图库 · 智能协同云图库平台</span>
          </a-layout-footer>
        </a-layout>
      </a-layout>
    </a-layout>
  </div>
</template>

<script setup lang="ts">
import GlobalHeader from '@/components/GlobalHeader.vue'
import GlobalSider from '@/components/GlobalSider.vue'
</script>

<style scoped>
#basicLayout .layout-shell {
  min-height: 100vh;
  background: var(--jx-bg-canvas);
}

#basicLayout .header {
  position: sticky;
  top: 0;
  z-index: 100;
  height: 64px;
  line-height: 64px;
  padding-inline: 24px;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--jx-border);
  color: var(--jx-text-primary);
}

#basicLayout .layout-body {
  background: var(--jx-bg-canvas);
}

#basicLayout .sider {
  background: var(--jx-bg-surface);
  border-right: 1px solid var(--jx-border);
}

#basicLayout .main-column {
  background: var(--jx-bg-canvas);
  min-width: 0;
}

#basicLayout :deep(.ant-menu-root) {
  border-bottom: none !important;
  border-inline-end: none !important;
}

#basicLayout .content {
  padding: 24px 28px 32px;
  background: var(--jx-bg-canvas);
}

#basicLayout .content-inner {
  max-width: 1440px;
  margin: 0 auto;
  width: 100%;
}

#basicLayout .footer {
  background: transparent;
  padding: 16px 24px 24px;
  text-align: center;
  color: var(--jx-text-muted);
  font-size: 13px;
  border-top: 1px solid var(--jx-border);
}

@media (max-width: 768px) {
  #basicLayout .header {
    padding-inline: 14px;
  }

  #basicLayout .content {
    padding: 16px 14px 24px;
  }
}
</style>
