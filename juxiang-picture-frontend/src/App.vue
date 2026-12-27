<template>
  <div id="app">
    <a-config-provider :locale="zhCN" :theme="themeConfig">
      <BasicLayout />
    </a-config-provider>
  </div>
</template>

<script setup lang="ts">
import zhCN from 'ant-design-vue/es/locale/zh_CN'
import dayjs from 'dayjs'
import 'dayjs/locale/zh-cn'
import BasicLayout from '@/layouts/BasicLayout.vue'

dayjs.locale('zh-cn')

const themeConfig = {
  token: {
    colorPrimary: '#0F766E',
    colorInfo: '#0F766E',
    colorLink: '#0F766E',
    colorBgLayout: '#F5F7F8',
    colorTextBase: '#18181B',
    colorBorderSecondary: '#E4E7EC',
    borderRadius: 10,
    fontFamily:
      "'Inter', 'PingFang SC', 'HarmonyOS Sans SC', 'Microsoft YaHei', -apple-system, BlinkMacSystemFont, sans-serif",
  },
}
</script>

<style scoped></style>
