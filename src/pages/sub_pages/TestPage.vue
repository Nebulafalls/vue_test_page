<template>
    <v-container>
        <v-card class="ma-4">
            <v-card-title>测试页面</v-card-title>
            <v-card-text>
                <div class="text-h6">文本显示测试:</div>
                <p>{{ textContent }}</p>

                <div class="text-h6 mt-4">数字显示测试:</div>
                <p>数字值: {{ numberValue }}</p>

                <div class="text-h6 mt-4">计数器测试:</div>
                <p>当前计数: {{ counter }}</p>
                <v-btn @click="incrementCounter" class="mt-2">增加计数</v-btn>

                <div class="text-h6 mt-4">列表显示测试:</div>
                <v-list>
                    <v-list-item v-for="(item, index) in listItems" :key="index">
                        <v-list-item-title>{{ index + 1 }}. {{ item.text }} ({{ item.number }})</v-list-item-title>
                    </v-list-item>
                </v-list>
            </v-card-text>
        </v-card>
    </v-container>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
    name: 'TestPage',
    data() {
        return {
            textContent: '这是一个用于测试文本显示的内容',
            numberValue: 42,
            counter: 0,
            listItems: [
                { text: '项目一', number: 100 },
                { text: '项目二', number: 200 },
                { text: '项目三', number: 300 }
            ]
        }
    },
    methods: {
        incrementCounter() {
            this.counter++
        }
    }
})
</script>