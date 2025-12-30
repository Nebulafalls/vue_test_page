<template>
    <v-container>
        <v-card class="ma-4">
            <v-card-title>控件示例页面</v-card-title>
            <v-card-text>
                <p>这是控件示例页面的内容。</p>
                <v-btn color="primary" class="mr-2">示例按钮</v-btn>
                <v-btn variant="outlined">示例边框按钮</v-btn>

                <div class="mt-4">
                    <v-text-field label="示例输入框" placeholder="在这里输入文本"></v-text-field>
                    <v-select :items="['选项1', '选项2', '选项3']" label="示例选择框" class="mt-4"></v-select>
                </div>

                <div class="mt-4">
                    <v-checkbox label="示例复选框" class="mb-2"></v-checkbox>
                    <v-switch label="示例开关"></v-switch>
                </div>
            </v-card-text>
        </v-card>
    </v-container>
</template>

<script setup lang="ts">
// Example页面的逻辑
</script>