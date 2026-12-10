<template>
  <el-container class="layout-container">
    <el-aside :width="sidebarWidth" class="layout-aside">
      <svg class="aside-topo" viewBox="0 0 236 180" fill="none" aria-hidden="true">
        <path d="M-20 26C32 18 76 48 128 36C174 26 206 -4 256 12" stroke="currentColor" stroke-width="1" />
        <path d="M-20 58C24 44 68 78 122 64C168 52 208 24 256 42" stroke="currentColor" stroke-width="1" />
        <path d="M-20 92C28 76 74 108 134 90C180 76 212 52 256 72" stroke="currentColor" stroke-width="1" />
        <path d="M-20 128C34 114 82 138 142 120C188 106 218 86 256 106" stroke="currentColor" stroke-width="1" />
        <path d="M24 162C76 146 120 162 174 144C208 132 232 118 256 134" stroke="currentColor" stroke-width="1" />
      </svg>

      <div class="logo">
        <svg class="logo-mark" viewBox="0 0 36 36" fill="none" aria-hidden="true">
          <path
            d="M6 30V15C6 9.477 10.477 5 16 5h4c5.523 0 10 4.477 10 10v15"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
          />
          <path
            d="M4 30h28"
            stroke="var(--cp-sign-accent)"
            stroke-width="2"
            stroke-linecap="round"
          />
          <path
            d="M14 25V12.5h5a4.25 4.25 0 0 1 0 8.5h-5"
            stroke="currentColor"
            stroke-width="2.2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
        <span class="logo-text">{{ t('nav.brandTitle') }}</span>
      </div>

      <el-menu :default-active="route.path" router class="aside-menu">
        <el-menu-item index="/dashboard">
          <el-icon><HomeFilled /></el-icon>
          <span>{{ t('nav.dashboard') }}</span>
        </el-menu-item>
        <el-menu-item index="/park">
          <el-icon><OfficeBuilding /></el-icon>
          <span>{{ t('nav.park') }}</span>
        </el-menu-item>
        <el-menu-item index="/booking">
          <el-icon><Tickets /></el-icon>
          <span>{{ t('nav.booking') }}</span>
        </el-menu-item>
        <el-menu-item index="/user">
          <el-icon><User /></el-icon>
          <span>{{ t('nav.user') }}</span>
        </el-menu-item>
      </el-menu>
    </el-aside>

    <el-container class="layout-shell">
      <el-header class="layout-header">
        <div class="header-left">
          <h1 class="page-title">{{ pageTitle }}</h1>
        </div>
        <div class="header-right">
          <el-dropdown @command="handleLocaleChange" trigger="click">
            <span class="header-action-btn">
              <el-icon><Operation /></el-icon>
              <span>{{ currentLocaleLabel }}</span>
              <el-icon class="arrow"><ArrowDown /></el-icon>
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

          <el-dropdown @command="handleCommand" trigger="click">
            <span class="header-user">
              <span class="avatar" aria-hidden="true">{{ avatarLetter }}</span>
              <span class="user-name">{{ userStore.nickname || userStore.username || t('nav.admin') }}</span>
              <el-icon class="arrow"><ArrowDown /></el-icon>
            </span>
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item command="password">{{ t('nav.modifyPassword') }}</el-dropdown-item>
                <el-dropdown-item command="logout" divided>{{ t('nav.logout') }}</el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </div>
      </el-header>

      <el-main class="layout-main">
        <router-view />
      </el-main>
    </el-container>
  </el-container>

  <el-dialog v-model="passwordVisible" :title="t('nav.modifyPassword')" width="440px" append-to-body>
    <el-form ref="passwordFormRef" :model="passwordForm" :rules="passwordRules" label-position="top">
      <el-form-item :label="t('layout.oldPassword')" prop="oldPassword">
        <el-input v-model="passwordForm.oldPassword" type="password" show-password />
      </el-form-item>
      <el-form-item :label="t('layout.newPassword')" prop="newPassword">
        <el-input v-model="passwordForm.newPassword" type="password" show-password />
      </el-form-item>
      <el-form-item :label="t('layout.confirmPassword')" prop="confirmPassword">
        <el-input v-model="passwordForm.confirmPassword" type="password" show-password />
      </el-form-item>
    </el-form>
    <template #footer>
      <el-button @click="passwordVisible = false">{{ t('common.cancel') }}</el-button>
      <el-button type="primary" :loading="passwordLoading" @click="submitPassword">{{ t('common.confirm') }}</el-button>
    </template>
  </el-dialog>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ElMessage, ElMessageBox } from 'element-plus'
