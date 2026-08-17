<script setup>
import { artAddChannelService, artEditChannelService } from '@/api/article'
import { ref } from 'vue'

const dialogVisible = ref(false)
const formModel = ref({
  cate_name: '',
  cate_alias: ''
})

const getInitialFormModel = () => ({
  cate_name: '',
  cate_alias: ''
})

const resetForm = () => {
  formModel.value = getInitialFormModel()
  formRef.value?.clearValidate()
}

const open = async (row) => {
  dialogVisible.value = true
  if (row && typeof row === 'object') {
    formModel.value = {
      cate_name: row.cate_name || '',
      cate_alias: row.cate_alias || '',
      ...(row.id ? { id: row.id } : {})
    }
  } else {
    resetForm()
  }
  formRef.value?.clearValidate()
}
const rules = {
  cate_name: [
    { required: true, message: '请输入分类名称', trigger: 'blur' },
    {
      pattern: /^\S{1,10}$/,
      message: '分类名必须是1-10位的非空字符',
      trigger: 'blur'
    }
  ],
  cate_alias: [
    { required: true, message: '请输入分类别名', trigger: 'blur' },
    {
      pattern: /^[a-zA-Z0-9]{1,15}$/,
      message: '分类别名必须是1-15位的字母数字',
      trigger: 'blur'
    }
  ]
}
const formRef = ref()
const emit = defineEmits(['success'])
const onSubmit = async () => {
  await formRef.value.validate()
  if (formModel.value.id) {
    await artEditChannelService(formModel.value)
  } else {
    await artAddChannelService(formModel.value)
  }
  ElMessage({
    type: 'success',
    message: '操作成功'
  })
  dialogVisible.value = false
  resetForm()
  emit('success')
}

const onCancel = () => {
  dialogVisible.value = false
  resetForm()
}

defineExpose({
  open
})
</script>

<template>
  <el-dialog
    :title="formModel.id ? '编辑分类' : '添加分类'"
    v-model="dialogVisible"
    width="30%"
    @closed="resetForm"
  >
    <el-form
      ref="formRef"
      :rules="rules"
      :model="formModel"
      label-width="100px"
      style="padding-right: 30px"
    >
      <el-form-item label="分类名称" prop="cate_name">
        <el-input
          v-model="formModel.cate_name"
          placeholder="请输入分类名称"
        ></el-input>
      </el-form-item>
      <el-form-item label="分类别名" prop="cate_alias">
        <el-input
          v-model="formModel.cate_alias"
          placeholder="请输入分类别名"
        ></el-input>
      </el-form-item>
    </el-form>
    <template #footer>
      <span class="dialog-footer">
        <el-button @click="onCancel">取消</el-button>
        <el-button type="primary" @click="onSubmit"> 确认 </el-button>
      </span>
    </template>
  </el-dialog>
</template>
