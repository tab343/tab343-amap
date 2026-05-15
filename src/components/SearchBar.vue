<template>
  <div class="search-bar">
    <div class="search-input-wrapper">
      <svg class="search-icon" viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="11" cy="11" r="8" />
        <path d="M21 21l-4.35-4.35" />
      </svg>
      <input
        ref="inputRef"
        v-model="keyword"
        type="text"
        class="search-input"
        :placeholder="inputPlaceholder"
        @keydown.enter="doSearch"
        @focus="showHistory = searchHistory.length > 0 && keyword === ''"
      />
      <button v-if="keyword" class="clear-btn" @click="clearInput">&times;</button>
      <button class="search-btn" @click="doSearch">搜索</button>
      <!-- 当前城市按钮 -->
      <button class="city-btn" @click.stop="toggleCityPicker">
        <span class="city-name">{{ displayCity }}</span>
        <svg class="city-arrow" viewBox="0 0 24 24" width="12" height="12" fill="none" stroke="currentColor" stroke-width="2">
          <polyline points="6 9 12 15 18 9" />
        </svg>
      </button>
    </div>

    <!-- 城市选择面板 -->
    <div v-if="showCityPicker" class="dropdown city-picker">
      <div class="city-picker-header">
        <span>当前城市：{{ props.currentCity || '全国' }}</span>
        <button class="city-close" @click="showCityPicker = false">&times;</button>
      </div>
      <div class="city-hot">
        <span
          v-for="city in hotCities"
          :key="city"
          class="city-tag"
          :class="{ active: (props.currentCity || '全国') === city }"
          @click="selectCity(city)"
        >{{ city }}</span>
      </div>
      <div class="city-all-header">更多城市</div>
      <div class="city-all">
        <span
          v-for="city in allCities"
          :key="city"
          class="city-tag"
          :class="{ active: props.currentCity === city }"
          @click="selectCity(city)"
        >{{ city }}</span>
      </div>
    </div>

    <!-- 搜索结果下拉列表 -->
    <div v-if="searchResults.length > 0" class="dropdown results-dropdown">
      <div class="dropdown-header">搜索结果 (点击选择标记)</div>
      <div
        v-for="(item, index) in searchResults"
        :key="index"
        class="dropdown-item result-item"
        @click="selectPlace(item)"
      >
        <div class="result-icon">
          <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="#1890ff" stroke-width="2">
            <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" />
            <circle cx="12" cy="10" r="3" />
          </svg>
        </div>
        <div class="result-content">
          <div class="result-name">{{ item.name }}</div>
          <div class="result-addr">{{ item.address || item.cityname + item.adname }}</div>
        </div>
        <span class="result-add-btn">+标记</span>
      </div>
    </div>

    <!-- 搜索历史 -->
    <div v-else-if="showHistory && searchHistory.length > 0" class="dropdown history-dropdown">
      <div class="dropdown-header">
        <span>搜索历史</span>
        <span class="clear-history" @click="clearHistory">清空</span>
      </div>
      <div
        v-for="(item, index) in searchHistory"
        :key="index"
        class="dropdown-item history-item"
        @click="useHistory(item)"
      >
        <svg class="history-icon" viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="#999" stroke-width="2">
          <circle cx="12" cy="12" r="10" />
          <polyline points="12 6 12 12 16 14" />
        </svg>
        <span>{{ item }}</span>
      </div>
    </div>

    <!-- 搜索中提示 -->
    <div v-if="searching" class="searching-tip">
      <svg class="spin-icon" viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="#1890ff" stroke-width="2">
        <path d="M21 12a9 9 0 1 1-6.219-8.56" />
      </svg>
      搜索中...
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({
  amapInstance: { type: Object, default: null },
  mapInstance: { type: Object, default: null },
  currentCity: { type: String, default: '' },
})

const emit = defineEmits(['place-selected', 'city-change'])

const inputRef = ref(null)
const keyword = ref('')
const searchResults = ref([])
const searchHistory = ref([])
const showHistory = ref(false)
const searching = ref(false)
const showCityPicker = ref(false)
let placeSearch = null

// 常用城市列表
const hotCities = [
  '全国', '北京', '天津', '沈阳', '大连', '上海', '南京', '苏州', '杭州', '青岛', '郑州', '武汉',
  '长沙', '广州', '深圳', '重庆', '成都', '西安', '香港', '澳门',
]
const allCities = [
  '北京', '上海', '广州', '深圳', '杭州', '南京', '武汉', '成都', '重庆', '西安',
  '天津', '苏州', '郑州', '长沙', '青岛', '大连', '沈阳', '宁波', '无锡', '佛山',
  '东莞', '厦门', '福州', '济南', '合肥', '昆明', '哈尔滨', '长春', '石家庄', '南昌',
]

// 输入框占位文本：有定位城市时提示搜索范围
const inputPlaceholder = computed(() => {
  return props.currentCity
    ? `在 ${props.currentCity} 搜索地点...`
    : '搜索地点名称...'
})