import { ArrowDown, HomeFilled, OfficeBuilding, Operation, Tickets, User } from '@element-plus/icons-vue'
import { useUserStore } from '@/stores/user'
import { changePassword, getMe } from '@/api/auth'
import { useI18n } from '@/locales'

const sidebarWidth = '236px'

const route = useRoute()
const router = useRouter()
const userStore = useUserStore()
const { locale, setLocale, t, localeOptions } = useI18n()

const pageTitles = computed(() => ({
  '/dashboard': t('nav.dashboard'),
  '/park': t('nav.park'),
  '/booking': t('nav.booking'),
  '/user': t('nav.user'),
}))
const pageTitle = computed(() => pageTitles.value[route.path] || t('nav.systemTitle'))

const currentLocaleLabel = computed(() => localeOptions.find((o) => o.code === locale.value)?.label)

function handleLocaleChange(lang) {
  setLocale(lang)
}

const avatarLetter = computed(() => {
  const name = userStore.nickname || userStore.username || 'A'
  return name.charAt(0).toUpperCase()
})

onMounted(async () => {
  try {
    const me = await getMe()
    userStore.setProfile(me)
  } catch {
    // token invalid — the request interceptor already handles the re-login dialog
  }
})

const passwordVisible = ref(false)
const passwordLoading = ref(false)
const passwordFormRef = ref(null)
const passwordForm = reactive({ oldPassword: '', newPassword: '', confirmPassword: '' })

const passwordRules = computed(() => ({
  oldPassword: [{ required: true, message: t('layout.oldPasswordRequired'), trigger: 'blur' }],
  newPassword: [
    { required: true, message: t('layout.newPasswordRequired'), trigger: 'blur' },
    { min: 8, max: 64, message: t('layout.newPasswordLength'), trigger: 'blur' },
  ],
  confirmPassword: [
    { required: true, message: t('layout.confirmPasswordRequired'), trigger: 'blur' },
    {
      validator: (_rule, value, callback) => {
        if (value !== passwordForm.newPassword) {
          callback(new Error(t('layout.passwordMismatch')))
        } else {
          callback()
        }
      },
      trigger: 'blur',
    },
  ],
}))

function handleCommand(command) {
  if (command === 'logout') {
    ElMessageBox.confirm(t('nav.logoutConfirm'), t('common.systemTip'), {
      type: 'warning',
      confirmButtonText: t('common.confirm'),
      cancelButtonText: t('common.cancel'),
    })
      .then(() => {
        userStore.logout()
        router.push('/login')
      })
      .catch(() => {})
  } else if (command === 'password') {
    passwordForm.oldPassword = ''
    passwordForm.newPassword = ''
    passwordForm.confirmPassword = ''
    passwordVisible.value = true
  }
}

async function submitPassword() {
  await passwordFormRef.value.validate()
  passwordLoading.value = true
  try {
    await changePassword({
      oldPassword: passwordForm.oldPassword,
      newPassword: passwordForm.newPassword,
    })
    passwordVisible.value = false
    ElMessage.success(t('layout.passwordChangedSuccess'))
    userStore.logout()
    router.push('/login')
  } finally {
    passwordLoading.value = false
  }
}
</script>

<style scoped>
.layout-container {
  height: 100vh;
  background: var(--cp-body-bg);
}

.layout-aside {
  position: relative;
  display: flex;
  flex-direction: column;
  background: var(--cp-sidebar-bg);
  overflow-x: hidden;
  overflow-y: auto;
  border-right: 1px solid var(--np-on-sign-line);
}

.aside-topo {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 180px;
  color: var(--np-on-sign-line);
  pointer-events: none;
}

