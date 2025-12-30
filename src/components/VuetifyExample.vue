<template>
  <v-container class="mt-4">
    <v-row>
      <v-col cols="12">
        <v-card class="mb-4">
          <v-card-title class="text-h4 font-weight-bold">
            <v-icon size="x-large" color="primary" class="mr-2">mdi-vuetify</v-icon>
            欢迎使用 Vuetify
          </v-card-title>
          <v-card-subtitle class="text-h6 mt-2">
            一个强大的 Vue UI 库
          </v-card-subtitle>
          <v-card-text>
            <p>这是一个 Vuetify 示例页面，展示了这个强大的 UI 框架的一些核心组件和功能。</p>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" md="6">
        <v-card class="pa-4">
          <v-card-title class="text-h6">按钮组件</v-card-title>
          <v-card-text>
            <div class="d-flex flex-wrap gap-2">
              <v-btn color="primary">主要按钮</v-btn>
              <v-btn color="secondary">次要按钮</v-btn>
              <v-btn color="success">成功</v-btn>
              <v-btn color="error">错误</v-btn>
              <v-btn variant="outlined" color="primary">轮廓按钮</v-btn>
              <v-btn variant="text" color="primary">文本按钮</v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>
      
      <v-col cols="12" md="6">
        <v-card class="pa-4">
          <v-card-title class="text-h6">卡片组件</v-card-title>
          <v-card-text>
            <v-card class="mb-2" color="surface-variant" variant="tonal">
              <v-card-title>示例卡片</v-card-title>
              <v-card-subtitle>副标题</v-card-subtitle>
              <v-card-text>这是一个 Vuetify 卡片组件的示例。</v-card-text>
            </v-card>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" md="6">
        <v-card class="pa-4">
          <v-card-title class="text-h6">输入框组件</v-card-title>
          <v-card-text>
            <v-text-field label="文本输入" variant="outlined" class="mb-4"></v-text-field>
            <v-textarea label="文本域" variant="outlined" rows="2"></v-textarea>
          </v-card-text>
        </v-card>
      </v-col>
      
      <v-col cols="12" md="6">
        <v-card class="pa-4">
          <v-card-title class="text-h6">选择框组件</v-card-title>
          <v-card-text>
            <v-select
              :items="['选项1', '选项2', '选项3', '选项4']"
              label="下拉选择"
              variant="outlined"
              class="mb-4"
            ></v-select>
            <v-checkbox v-model="checkbox1" label="复选框1"></v-checkbox>
            <v-checkbox v-model="checkbox2" label="复选框2"></v-checkbox>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12">
        <v-card class="pa-4">
          <v-card-title class="text-h6">列表组件</v-card-title>
          <v-card-text>
            <v-list>
              <v-list-item
                v-for="(item, i) in items"
                :key="i"
                :value="item"
                :prepend-avatar="item.avatar"
                :title="item.title"
                :subtitle="item.subtitle"
              ></v-list-item>
            </v-list>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" md="6">
        <v-card class="pa-4">
          <v-card-title class="text-h6">开关组件</v-card-title>
          <v-card-text>
            <v-switch v-model="switch1" label="开关 1" class="mb-2"></v-switch>
            <v-switch v-model="switch2" label="开关 2"></v-switch>
          </v-card-text>
        </v-card>
      </v-col>
      
      <v-col cols="12" md="6">
        <v-card class="pa-4">
          <v-card-title class="text-h6">进度条组件</v-card-title>
          <v-card-text>
            <v-progress-linear
              v-model="progress"
              height="25"
              rounded
              class="mb-4"
            ></v-progress-linear>
            <v-slider v-model="progress" label="进度控制" max="100" min="0"></v-slider>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12">
        <v-card class="pa-4">
          <v-card-title class="text-h6">对话框和提示</v-card-title>
          <v-card-text>
            <v-btn color="primary" @click="dialog = true" class="mr-2">打开对话框</v-btn>
            <v-btn color="success" @click="snackbar = true">显示提示</v-btn>
            
            <v-dialog
              v-model="dialog"
              max-width="500"
            >
              <v-card>
                <v-card-title class="text-h5">
                  对话框标题
                </v-card-title>
                <v-card-text>
                  这是一个 Vuetify 对话框组件的示例。
                  你可以在这里放置任何内容。
                </v-card-text>
                <v-card-actions>
                  <v-spacer></v-spacer>
                  <v-btn color="primary" @click="dialog = false">
                    确认
                  </v-btn>
                  <v-btn @click="dialog = false">
                    取消
                  </v-btn>
                </v-card-actions>
              </v-card>
            </v-dialog>
            
            <v-snackbar
              v-model="snackbar"
              timeout="3000"
            >
              这是一个提示消息！
              <template v-slot:actions>
                <v-btn
                  variant="text"
                  @click="snackbar = false"
                >
                  关闭
                </v-btn>
              </template>
            </v-snackbar>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 复选框状态
const checkbox1 = ref(true)
const checkbox2 = ref(false)

// 开关状态
const switch1 = ref(true)
const switch2 = ref(false)

// 进度条值
const progress = ref(50)

// 对话框和提示状态
const dialog = ref(false)
const snackbar = ref(false)

// 列表项数据
const items = ref([
  {
    title: 'Vuetify',
    subtitle: '现代 Material Design 组件框架',
    avatar: 'https://cdn.vuetifyjs.com/docs/images/logos/v-alt.svg',
  },
  {
    title: 'Vue.js',
    subtitle: '渐进式 JavaScript 框架',
    avatar: 'https://vuejs.org/images/logo.svg',
  },
  {
    title: 'TypeScript',
    subtitle: 'JavaScript 的超集',
    avatar: 'https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Typescript_logo_2020.svg/1200px-Typescript_logo_2020.svg.png',
  },
])
</script>

<style scoped>
.gap-2 {
  gap: 0.5rem;
}
</style>