<template>
  <div class="login-shell">
    <section class="login-signboard">
      <svg class="signboard-topo" viewBox="0 0 800 900" preserveAspectRatio="xMidYMid slice" fill="none" aria-hidden="true">
        <path d="M-80 120C120 70 290 210 490 155C640 112 730 20 880 75" stroke="currentColor" stroke-width="1" />
        <path d="M-80 210C105 155 275 295 480 235C635 190 735 100 880 160" stroke="currentColor" stroke-width="1" />
        <path d="M-80 305C115 245 295 385 505 320C660 272 745 190 880 255" stroke="currentColor" stroke-width="1" />
        <path d="M-80 410C125 350 315 480 520 415C675 365 755 290 880 355" stroke="currentColor" stroke-width="1" />
        <path d="M-80 525C130 465 325 585 535 520C685 474 760 405 880 465" stroke="currentColor" stroke-width="1" />
        <path d="M-80 645C135 585 330 695 545 630C695 585 770 525 880 580" stroke="currentColor" stroke-width="1" />
        <path d="M-80 770C140 710 345 815 565 750C710 708 775 655 880 705" stroke="currentColor" stroke-width="1" />
      </svg>

      <div class="signboard-top">
        <svg class="brand-mark" viewBox="0 0 36 36" fill="none" aria-hidden="true">
          <path
            d="M6 30V15C6 9.477 10.477 5 16 5h4c5.523 0 10 4.477 10 10v15"
            stroke="currentColor"
            stroke-width="1.8"
            stroke-linecap="round"
          />
          <path
            d="M4 30h28"
            stroke="var(--cp-sign-accent)"
            stroke-width="1.8"
            stroke-linecap="round"
          />
          <path
            d="M14 25V12.5h5a4.25 4.25 0 0 1 0 8.5h-5"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </div>

      <div class="signboard-center">
        <h1 class="signboard-title">{{ siteName || t('login.brandTitle') }}</h1>
        <p v-if="siteName" class="signboard-subtitle">{{ t('login.brandTitle') }}</p>
      </div>

      <footer class="signboard-footer">
        <span>{{ t('login.footer') }}</span>
      </footer>
    </section>

    <section class="login-workspace">
      <div class="workspace-header">
        <el-dropdown @command="handleLocaleChange" trigger="click">
          <span class="lang-btn">
            <el-icon><Operation /></el-icon>
            <span>{{ currentLocaleLabel }}</span>
          </span>
          <template #dropdown>
            <el-dropdown-menu>
              <el-dropdown-item
                v-for="option in localeOptions"
                :key="option.code"
                :command="option.code"
                :disabled="locale === option.code"
                :lang="option.code"
              >
                {{ option.label }}
              </el-dropdown-item>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
      </div>

      <div class="workspace-body">
        <div class="login-panel">
          <h2 class="panel-title">{{ t('login.pageTitle') }}</h2>
          <el-form
            ref="loginRef"
            :model="loginForm"
            :rules="loginRules"
            label-position="top"
            class="login-form"
          >
            <el-form-item :label="t('login.username')" prop="username">
              <el-input
                v-model="loginForm.username"
                size="large"
                auto-complete="off"
                :placeholder="t('login.username')"
              >
                <template #prefix><el-icon><User /></el-icon></template>
              </el-input>
            </el-form-item>

            <el-form-item :label="t('login.password')" prop="password">
              <el-input
                v-model="loginForm.password"
                size="large"
                type="password"
                auto-complete="off"
                :placeholder="t('login.password')"
                show-password
                @keyup.enter="handleLogin"
              >
                <template #prefix><el-icon><Lock /></el-icon></template>
              </el-input>
            </el-form-item>

            <el-form-item class="submit-item">
              <el-button
                size="large"
                type="primary"
                class="submit-btn"
                :loading="loading"
                @click="handleLogin"
              >
                <span v-if="!loading">{{ t('login.loginBtn') }}</span>
                <span v-else>{{ t('login.loggingIn') }}</span>
              </el-button>
            </el-form-item>
          </el-form>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { computed, reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { Lock, Operation, User } from '@element-plus/icons-vue'
import { useUserStore } from '@/stores/user'
import { useI18n } from '@/locales'

const router = useRouter()
const userStore = useUserStore()
const { locale, setLocale, t, siteName, localeOptions } = useI18n()

const currentLocaleLabel = computed(() => localeOptions.find((o) => o.code === locale.value)?.label)

function handleLocaleChange(lang) {
  setLocale(lang)
}

const loginRef = ref(null)
const loading = ref(false)
const loginForm = reactive({ username: '', password: '' })

const loginRules = computed(() => ({
  username: [{ required: true, message: t('login.usernameRequired'), trigger: 'blur' }],
  password: [{ required: true, message: t('login.passwordRequired'), trigger: 'blur' }],
}))

async function handleLogin() {
  const valid = await loginRef.value.validate().catch(() => false)
  if (!valid) return
  loading.value = true
  try {
    await userStore.login(loginForm.username, loginForm.password)
    router.push('/')
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.login-shell {
  display: grid;
  grid-template-columns: 52fr 48fr;
  min-height: 100vh;
  background: var(--cp-body-bg);
}

.login-signboard {
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 48px 56px;
  background: var(--np-sign);
  color: var(--np-on-sign);
}

.signboard-topo {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  color: var(--np-on-sign-line);
  pointer-events: none;
}

.signboard-top,
.signboard-center,
.signboard-footer {
  position: relative;
  z-index: 1;
}

.brand-mark {
  width: 52px;
  height: 52px;
  color: var(--np-on-sign);
  display: block;
}

.signboard-center {
  max-width: 520px;
  margin: auto 0;
  padding: 48px 0;
}

.signboard-title {
  margin: 0;
  font-size: clamp(2rem, 3.2vw, 3rem);
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.08;
  color: var(--np-on-sign);
  text-wrap: balance;
}

.signboard-subtitle {
  margin: 16px 0 0;
  font-size: var(--np-text-md);
  line-height: 1.5;
  color: var(--np-on-sign-muted);
}

.signboard-footer {
  padding-top: 20px;
  border-top: 1px solid var(--np-on-sign-line);
  font-size: var(--np-text-sm);
  color: var(--np-on-sign-muted);
}

.login-workspace {
  display: flex;
  flex-direction: column;
  padding: 28px 40px 48px;
  background: var(--np-paper);
}

.workspace-header {
  display: flex;
  justify-content: flex-end;
}

.lang-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 36px;
  cursor: pointer;
  color: var(--cp-text-secondary);
  background: var(--cp-card-bg);
  padding: 0 14px;
  border-radius: var(--cp-radius-sm);
  font-size: var(--np-text-sm);
  font-weight: 500;
  border: 1px solid var(--cp-border);
  transition: background-color var(--np-duration-fast) var(--np-ease),
    border-color var(--np-duration-fast) var(--np-ease),
    color var(--np-duration-fast) var(--np-ease);
}

.lang-btn:hover {
  background: var(--cp-surface-subtle);
  border-color: var(--cp-line-strong);
  color: var(--cp-text-primary);
}

.workspace-body {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px 0;
}

.login-panel {
  width: 100%;
  max-width: 380px;
}

.panel-title {
  margin: 0 0 28px;
  font-size: var(--np-text-xl);
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.2;
  color: var(--cp-text-primary);
}

.login-form :deep(.el-form-item) {
  margin-bottom: 20px;
}

.login-form :deep(.el-form-item__label) {
  font-size: var(--np-text-sm);
  font-weight: 600;
  color: var(--cp-text-secondary);
  padding-bottom: 6px;
  line-height: 1.4;
}

.login-form :deep(.el-input__wrapper) {
  height: 46px;
  padding: 0 14px;
  border-radius: var(--cp-radius-md);
  background: var(--cp-card-bg);
}

.login-form :deep(.el-input__inner) {
  font-size: var(--np-text-md);
}

.submit-item {
  margin-top: 28px;
  margin-bottom: 0;
}

.submit-btn {
  width: 100%;
  height: 46px;
  border-radius: var(--cp-radius-md);
  font-size: var(--np-text-md);
  font-weight: 600;
}

@media (max-width: 900px) {
  .login-shell {
    grid-template-columns: 1fr;
  }

  .login-signboard {
    padding: 32px 28px;
    gap: 24px;
  }

  .signboard-center {
    padding: 12px 0;
  }

  .login-workspace {
    padding: 24px 24px 48px;
  }
}
</style>
