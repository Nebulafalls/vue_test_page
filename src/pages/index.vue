<script setup lang="ts">
import { ref, watch } from 'vue'
import { useRoute } from 'vue-router'

// 导航抽屉默认展开
const drawer = ref(true)

// 获取当前路由
const route = useRoute()

// 定义页面标题映射
const pageTitleMap: Record<string, string> = {
  '/sub_pages/main': '主页',
  '/sub_pages/example': '控件示例',
  '/sub_pages/users': '用户管理',
  '/sub_pages/settings': '设置'
}

// 根据当前路由设置页面标题
const currentPageTitle = ref('Application')

// 监听路由变化，更新页面标题
watch(
  () => route.path,
  (newPath) => {
    const title = pageTitleMap[newPath] || 'Application'
    currentPageTitle.value = title
    document.title = title + ' - 我的Vuetify应用'
  },
  { immediate: true } // 立即执行一次，确保初始页面标题正确
)
</script>

<template>
  <v-app id="inspire">
    <v-navigation-drawer v-model="drawer">
      <v-list nav>
        <v-list-item title="主页" value="main" to="/sub_pages/main"></v-list-item>
        <v-list-item title="控件示例" value="example" to="/sub_pages/example"></v-list-item>
        <v-list-item title="用户管理" value="users" to="/sub_pages/users"></v-list-item>
        <v-list-item title="设置" value="settings" to="/sub_pages/settings"></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar>
      <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>

      <v-app-bar-title>{{ currentPageTitle }}</v-app-bar-title>
    </v-app-bar>

    <v-main>
      <router-view v-slot="{ Component }">
        <v-fade-transition hide-on-leave>
          <component :is="Component" />
        </v-fade-transition>
      </router-view>
    </v-main>
  </v-app>
</template>