// 按钮上显示的城市名
const displayCity = computed(() => {
  return props.currentCity || '全国'
})

const HISTORY_KEY = 'amap_search_history'

// 从 localStorage 加载搜索历史
onMounted(() => {
  const saved = localStorage.getItem(HISTORY_KEY)
  if (saved) {
    try {
      searchHistory.value = JSON.parse(saved)
    } catch {
      searchHistory.value = []
    }
  }
})

// 点击外部关闭下拉
onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})
onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
})

function handleClickOutside(e) {
  const target = e.target
  if (!target.closest('.search-bar')) {
    searchResults.value = []
    showHistory.value = false
    showCityPicker.value = false
  }
}

function doSearch() {
  const kw = keyword.value.trim()
  if (!kw) return

  // 每次搜索前重新初始化 PlaceSearch，确保使用最新的城市配置
  initPlaceSearch()

  // 添加到历史
  addHistory(kw)

  // 执行搜索
  searching.value = true
  searchResults.value = []
  showHistory.value = false

  // 如果有城市限定，将城市名拼入关键词，确保搜索结果限定在该城市
  const searchKeyword = props.currentCity ? `${props.currentCity}${kw}` : kw

  // 调试日志
  console.log('搜索关键词:', searchKeyword, '| 城市限定:', props.currentCity || '全国')

  placeSearch.search(searchKeyword, (status, result) => {
    searching.value = false
    if (status === 'complete' && result.poiList) {
      let pois = result.poiList.pois.map((poi) => ({
        name: poi.name,
        address: poi.address,
        cityname: poi.cityname || '',
        adname: poi.adname || '',
        location: poi.location ? [poi.location.lng, poi.location.lat] : null,
        tel: poi.tel || '',
        type: poi.type || '',
      }))
      // 二次过滤：如果有限定城市，确保只保留该城市的 POI
      // 注意：高德 API 的 citylimit 对某些知名 POI 不严格，cityname 字段也不可靠
      if (props.currentCity) {
        const targetCity = normalizeCity(props.currentCity)
        console.log('目标城市:', targetCity, '过滤前数量:', pois.length)
        pois = pois.filter((poi) => {
          const poiAddr = (poi.address || '').toLowerCase()
          const poiName = (poi.name || '').toLowerCase()
          const cityLower = targetCity.toLowerCase()

          // 1. 地址中包含城市名
          if (poiAddr.includes(cityLower)) return true
          // 2. 名称中包含城市名
          if (poiName.includes(cityLower)) return true
          // 3. 排除名称中明确包含其他城市名的 POI（如"厦门软件园基地"）
          const otherCities = ['厦门', '北京', '上海', '广州', '深圳', '杭州',
            '南京', '成都', '重庆', '西安', '天津', '苏州', '青岛', '大连']
          for (const oc of otherCities) {
            if (oc !== targetCity && (poiName.includes(oc) || poiAddr.includes(oc))) {
              console.log('排除非本地POI:', poi.name, '(含:', oc, ')')
              return false
            }
          }
          return true
        })
        console.log('过滤后数量:', pois.length)
      }
      searchResults.value = pois
    } else {
      searchResults.value = []
    }
  })
}

// 监听定位城市变化，重新初始化 PlaceSearch
watch(() => props.currentCity, (newCity, oldCity) => {
  console.log('城市变化:', oldCity, '->', newCity)
  // 城市变化时重置 placeSearch，下次搜索会用新城市
  placeSearch = null
})

function initPlaceSearch() {
  if (!props.amapInstance) return
  const AMap = props.amapInstance
  // 如果城市变化或首次初始化，创建新的 PlaceSearch 实例
  if (!placeSearch) {
    const city = props.currentCity || undefined
    const useCityLimit = !!props.currentCity
    console.log('创建 PlaceSearch, city:', city, 'citylimit:', useCityLimit)
    placeSearch = new AMap.PlaceSearch({
      pageSize: 10,
      pageIndex: 1,
      extensions: 'all',
      // 如果有定位城市，设置城市搜索范围
      city: city,
      citylimit: useCityLimit, // 有城市时限制在城市内搜索
    })
  }
}

function selectPlace(item) {
  if (!item.location) return
  emit('place-selected', item)
  searchResults.value = []
  keyword.value = ''
}

function addHistory(kw) {
  const idx = searchHistory.value.indexOf(kw)
  if (idx !== -1) searchHistory.value.splice(idx, 1)
  searchHistory.value.unshift(kw)
  if (searchHistory.value.length > 10) searchHistory.value.pop()
  localStorage.setItem(HISTORY_KEY, JSON.stringify(searchHistory.value))
}

function useHistory(item) {
  keyword.value = item
  showHistory.value = false
  doSearch()
}

function clearHistory() {
  searchHistory.value = []
  localStorage.removeItem(HISTORY_KEY)
}

