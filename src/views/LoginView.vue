<template>
  <div class="login-container">
    <div class="login-box">
      <div class="login-header">
        <el-icon :size="48" class="logo-icon"><Monitor /></el-icon>
        <h2 class="system-title">中医针灸女性不孕预测系统</h2>
        <p class="system-subtitle">智能辅助诊疗平台 - 医生端</p>
      </div>

      <el-form 
        ref="loginFormRef"
        :model="loginForm"
        :rules="rules"
        class="login-form"
        size="large"
      >
        <el-form-item prop="username">
          <el-input 
            v-model="loginForm.username" 
            placeholder="请输入医生工号/用户名"
            :prefix-icon="User"
          />
        </el-form-item>
        
        <el-form-item prop="password">
          <el-tooltip
            content="默认测试账号: admin / 123456"
            placement="right"
            effect="light"
          >
            <el-input 
              v-model="loginForm.password" 
              type="password" 
              placeholder="请输入密码"
              :prefix-icon="Lock"
              show-password
              @keyup.enter="handleLogin"
            />
          </el-tooltip>
        </el-form-item>

        <el-form-item>
          <el-button type="primary" class="login-btn" :loading="loading" @click="handleLogin">
            立即登录
          </el-button>
        </el-form-item>
        
        <div class="login-footer">
          <el-link type="info" :underline="false">忘记密码？</el-link>
          <el-divider direction="vertical" />
          <el-link type="primary" :underline="false" @click="goToRegister">注册新账号</el-link>
        </div>
      </el-form>
    </div>
    
    <div class="page-footer">
      <p>© 2024 中医针灸智能辅助系统 | 技术支持</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import { User, Lock, Monitor } from '@element-plus/icons-vue'
import type { FormInstance, FormRules } from 'element-plus'

const router = useRouter()
const loginFormRef = ref<FormInstance>()
const loading = ref(false)

const loginForm = reactive({
  username: '',
  password: ''
})

const rules = reactive<FormRules>({
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 3, message: '长度需大于3个字符', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
    { min: 6, message: '密码长度不能小于6位', trigger: 'blur' }
  ]
})

const handleLogin = async () => {
  if (!loginFormRef.value) return
  
  await loginFormRef.value.validate((valid, fields) => {
    if (valid) {
      loading.value = true
      // Mock login process
      setTimeout(() => {
        loading.value = false
        if (loginForm.username === 'admin' && loginForm.password === '123456') {
           ElMessage.success('登录成功，欢迎回来！')
           router.push('/predict')
        } else {
           // Allow any login for demo purposes, but show a tip for "real" auth
           ElMessage.success(`欢迎您，${loginForm.username}医生`)
           router.push('/predict')
        }
      }, 1000)
    } else {
      console.log('error submit!', fields)
    }
  })
}

const goToRegister = () => {
  router.push('/register')
}
</script>

<style scoped>
.login-container {
  height: 100vh;
  width: 100vw;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  position: fixed;
  top: 0;
  left: 0;
}

.login-box {
  width: 400px;
  padding: 40px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.login-header {
  margin-bottom: 30px;
}

.logo-icon {
  color: #409EFF;
  margin-bottom: 10px;
}

.system-title {
  margin: 10px 0 5px;
  font-size: 24px;
  color: #303133;
  font-weight: 600;
}

.system-subtitle {
  margin: 0;
  font-size: 14px;
  color: #909399;
}

.login-form {
  margin-top: 20px;
}

.login-btn {
  width: 100%;
  font-weight: 600;
  letter-spacing: 1px;
}

.login-footer {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 10px;
}

.page-footer {
  margin-top: 40px;
  color: #909399;
  font-size: 12px;
}
</style>
