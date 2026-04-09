<template>
  <div class="login-page">
    <a-card class="login-card" :bordered="false">
      <div class="login-header">
        <h1>Ticket Dashboard</h1>
        <p>Please sign in</p>
      </div>

      <a-form layout="vertical">
        <a-form-item label="Username">
          <a-input
            v-model:value="formState.username"
            placeholder="Please enter username"
            size="large"
          />
        </a-form-item>

        <a-form-item label="Password">
          <a-input-password
            v-model:value="formState.password"
            placeholder="Please enter password"
            size="large"
          />
        </a-form-item>

        <a-form-item>
          <a-button type="primary" size="large" block @click="handleLogin">
            Login
          </a-button>
        </a-form-item>
      </a-form>
    </a-card>
  </div>
</template>

<script setup lang="ts">
  import { ref, reactive } from 'vue'
  import { message } from 'ant-design-vue'
  import { useRouter } from 'vue-router'




  // 响应式变量，与表单输入绑定
  const formState = reactive({
    username: '',
    password: '',
  })

  const currentRole = ref('Not logged in')

  const router = useRouter()

  const handleLogin = () => {
    const username = formState.username.trim()
    const password = formState.password.trim()

    if (!username) {
      message.warning('Please enter username')
      return
    }

    if (!password) {
      message.warning('Please enter password')
      return
    }

    const role = username === 'admin' ? 'admin' : 'user'
    currentRole.value = role

    localStorage.setItem(
      'userInfo',
      JSON.stringify({
        username,
        role: role,
      })
    )

    message.success(`Current role: ${currentRole.value}`)

    router.push('/dashboard')
  }
</script>

<style scoped lang="less">
  .login-page {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    background: #f5f7fa;
  }

  .login-card {
    width: 100%;
    max-width: 420px;
    border-radius: 16px;
  }

  .login-header {
    text-align: center;
    margin-bottom: 24px;

    h1 {
      margin: 0 0 8px;
      font-size: 28px;
      font-weight: 600;
      color: #1f1f1f;
    }

    p {
      margin: 0;
      font-size: 14px;
      color: #8c8c8c;
    }
  }
</style>