function clearInput() {
  keyword.value = ''
  searchResults.value = []
  showHistory.value = searchHistory.value.length > 0
  inputRef.value?.focus()
}

/**
 * 统一城市名格式（去掉"市"字，方便比对）
 */
function normalizeCity(city) {
  return (city || '').replace(/市$/, '').trim()
}

function toggleCityPicker() {
  showCityPicker.value = !showCityPicker.value
}

function selectCity(city) {
  const newCity = city === '全国' ? '' : city
  emit('city-change', newCity)
  showCityPicker.value = false
  // 重置搜索实例，下次搜索使用新城市
  placeSearch = null
  console.log('手动切换城市:', newCity || '全国')
}
</script>

<style scoped>
.search-bar {
  position: relative;
  z-index: 100;
}

.search-input-wrapper {
  display: flex;
  align-items: center;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  padding: 0 4px 0 12px;
  height: 44px;
}

.search-icon {
  flex-shrink: 0;
  color: #999;
}

.search-input {
  flex: 1;
  border: none;
  outline: none;
  font-size: 14px;
  padding: 0 8px;
  color: #333;
  background: transparent;
  height: 100%;
}

.search-input::placeholder {
  color: #bbb;
}

.clear-btn {
  background: none;
  border: none;
  font-size: 18px;
  color: #999;
  cursor: pointer;
  padding: 0 4px;
  line-height: 1;
}

.clear-btn:hover {
  color: #666;
}

.search-btn {
  flex-shrink: 0;
  background: #1890ff;
  color: #fff;
  border: none;
  border-radius: 6px;
  padding: 0 16px;
  height: 32px;
  font-size: 13px;
  cursor: pointer;
  transition: background 0.2s;
}

.search-btn:hover {
  background: #40a9ff;
}

/* 城市按钮 */
.city-btn {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 2px;
  background: #f0f5ff;
  color: #1890ff;
  border: none;
  border-radius: 6px;
  padding: 0 10px;
  height: 32px;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
  margin-left: 4px;
}

.city-btn:hover {
  background: #e0ecff;
}

.city-name {
  font-weight: 500;
}

.city-arrow {
  transition: transform 0.2s;
}

/* 城市选择面板 */
.city-picker {
  padding: 12px 14px;
  width: 340px;
}

.city-picker-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 14px;
  color: #333;
  font-weight: 500;
  margin-bottom: 12px;
}

.city-close {
  background: none;
  border: none;
  font-size: 20px;
  color: #999;
  cursor: pointer;
  line-height: 1;
  padding: 0 2px;
}

.city-close:hover {
  color: #666;
}

.city-hot {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 14px;
  padding-bottom: 14px;
  border-bottom: 1px solid #f0f0f0;
}

.city-all-header {
  font-size: 12px;
  color: #999;
  margin-bottom: 10px;
}

.city-all {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.city-tag {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 4px;
  font-size: 13px;
  color: #555;
  background: #f5f5f5;
  cursor: pointer;
  transition: all 0.15s;
  user-select: none;
}

.city-tag:hover {
  background: #e6f7ff;
  color: #1890ff;
}

.city-tag.active {
  background: #1890ff;
  color: #fff;
}

/* 下拉菜单通用样式 */
.dropdown {
  position: absolute;
  top: 50px;
  left: 0;
  right: 0;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
  max-height: 360px;
  overflow-y: auto;
  z-index: 200;
}

.dropdown-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 14px 6px;
  font-size: 12px;
  color: #999;
  border-bottom: 1px solid #f0f0f0;
}

.clear-history {
  cursor: pointer;
  color: #1890ff;
}

.clear-history:hover {
  color: #40a9ff;
}

.dropdown-item {
  display: flex;
  align-items: center;
  padding: 10px 14px;
  cursor: pointer;
  transition: background 0.15s;
}

.dropdown-item:hover {
  background: #f7f9fc;
}

/* 搜索结果项 */
.result-item {
  gap: 10px;
}

.result-icon {
  flex-shrink: 0;
  margin-top: 2px;
}

.result-content {
  flex: 1;
  min-width: 0;
}

.result-name {
  font-size: 14px;
  color: #333;
  font-weight: 500;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.result-addr {
  font-size: 12px;
  color: #999;
  margin-top: 2px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.result-add-btn {
  flex-shrink: 0;
  font-size: 12px;
  color: #1890ff;
  background: #e6f7ff;
  padding: 2px 8px;
  border-radius: 4px;
  transition: all 0.2s;
}

.result-add-btn:hover {
  background: #1890ff;
  color: #fff;
}

/* 搜索历史项 */
.history-item {
  gap: 8px;
  font-size: 13px;
  color: #666;
}

.history-icon {
  flex-shrink: 0;
}

/* 搜索中提示 */
.searching-tip {
  position: absolute;
  top: 50px;
  left: 0;
  right: 0;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
  padding: 12px 14px;
  font-size: 13px;
  color: #999;
  display: flex;
  align-items: center;
  gap: 6px;
}

.spin-icon {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
</style>
