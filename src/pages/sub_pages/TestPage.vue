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

                <div class="text-h6 mt-4">Web服务调用测试:</div>
                <v-form class="mt-4">
                    <v-text-field v-model="input1" label="参数 in1" placeholder="输入参数 in1 的值" outlined
                        class="mb-4"></v-text-field>
                    <v-text-field v-model="input2" label="参数 in2" placeholder="输入参数 in2 的值" outlined
                        class="mb-4"></v-text-field>
                    <v-btn @click="callWebService" color="primary" :loading="loading" class="mr-4">
                        调用 Web 服务
                    </v-btn>
                    <v-btn @click="clearResult" outlined>
                        清空结果
                    </v-btn>
                </v-form>

                <div v-if="result" class="mt-4">
                    <div class="text-h6">返回结果:</div>
                    <v-card outlined class="pa-4">
                        <div class="mb-2">
                            <strong>原始JSON:</strong>
                            <pre>{{ JSON.stringify(result, null, 2) }}</pre>
                        </div>
                        <div v-if="result.out1 !== undefined">
                            <strong>解析的文本 (out1):</strong>
                            <v-chip color="primary" class="ml-2">{{ result.out1 }}</v-chip>
                        </div>
                    </v-card>
                </div>

                <div v-if="error" class="mt-4">
                    <div class="text-h6 error--text">错误:</div>
                    <v-card outlined class="pa-4 error--text">
                        {{ error }}
                    </v-card>
                </div>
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
            ],
            input1: 'bbb',
            input2: 'aaa',
            result: null as any, // 使用 any 类型来避免 TypeScript 类型检查错误
            error: '',
            loading: false
        }
    },
    methods: {
        incrementCounter() {
            this.counter = this.counter + 1
        },
        async callWebService() {
            this.loading = true;
            this.error = '';
            this.result = null;

            try {
                // 使用 Vite 代理来绕过浏览器的跨域限制
                const proxyUrl = '/api/proxy/WebService1/HTTPMethod_1';
                const targetUrl = `${proxyUrl}?in2=${encodeURIComponent(this.input2)}&in1=${encodeURIComponent(this.input1)}`;

                const response = await fetch(targetUrl);

                if (!response.ok) {
                    throw new Error(`HTTP error! status: ${response.status}`);
                }

                const data = await response.json();
                this.result = data;
            } catch (err) {
                console.error('Error calling web service:', err);
                this.error = err instanceof Error ? err.message : '调用Web服务时发生未知错误';
                // 提供更具体的错误信息
                if (err instanceof TypeError && err.message.includes('fetch')) {
                    this.error = '网络请求失败，可能是CORS问题或服务不可用。请检查后端服务是否运行并支持CORS。';
                }
            } finally {
                this.loading = false;
            }
        },
        clearResult() {
            this.result = null;
            this.error = '';
            this.input1 = 'bbb';
            this.input2 = 'aaa';
        }
    }
})
</script>