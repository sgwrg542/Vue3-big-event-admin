<script setup>
import { ref, watch } from 'vue'
import { useUserStore } from '@/stores'
import { userUploadAvatarService } from '@/api/article'
import { ElMessage } from 'element-plus'
import defaultAvatar from '@/assets/default.png'

const userStore = useUserStore()
const loading = ref(false)
const avatarUrl = ref(defaultAvatar)
const selectedFile = ref(null)
const selectedPreviewUrl = ref('')

watch(
  () => userStore.user.user_pic,
  (pic) => {
    avatarUrl.value = pic || defaultAvatar
  },
  { immediate: true }
)

const onFileChange = (file) => {
  const rawFile = file?.raw || file
  if (!rawFile) return false

  if (!rawFile.type?.startsWith('image/')) {
    ElMessage.error('请选择图片文件')
    return false
  }

  selectedFile.value = rawFile
  const reader = new FileReader()
  reader.onload = () => {
    selectedPreviewUrl.value = reader.result
  }
  reader.readAsDataURL(rawFile)
  return false
}

const onSubmit = async () => {
  if (!selectedFile.value) {
    ElMessage.warning('请先上传头像')
    return
  }

  const reader = new FileReader()
  reader.onload = async () => {
    loading.value = true
    try {
      const res = await userUploadAvatarService(reader.result)
      ElMessage.success(res.data.message || '头像更新成功')
      await userStore.getUser()
      selectedFile.value = null
      selectedPreviewUrl.value = ''
    } finally {
      loading.value = false
    }
  }
  reader.readAsDataURL(selectedFile.value)
}
</script>

<template>
  <el-card class="user-card">
    <template #header>
      <div class="card-header">
        <span>更换头像</span>
      </div>
    </template>

    <div class="avatar-wrap">
      <el-avatar :size="120" :src="selectedPreviewUrl || avatarUrl" />
      <p class="tips">支持 JPG、PNG、GIF 等图片，先上传头像，再点击提交更改</p>
      <div class="action-row">
        <el-upload
          :auto-upload="false"
          :show-file-list="false"
          :on-change="onFileChange"
        >
          <el-button type="primary">上传头像</el-button>
        </el-upload>
        <el-button
          type="success"
          :loading="loading"
          :disabled="!selectedFile"
          @click="onSubmit"
        >
          提交更改
        </el-button>
      </div>
    </div>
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

.avatar-wrap {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 12px;
}

.action-row {
  display: flex;
  gap: 12px;
  align-items: center;
}

.tips {
  color: #666;
  margin: 0;
}
</style>
