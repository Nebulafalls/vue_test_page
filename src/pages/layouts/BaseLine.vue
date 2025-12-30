<script setup lang="ts">
import { ref } from 'vue'
import { RouterLink } from 'vue-router'

const drawer = ref(false)
</script>

<template>
    <v-app id="inspire">
        <v-navigation-drawer v-model="drawer">
            <v-list nav>
                <v-list-item title="首页" value="dashboard" to="/"></v-list-item>
                <v-list-item title="控件示例" value="example" to="/sub_pages/example"></v-list-item>
                <v-list-item title="用户管理" value="users" to="/sub_pages/users"></v-list-item>
                <v-list-item title="设置" value="settings" to="/sub_pages/settings"></v-list-item>
            </v-list>
        </v-navigation-drawer>

        <v-app-bar>
            <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>

            <v-app-bar-title>Application</v-app-bar-title>
        </v-app-bar>

        <v-main>
            <router-view />
        </v-main>
    </v-app>
</template>