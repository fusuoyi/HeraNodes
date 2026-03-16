<template>
  <div class="login-container">
    <div class="login-box register-box">
      <div class="login-header">
        <el-icon :size="48" class="logo-icon"><FirstAidKit /></el-icon>
        <h2 class="system-title">医生注册</h2>
        <p class="system-subtitle">加入中医针灸女性不孕预测系统</p>
      </div>

      <el-form 
        ref="registerFormRef"
        :model="registerForm"
        :rules="rules"
        class="login-form"
        size="large"
        label-width="0"
      >
        <el-form-item prop="fullName">
          <el-input 
            v-model="registerForm.fullName" 
            placeholder="请输入真实姓名"
            :prefix-icon="UserFilled"
          />
        </el-form-item>

        <el-form-item prop="username">
          <el-input 
            v-model="registerForm.username" 
            placeholder="请输入工号/用户名"
            :prefix-icon="User"
          />
        </el-form-item>
        
        <el-form-item prop="department">
          <el-select v-model="registerForm.department" placeholder="请选择科室" style="width: 100%">
            <template #prefix>
              <el-icon class="input-icon"><OfficeBuilding /></el-icon>
            </template>
            <el-option label="针灸科" value="acupuncture" />
            <el-option label="妇科" value="gynecology" />
            <el-option label="中医内科" value="tcm_internal" />
            <el-option label="生殖中心" value="reproductive" />
          </el-select>
        </el-form-item>

        <el-form-item prop="password">
          <el-input 
            v-model="registerForm.password" 
            type="password" 
            placeholder="设置密码 (至少6位)"
            :prefix-icon="Lock"
            show-password
          />
        </el-form-item>

        <el-form-item prop="confirmPassword">
          <el-input 
            v-model="registerForm.confirmPassword" 
            type="password" 
            placeholder="确认密码"
            :prefix-icon="Check"
            show-password
          />
        </el-form-item>

        <el-form-item>
          <el-button type="primary" class="login-btn" :loading="loading" @click="handleRegister">
            立即注册
          </el-button>
        </el-form-item>
        
        <div class="login-footer">
          <span>已有账号？</span>
          <el-link type="primary" :underline="false" @click="goToLogin">直接登录</el-link>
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
import { User, Lock, FirstAidKit, UserFilled, OfficeBuilding, Check } from '@element-plus/icons-vue'
import type { FormInstance, FormRules } from 'element-plus'

const router = useRouter()
const registerFormRef = ref<FormInstance>()
const loading = ref(false)

const registerForm = reactive({
  fullName: '',
  username: '',
  department: '',
  password: '',
  confirmPassword: ''
})

const validatePass2 = (rule: any, value: any, callback: any) => {
  if (value === '') {
    callback(new Error('请再次输入密码'))
  } else if (value !== registerForm.password) {
    callback(new Error('两次输入密码不一致!'))
  } else {
    callback()
  }
}

const rules = reactive<FormRules>({
  fullName: [
    { required: true, message: '请输入真实姓名', trigger: 'blur' }
  ],
  username: [
    { required: true, message: '请输入工号/用户名', trigger: 'blur' },
    { min: 3, message: '长度需大于3个字符', trigger: 'blur' }
  ],
  department: [
    { required: true, message: '请选择科室', trigger: 'change' }
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
    { min: 6, message: '密码长度不能小于6位', trigger: 'blur' }
  ],
  confirmPassword: [
    { validator: validatePass2, trigger: 'blur' }
  ]
})

const handleRegister = async () => {
  if (!registerFormRef.value) return
  
  await registerFormRef.value.validate((valid) => {
    if (valid) {
      loading.value = true
      // Mock registration process
      setTimeout(() => {
        loading.value = false
        ElMessage.success('注册成功！请使用新账号登录')
        router.push('/login')
      }, 1500)
    }
  })
}

const goToLogin = () => {
  router.push('/login')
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

.register-box {
  /* Slightly taller if needed, or scrollable */
}

.login-header {
  margin-bottom: 25px;
}

.logo-icon {
  color: #67C23A; /* Green for registration/medical */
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
  margin-top: 15px;
  font-size: 14px;
  color: #606266;
}

.login-footer .el-link {
  margin-left: 5px;
}

.page-footer {
  margin-top: 40px;
  color: #909399;
  font-size: 12px;
}

.input-icon {
  margin-left: 5px; 
  color: #a8abb2;
}
</style>
