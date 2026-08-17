<script setup>
import { onMounted, reactive, ref, watch } from 'vue'
import { useUserStore } from '@/stores'
import { userUpdateInfoService } from '@/api/article'
import { ElMessage } from 'element-plus'

const userStore = useUserStore()
const formRef = ref()
const loading = ref(false)
const formModel = reactive({
  id: '',
  nickname: '',
  email: ''
})

const initForm = () => {
  formModel.id = userStore.user.id || ''
  formModel.nickname = userStore.user.nickname || ''
  formModel.email = userStore.user.email || ''
}

watch(
  () => userStore.user,
  () => {
    initForm()
  },
  { immediate: true, deep: true }
)

onMounted(() => {
  if (!userStore.user.id) {
    userStore.getUser()
  }
})

const rules = {
  nickname: [{ required: true, message: '请输入昵称', trigger: 'blur' }],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱', trigger: ['blur', 'change'] }
  ]
}

const onSubmit = async () => {
  await formRef.value.validate()
  loading.value = true
  try {
    const res = await userUpdateInfoService({
      id: formModel.id,
      nickname: formModel.nickname,
      email: formModel.email
    })
    ElMessage.success(res.data.message || '更新成功')
    await userStore.getUser()
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <el-card class="user-card">
    <template #header>
      <div class="card-header">
        <span>基本资料</span>
      </div>
    </template>

    <el-form
      ref="formRef"
      :model="formModel"
      :rules="rules"
      label-width="90px"
      style="width: 720px"
    >
      <el-form-item label="用户名">
        <el-input v-model="userStore.user.username" disabled></el-input>
      </el-form-item>
      <el-form-item label="昵称" prop="nickname">
        <el-input
          v-model="formModel.nickname"
          placeholder="请输入昵称"
        ></el-input>
      </el-form-item>
      <el-form-item label="邮箱" prop="email">
        <el-input v-model="formModel.email" placeholder="请输入邮箱"></el-input>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" :loading="loading" @click="onSubmit"
          >更新信息</el-button
        >
      </el-form-item>
    </el-form>
  </el-card>
</template>

<style lang="scss" scoped>
.user-card {
  // max-width: 720px;
  width: 100%;
  height: 100%;
}

.card-header {
  font-size: 18px;
  font-weight: 600;
}
</style>
