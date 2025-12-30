<template>
    <v-container>
        <v-card class="ma-4">
            <v-card-title>用户管理</v-card-title>
            <v-card-text>
                <p>这是用户管理页面的内容。</p>
                <v-data-table :headers="headers" :items="users" class="elevation-1"></v-data-table>
            </v-card-text>
        </v-card>
    </v-container>
</template>

<script setup lang="ts">
// 用户管理页面的逻辑

const headers = [
    { title: 'Name', key: 'name' },
    { title: 'Email', key: 'email' },
    { title: 'Role', key: 'role' },
]

const users = [
    { name: '张三', email: 'zhangsan@example.com', role: '管理员' },
    { name: '李四', email: 'lisi@example.com', role: '用户' },
    { name: '王五', email: 'wangwu@example.com', role: '编辑' },
]
</script>