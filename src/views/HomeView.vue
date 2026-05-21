<script setup lang="ts">
import { Lock, User, View } from '@element-plus/icons-vue'
import { ref } from 'vue'

import diagnosisIcon from '@/assets/icon-diagnosis-document.png'
import logoIcon from '@/assets/icon-logo-medical-plus.png'
import riskIcon from '@/assets/icon-risk-bell.png'
import symptomIcon from '@/assets/icon-symptom-chat.png'

const features = [
  {
    label: '症状追问',
    icon: symptomIcon,
  },
  {
    label: '诊断解释',
    icon: diagnosisIcon,
  },
  {
    label: '风险提醒',
    icon: riskIcon,
  },
]

const isPasswordVisible = ref(false)
</script>

<template>
  <main class="login-page">
    <header class="login-page__brand" aria-label="智能问诊助手">
      <img :src="logoIcon" alt="" class="login-page__logo" />
      <span>智能问诊助手</span>
    </header>

    <section class="login-page__intro" aria-label="产品介绍">
      <h1><span>AI</span> 辅助问诊，<br />让症状表达更清晰</h1>
      <p>整理症状信息，理解诊断说明，生成就医参考建议</p>

      <ul class="login-page__features" aria-label="核心功能">
        <li v-for="feature in features" :key="feature.label">
          <img :src="feature.icon" alt="" />
          <span>{{ feature.label }}</span>
        </li>
      </ul>
    </section>

    <section class="login-card" aria-label="账号登录">
      <div class="login-card__header">
        <h2>登录账号</h2>
        <p>继续使用智能问诊助手</p>
      </div>

      <form class="login-form">
        <label class="login-field">
          <User class="login-field__icon" aria-hidden="true" />
          <span class="login-field__label">手机号 / 邮箱</span>
          <input type="text" placeholder=" " autocomplete="username" aria-label="手机号或邮箱" />
        </label>

        <label class="login-field">
          <Lock class="login-field__icon" aria-hidden="true" />
          <span class="login-field__label">密码</span>
          <input
            :type="isPasswordVisible ? 'text' : 'password'"
            placeholder=" "
            autocomplete="current-password"
            aria-label="密码"
          />
          <button
            class="login-field__action"
            type="button"
            :aria-label="isPasswordVisible ? '隐藏密码' : '显示密码'"
            @click="isPasswordVisible = !isPasswordVisible"
          >
            <View aria-hidden="true" />
          </button>
        </label>

        <div class="login-form__row">
          <label class="login-checkbox">
            <input type="checkbox" />
            <span>记住我</span>
          </label>
          <a href="/" @click.prevent>忘记密码？</a>
        </div>

        <button class="login-form__submit" type="submit">登录</button>
      </form>

      <div class="login-card__register">还没有账号？ <a href="/" @click.prevent>立即注册</a></div>

      <p class="login-card__notice">请勿上传非必要敏感个人信息</p>
    </section>

    <footer class="login-page__footer">AI 内容仅供健康信息参考，不能替代医生诊断或治疗建议。</footer>
  </main>
</template>
