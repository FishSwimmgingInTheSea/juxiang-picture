<template>
  <div id="pictureDetailPage">
    <a-row :gutter="[20, 20]">
      <!-- 图片预览 -->
      <a-col :sm="24" :md="15" :xl="17">
        <a-card class="preview-card" :bordered="true">
          <template #title>
            <span class="section-title">图片预览</span>
          </template>
          <div class="preview-stage">
            <a-image :src="picture.url" class="preview-image" />
          </div>
        </a-card>
      </a-col>
      <!-- 图片信息区域 -->
      <a-col :sm="24" :md="9" :xl="7">
        <a-card class="meta-card" :bordered="true">
          <template #title>
            <span class="section-title">图片信息</span>
          </template>
          <a-descriptions :column="1" size="small" class="meta-descriptions">
            <a-descriptions-item label="作者">
              <a-space>
                <a-avatar :size="24" :src="picture.user?.userAvatar" />
                <span>{{ picture.user?.userName }}</span>
              </a-space>
            </a-descriptions-item>
            <a-descriptions-item label="名称">
              {{ picture.name ?? '未命名' }}
            </a-descriptions-item>
            <a-descriptions-item label="简介">
              {{ picture.introduction ?? '-' }}
            </a-descriptions-item>
            <a-descriptions-item label="分类">
              <a-tag color="cyan">{{ picture.category ?? '默认' }}</a-tag>
            </a-descriptions-item>
            <a-descriptions-item label="标签">
              <a-space :size="[4, 4]" wrap>
                <a-tag v-for="tag in picture.tags" :key="tag">
                  {{ tag }}
                </a-tag>
              </a-space>
            </a-descriptions-item>
            <a-descriptions-item label="格式">
              {{ picture.picFormat ?? '-' }}
            </a-descriptions-item>
            <a-descriptions-item label="尺寸">
              {{ picture.picWidth ?? '-' }} × {{ picture.picHeight ?? '-' }}
            </a-descriptions-item>
            <a-descriptions-item label="宽高比">
              {{ picture.picScale ?? '-' }}
            </a-descriptions-item>
            <a-descriptions-item label="大小">
              {{ formatSize(picture.picSize) }}
            </a-descriptions-item>
            <a-descriptions-item label="主色调">
              <a-space>
                <span>{{ picture.picColor ?? '-' }}</span>
                <div
                  v-if="picture.picColor"
                  class="color-swatch"
                  :style="{
                    backgroundColor: toHexColor(picture.picColor),
                  }"
                />
              </a-space>
            </a-descriptions-item>
          </a-descriptions>

          <!-- 图片操作 -->
          <div class="action-group">
            <a-button type="primary" size="large" block @click="doDownload">
              免费下载
              <template #icon>
                <DownloadOutlined />
              </template>
            </a-button>
            <div class="secondary-actions">
              <a-button :icon="h(ShareAltOutlined)" type="primary" ghost @click="doShare">
                分享
              </a-button>
              <a-button v-if="canEdit" :icon="h(EditOutlined)" type="default" @click="doEdit">
                编辑
              </a-button>
              <a-button v-if="canDelete" :icon="h(DeleteOutlined)" danger @click="doDelete">
                删除
              </a-button>
            </div>
          </div>
        </a-card>
      </a-col>
    </a-row>
    <ShareModal ref="shareModalRef" :link="shareLink" />
  </div>
</template>

<script setup lang="ts">
import { computed, h, onMounted, ref } from 'vue'
import { deletePictureUsingPost, getPictureVoByIdUsingGet } from '@/api/pictureController.ts'
import { message } from 'ant-design-vue'
import {
  DeleteOutlined,
  DownloadOutlined,
  EditOutlined,
  ShareAltOutlined,
} from '@ant-design/icons-vue'
import { useRouter } from 'vue-router'
import { downloadImage, formatSize, toHexColor } from '@/utils'
import ShareModal from '@/components/ShareModal.vue'
import { SPACE_PERMISSION_ENUM } from '@/constants/space.ts'

interface Props {
  id: string | number
}

const props = defineProps<Props>()
const picture = ref<API.PictureVO>({})

// 通用权限检查函数
function createPermissionChecker(permission: string) {
  return computed(() => {
    return (picture.value.permissionList ?? []).includes(permission)
  })
}

// 定义权限检查
const canEdit = createPermissionChecker(SPACE_PERMISSION_ENUM.PICTURE_EDIT)
const canDelete = createPermissionChecker(SPACE_PERMISSION_ENUM.PICTURE_DELETE)

// 获取图片详情
const fetchPictureDetail = async () => {
  try {
    const res = await getPictureVoByIdUsingGet({
      id: props.id,
    })
    if (res.data.code === 0 && res.data.data) {
      picture.value = res.data.data
    } else {
      message.error('获取图片详情失败，' + res.data.message)
    }
  } catch (e: any) {
    message.error('获取图片详情失败：' + e.message)
  }
}

onMounted(() => {
  fetchPictureDetail()
})

const router = useRouter()

// 编辑
const doEdit = () => {
  router.push({
    path: '/add_picture',
    query: {
      id: picture.value.id,
      spaceId: picture.value.spaceId,
    },
  })
}

// 删除数据
const doDelete = async () => {
  const id = picture.value.id
  if (!id) {
    return
  }
  const res = await deletePictureUsingPost({ id })
  if (res.data.code === 0) {
    message.success('删除成功')
  } else {
    message.error('删除失败')
  }
}

// 下载图片
const doDownload = () => {
  downloadImage(picture.value.url)
}

// ----- 分享操作 ----
const shareModalRef = ref()
// 分享链接
const shareLink = ref<string>()
// 分享
const doShare = () => {
  shareLink.value = `${window.location.protocol}//${window.location.host}/picture/${picture.value.id}`
  if (shareModalRef.value) {
    shareModalRef.value.openModal()
  }
}
</script>

<style scoped>
#pictureDetailPage {
  margin-bottom: 16px;
}

#pictureDetailPage .section-title {
  font-weight: 600;
  color: var(--jx-text-primary);
}

#pictureDetailPage .preview-stage {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 460px;
  padding: 20px;
  background: var(--jx-bg-subtle);
  border-radius: 12px;
}

#pictureDetailPage :deep(.preview-image) {
  max-height: 600px;
  object-fit: contain;
  border-radius: 8px;
}

#pictureDetailPage .color-swatch {
  width: 18px;
  height: 18px;
  border-radius: 5px;
  border: 1px solid rgba(0, 0, 0, 0.12);
}

#pictureDetailPage .action-group {
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid var(--jx-border);
  display: flex;
  flex-direction: column;
  gap: 10px;
}

#pictureDetailPage .secondary-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
</style>
