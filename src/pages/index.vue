<template>
  <v-container class="mt-8">
    <v-row>
      <v-col cols="12" class="text-center">
        <h1 class="text-h3 font-weight-bold mb-4">Vuetify 示例项目</h1>
        <p class="text-h6">点击下方按钮查看 Vuetify 组件示例</p>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" md="6">
        <v-card class="pa-6">
          <v-card-title class="text-h5 mb-4">Vuetify 组件示例</v-card-title>
          <v-card-text>
            <p>这是一个展示 Vuetify 框架各种 UI 组件的示例页面。</p>
          </v-card-text>
          <v-card-actions>
            <v-spacer></v-spacer>
            <v-btn color="primary" size="large" to="/VuetifyExamplePage" append-icon="mdi-arrow-right">
              查看示例
            </v-btn>
            <v-btn color="primary" size="large" to="/layouts/BaseLine" append-icon="mdi-arrow-right">
              baseline界面
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script lang="ts" setup>
// 导入 Vuetify 组件
</script>