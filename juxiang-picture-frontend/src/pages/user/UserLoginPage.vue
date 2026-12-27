<template>
  <div id="userLoginPage">
    <div class="auth-card">
      <div class="auth-brand">
        <img class="auth-logo" src="../../assets/logo.png" alt="聚像智能图库 logo" />
        <h2 class="title">聚像智能图库</h2>
        <div class="desc">智能协同云图库平台 · 账号登录</div>
      </div>
      <a-form :model="formState" name="basic" autocomplete="off" layout="vertical" @finish="handleSubmit">
        <a-form-item
          label="账号"
          name="userAccount"
          :rules="[{ required: true, message: '请输入账号' }]"
        >
          <a-input v-model:value="formState.userAccount" size="large" placeholder="请输入账号" />
        </a-form-item>
        <a-form-item
          label="密码"
          name="userPassword"
          :rules="[
            { required: true, message: '请输入密码' },
            { min: 8, message: '密码长度不能小于 8 位' },
          ]"
        >
          <a-input-password
            v-model:value="formState.userPassword"
            size="large"
            placeholder="请输入密码"
          />
        </a-form-item>
        <div class="tips">
          没有账号？
          <RouterLink to="/user/register">立即注册</RouterLink>
        </div>
        <a-form-item style="margin-bottom: 0">
          <a-button type="primary" html-type="submit" size="large" block>登录</a-button>
        </a-form-item>
      </a-form>
    </div>
  </div>
</template>
<script lang="ts" setup>
import { reactive } from 'vue'
import { userLoginUsingPost } from '@/api/userController.ts'
import { useLoginUserStore } from '@/stores/useLoginUserStore.ts'
import { message } from 'ant-design-vue'
import router from '@/router'

// 用于接受表单输入的值
const formState = reactive<API.UserLoginRequest>({
  userAccount: '',
  userPassword: '',
})

const loginUserStore = useLoginUserStore()

/**
 * 提交表单
 */
const handleSubmit = async (values: any) => {
  const res = await userLoginUsingPost(values)
  // 登录成功，把登录态保存到全局状态中
  if (res.data.code === 0 && res.data.data) {
    await loginUserStore.fetchLoginUser()
    message.success('登录成功')
    router.push({
      path: '/',
      replace: true,
    })
  } else {
    message.error('登录失败，' + res.data.message)
  }
}
</script>

<style scoped>
#userLoginPage {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: calc(100vh - 200px);
  padding: 24px 0;
}

#userLoginPage .auth-card {
  width: 100%;
  max-width: 420px;
  padding: 36px 32px;
  background: var(--jx-bg-surface);
  border: 1px solid var(--jx-border);
  border-radius: var(--jx-radius-lg);
  box-shadow: var(--jx-shadow-sm);
}

#userLoginPage .auth-brand {
  text-align: center;
  margin-bottom: 28px;
}

#userLoginPage .auth-logo {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  margin-bottom: 12px;
  box-shadow: 0 4px 14px rgba(15, 118, 110, 0.18);
}

#userLoginPage .title {
  margin: 0 0 6px;
  font-size: 22px;
  font-weight: 700;
  color: var(--jx-text-primary);
}

#userLoginPage .desc {
  font-size: 13px;
  color: var(--jx-text-muted);
}

#userLoginPage .tips {
  color: var(--jx-text-muted);
  text-align: right;
  font-size: 13px;
  margin-bottom: 18px;
}
</style>
