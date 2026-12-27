<template>
  <div id="homePage">
    <!-- 顶部发现与检索栏 -->
    <section class="gallery-hero">
      <div class="hero-copy">
        <h1 class="hero-title">探索与汇聚视觉灵感</h1>
        <p class="hero-subtitle">支持关键词、分类、标签与色调检索的智能协同图库</p>
      </div>
      <div class="search-bar">
        <a-input-search
          v-model:value="searchParams.searchText"
          placeholder="搜索图片名称、简介或关键词"
          enter-button="搜索"
          size="large"
          allow-clear
          @search="doSearch"
        />
      </div>
    </section>

    <!-- 分类与标签筛选栏 -->
    <section class="filter-panel">
      <div class="category-tabs">
        <a-tabs v-model:active-key="selectedCategory" @change="doSearch">
          <a-tab-pane key="all" tab="全部" />
          <a-tab-pane v-for="category in categoryList" :tab="category" :key="category" />
        </a-tabs>
      </div>
      <div class="tag-bar">
        <span class="tag-label">标签</span>
        <a-space :size="[8, 8]" wrap>
          <a-checkable-tag
            v-for="(tag, index) in tagList"
            :key="tag"
            v-model:checked="selectedTagList[index]"
            class="filter-tag"
            @change="doSearch"
          >
            {{ tag }}
          </a-checkable-tag>
        </a-space>
      </div>
    </section>

    <!-- 图片列表 -->
    <PictureList :dataList="dataList" :loading="loading" />

    <!-- 分页 -->
    <div class="pagination-wrap">
      <a-pagination
        v-model:current="searchParams.current"
        v-model:pageSize="searchParams.pageSize"
        :total="total"
        show-less-items
        @change="onPageChange"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted, reactive, ref } from 'vue'
import {
  listPictureTagCategoryUsingGet,
  listPictureVoByPageUsingPost,
} from '@/api/pictureController.ts'
import { message } from 'ant-design-vue'
import PictureList from '@/components/PictureList.vue'

// 定义数据
const dataList = ref<API.PictureVO[]>([])
const total = ref(0)
const loading = ref(true)

// 搜索条件
const searchParams = reactive<API.PictureQueryRequest>({
  current: 1,
  pageSize: 12,
  sortField: 'createTime',
  sortOrder: 'descend',
})

// 获取数据
const fetchData = async () => {
  loading.value = true
  // 转换搜索参数
  const params = {
    ...searchParams,
    tags: [] as string[],
  }
  if (selectedCategory.value !== 'all') {
    params.category = selectedCategory.value
  }
  selectedTagList.value.forEach((useTag, index) => {
    if (useTag) {
      params.tags.push(tagList.value[index])
    }
  })
  try {
    const res = await listPictureVoByPageUsingPost(params)
    if (res.data.code === 0 && res.data.data) {
      dataList.value = res.data.data.records ?? []
      total.value = res.data.data.total ?? 0
    } else {
      message.error('获取数据失败，' + res.data.message)
    }
  } catch (e: any) {
    message.error('无法连接后端服务，请确认后端已启动（localhost:8123）')
  } finally {
    loading.value = false
  }
}

// 页面加载时获取数据，请求一次
onMounted(() => {
  fetchData()
})

// 分页参数
const onPageChange = (page: number, pageSize: number) => {
  searchParams.current = page
  searchParams.pageSize = pageSize
  fetchData()
}

// 搜索
const doSearch = () => {
  // 重置搜索条件
  searchParams.current = 1
  fetchData()
}

// 标签和分类列表
const categoryList = ref<string[]>([])
const selectedCategory = ref<string>('all')
const tagList = ref<string[]>([])
const selectedTagList = ref<boolean[]>([])

/**
 * 获取标签和分类选项
 */
const getTagCategoryOptions = async () => {
  try {
    const res = await listPictureTagCategoryUsingGet()
    if (res.data.code === 0 && res.data.data) {
      tagList.value = res.data.data.tagList ?? []
      categoryList.value = res.data.data.categoryList ?? []
    } else {
      message.error('获取标签分类列表失败，' + res.data.message)
    }
  } catch (e) {
    // 后端未启动时静默降级，避免页面报错
  }
}

onMounted(() => {
  getTagCategoryOptions()
})
</script>

<style scoped>
#homePage {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

#homePage .gallery-hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  padding: 24px 28px;
  background: var(--jx-bg-surface);
  border: 1px solid var(--jx-border);
  border-radius: var(--jx-radius-lg);
  box-shadow: var(--jx-shadow-xs);
}

#homePage .hero-copy {
  min-width: 0;
}

#homePage .hero-title {
  margin: 0 0 6px;
  font-size: 24px;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--jx-text-primary);
}

#homePage .hero-subtitle {
  margin: 0;
  font-size: 14px;
  color: var(--jx-text-secondary);
}

#homePage .search-bar {
  width: 100%;
  max-width: 440px;
  flex-shrink: 0;
}

#homePage .filter-panel {
  padding: 4px 20px 16px;
  background: var(--jx-bg-surface);
  border: 1px solid var(--jx-border);
  border-radius: var(--jx-radius-lg);
  box-shadow: var(--jx-shadow-xs);
}

#homePage .category-tabs :deep(.ant-tabs-nav) {
  margin-bottom: 12px;
}

#homePage .tag-bar {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

#homePage .tag-label {
  flex-shrink: 0;
  font-size: 13px;
  font-weight: 500;
  color: var(--jx-text-muted);
  line-height: 26px;
}

#homePage .filter-tag {
  padding: 2px 10px;
  border-radius: 999px;
  font-size: 13px;
  border: 1px solid var(--jx-border);
  background: var(--jx-bg-subtle);
  color: var(--jx-text-secondary);
  transition: all 0.18s ease;
}

#homePage .filter-tag:hover {
  border-color: var(--jx-primary-border);
  color: var(--jx-primary);
}

#homePage :deep(.ant-tag-checkable-checked.filter-tag) {
  background: var(--jx-primary);
  border-color: var(--jx-primary);
  color: #ffffff;
}

#homePage .pagination-wrap {
  display: flex;
  justify-content: flex-end;
}

@media (max-width: 900px) {
  #homePage .gallery-hero {
    flex-direction: column;
    align-items: stretch;
    padding: 20px;
  }

  #homePage .search-bar {
    max-width: none;
  }
}
</style>