.logo {
  position: relative;
  z-index: 1;
  height: 64px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 0 20px;
  border-bottom: 1px solid var(--np-on-sign-line);
  flex-shrink: 0;
}

.logo-mark {
  width: 34px;
  height: 34px;
  color: var(--np-on-sign);
  flex-shrink: 0;
}

.logo-text {
  color: var(--np-on-sign);
  font-size: var(--np-text-lg);
  font-weight: 700;
  white-space: nowrap;
  letter-spacing: -0.02em;
  overflow: hidden;
  text-overflow: ellipsis;
}

.layout-aside :deep(.el-menu) {
  position: relative;
  z-index: 1;
  border-right: none;
  background: transparent;
  padding: 16px 12px;
}

.layout-aside :deep(.el-menu-item) {
  position: relative;
  height: 44px;
  line-height: 44px;
  margin-bottom: 4px;
  padding: 0 14px;
  border-radius: var(--cp-radius-sm);
  color: var(--cp-sidebar-text);
  font-size: var(--np-text-md);
  font-weight: 500;
  transition: background-color var(--np-duration-fast) var(--np-ease),
    color var(--np-duration-fast) var(--np-ease);
}

.layout-aside :deep(.el-menu-item:hover) {
  background: var(--cp-sidebar-hover);
  color: var(--np-on-sign);
}

.layout-aside :deep(.el-menu-item.is-active) {
  background: var(--cp-sidebar-active);
  color: var(--np-on-sign);
  font-weight: 600;
}

.layout-aside :deep(.el-menu-item.is-active)::before {
  content: '';
  position: absolute;
  left: 0;
  top: 8px;
  bottom: 8px;
  width: 3px;
  border-radius: 0 2px 2px 0;
  background: var(--cp-sign-accent);
}

.layout-aside :deep(.el-menu-item .el-icon) {
  font-size: 18px;
  margin-right: 10px;
}

.layout-shell {
  min-width: 0;
  background: var(--cp-body-bg);
}

.layout-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: var(--cp-header-bg);
  border-bottom: 1px solid var(--cp-border);
  z-index: 1;
  height: 64px;
  padding: 0 28px;
  flex-shrink: 0;
}

.header-left {
  display: flex;
  align-items: center;
  min-width: 0;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-shrink: 0;
}

.page-title {
  margin: 0;
  font-size: var(--np-text-xl);
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.2;
  color: var(--cp-text-primary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.header-action-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 36px;
  cursor: pointer;
  color: var(--cp-text-secondary);
  font-size: var(--np-text-sm);
  font-weight: 500;
  padding: 0 12px;
  border-radius: var(--cp-radius-sm);
  border: 1px solid var(--cp-border);
  background: var(--cp-card-bg);
  transition: background-color var(--np-duration-fast) var(--np-ease),
    color var(--np-duration-fast) var(--np-ease),
    border-color var(--np-duration-fast) var(--np-ease);
}

.header-action-btn:hover {
  background: var(--cp-surface-subtle);
  color: var(--cp-text-primary);
  border-color: var(--cp-line-strong);
}

.header-user {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  height: 36px;
  cursor: pointer;
  color: var(--cp-text-primary);
  font-size: var(--np-text-sm);
  font-weight: 500;
  padding: 0 10px 0 4px;
  border-radius: var(--cp-radius-sm);
  border: 1px solid transparent;
  transition: background-color var(--np-duration-fast) var(--np-ease),
    border-color var(--np-duration-fast) var(--np-ease);
}

.header-user:hover {
  background: var(--cp-surface-subtle);
  border-color: var(--cp-border);
}

.user-name {
  white-space: nowrap;
}

.avatar {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: var(--cp-sidebar-bg);
  color: var(--np-on-sign);
  border: 1px solid var(--cp-sign-accent);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: var(--np-text-sm);
  flex-shrink: 0;
}

.arrow {
  font-size: var(--np-text-sm);
  color: var(--cp-text-muted);
  transition: transform var(--np-duration-fast) var(--np-ease);
}

.layout-main {
  background-color: var(--cp-body-bg);
  overflow-y: auto;
  padding: 24px 28px;
}
</style>
