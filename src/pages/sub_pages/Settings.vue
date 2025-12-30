<template>
    <v-container>
        <v-card class="ma-4">
            <v-card-title>设置</v-card-title>
            <v-card-text>
                <v-form>
                    <v-text-field label="应用名称" placeholder="输入应用名称"></v-text-field>
                    <v-text-field label="联系邮箱" placeholder="输入联系邮箱"></v-text-field>

                    <v-switch label="启用通知" class="mt-4"></v-switch>
                    <v-switch label="启用暗色主题" class="mt-2"></v-switch>

                    <v-select :items="['中文', 'English']" label="语言设置" class="mt-4"></v-select>

                    <div class="mt-6">
                        <v-btn color="primary" class="mr-2">保存设置</v-btn>
                        <v-btn variant="outlined">取消</v-btn>
                    </div>
                </v-form>
            </v-card-text>
        </v-card>
    </v-container>
</template>

<script setup lang="ts">
// 设置页面的逻辑
</script>