<template>
  <div class="picture-list">
    <!-- 图片列表 -->
    <a-list
      :grid="{ gutter: 20, xs: 1, sm: 2, md: 3, lg: 4, xl: 4, xxl: 5 }"
      :data-source="dataList"
      :loading="loading"
    >
      <template #renderItem="{ item: picture }">
        <a-list-item class="picture-item">
          <!-- 单张图片 -->
          <a-card hoverable class="picture-card" @click="doClickPicture(picture)">
            <template #cover>
              <div class="picture-cover-wrap">
                <img
                  class="picture-cover"
                  :alt="picture.name"
                  :src="picture.thumbnailUrl ?? picture.url"
                />
              </div>
            </template>
            <a-card-meta :title="picture.name">
              <template #description>
                <div class="picture-tags">
                  <span class="tag-pill tag-category">
                    {{ picture.category ?? '默认' }}
                  </span>
                  <span
                    v-for="tag in (picture.tags ?? []).slice(0, 3)"
                    :key="tag"
                    class="tag-pill tag-item"
                  >
                    {{ tag }}
                  </span>
                </div>
              </template>
            </a-card-meta>
            <template v-if="showOp" #actions>
              <ShareAltOutlined @click="(e) => doShare(picture, e)" />
              <SearchOutlined @click="(e) => doSearch(picture, e)" />
              <EditOutlined v-if="canEdit" @click="(e) => doEdit(picture, e)" />
              <DeleteOutlined v-if="canDelete" @click="(e) => doDelete(picture, e)" />
            </template>
          </a-card>
        </a-list-item>
      </template>
    </a-list>
    <ShareModal ref="shareModalRef" :link="shareLink" />
  </div>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'
import {
  DeleteOutlined,
  EditOutlined,
  SearchOutlined,
  ShareAltOutlined,
} from '@ant-design/icons-vue'
import { deletePictureUsingPost } from '@/api/pictureController.ts'
import { message } from 'ant-design-vue'
import ShareModal from '@/components/ShareModal.vue'
import { ref } from 'vue'

interface Props {
  dataList?: API.PictureVO[]
  loading?: boolean
  showOp?: boolean
  canEdit?: boolean
  canDelete?: boolean
  onReload?: () => void
}

const props = withDefaults(defineProps<Props>(), {
  dataList: () => [],
  loading: false,
  showOp: false,
  canEdit: false,
  canDelete: false,
})

const router = useRouter()
// 跳转至图片详情页
const doClickPicture = (picture: API.PictureVO) => {
  router.push({
    path: `/picture/${picture.id}`,
  })
}

// 搜索
const doSearch = (picture, e) => {
  // 阻止冒泡
  e.stopPropagation()
  // 打开新的页面
  window.open(`/search_picture?pictureId=${picture.id}`)
}

// 编辑
const doEdit = (picture, e) => {
  // 阻止冒泡
  e.stopPropagation()
  // 跳转时一定要携带 spaceId
  router.push({
    path: '/add_picture',
    query: {
      id: picture.id,
      spaceId: picture.spaceId,
    },
  })
}

// 删除数据
const doDelete = async (picture, e) => {
  // 阻止冒泡
  e.stopPropagation()
  const id = picture.id
  if (!id) {
    return
  }
  const res = await deletePictureUsingPost({ id })
  if (res.data.code === 0) {
    message.success('删除成功')
    props.onReload?.()
  } else {
    message.error('删除失败')
  }
}

// ----- 分享操作 ----
const shareModalRef = ref()
// 分享链接
const shareLink = ref<string>()
// 分享
const doShare = (picture, e) => {
  // 阻止冒泡
  e.stopPropagation()
  shareLink.value = `${window.location.protocol}//${window.location.host}/picture/${picture.id}`
  if (shareModalRef.value) {
    shareModalRef.value.openModal()
  }
}
</script>

<style scoped>
.picture-list .picture-item {
  padding: 0;
}

.picture-list .picture-card {
  overflow: hidden;
  border-radius: 14px;
  border: 1px solid var(--jx-border);
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.picture-list .picture-card:hover {
  border-color: var(--jx-primary-border);
  box-shadow: var(--jx-shadow-sm);
}

.picture-list .picture-cover-wrap {
  height: 204px;
  overflow: hidden;
  background: var(--jx-bg-subtle);
}

.picture-list .picture-cover {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.3s ease;
}

.picture-list .picture-card:hover .picture-cover {
  transform: scale(1.035);
}

.picture-list :deep(.ant-card-body) {
  padding: 14px 16px;
}

.picture-list :deep(.ant-card-meta-title) {
  font-size: 15px;
  font-weight: 600;
  color: var(--jx-text-primary);
  margin-bottom: 8px;
}

.picture-list .picture-tags {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: nowrap;
  overflow: hidden;
}

.picture-list .tag-pill {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 6px;
  font-size: 12px;
  line-height: 18px;
  white-space: nowrap;
}

.picture-list .tag-category {
  background: var(--jx-primary-soft);
  color: var(--jx-primary);
  font-weight: 500;
}

.picture-list .tag-item {
  background: var(--jx-bg-subtle);
  color: var(--jx-text-secondary);
}
</style>
