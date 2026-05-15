<template>
  <div class="app-layout">
    <!-- 顶部搜索栏 -->
    <header class="app-header">
      <div class="header-content">
        <h1 class="app-title">
          <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="#1890ff" stroke-width="2">
            <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" />
            <circle cx="12" cy="10" r="3" />
          </svg>
          地点标记地图
        </h1>
        <SearchBar
          :amap-instance="amapInstance"
          :map-instance="mapInstance"
          :current-city="currentCity"
          @place-selected="handlePlaceSelected"
          @city-change="handleCityChange"
        />
      </div>
    </header>

    <!-- 主内容区 -->
    <main class="app-main">
    <!-- 左侧面板 -->
    <aside class="sidebar">
      <PlacePanel
        :places="markedPlaces"
        @locate="handleLocate"
        @remove="handleRemove"
        @fit-view="handleFitView"
      />
    </aside>

      <!-- 地图区域 -->
      <div class="map-area">
        <MapView ref="mapViewRef" @map-ready="handleMapReady" @city-located="handleCityLocated" @map-click="handleMapClick" />
        <!-- 批量加载进度 -->
        <div v-if="isBatchLoading" class="batch-progress">
          <div class="progress-bar">
            <div class="progress-fill" :style="{ width: (batchProgress.current / batchProgress.total * 100) + '%' }"></div>
          </div>
          <span class="progress-text">正在加载景点: {{ batchProgress.current }} / {{ batchProgress.total }}</span>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import MapView from './components/MapView.vue'
import SearchBar from './components/SearchBar.vue'
import PlacePanel from './components/PlacePanel.vue'
import { wuhanAttractions } from './data/wuhanAttractions.js'

const mapViewRef = ref(null)
const amapInstance = ref(null)
const mapInstance = ref(null)
const currentCity = ref('') // 定位到的当前城市
const markedPlaces = ref([]) // { markerId, name, address, location, tel }
const isBatchLoading = ref(false)
const batchProgress = ref({ current: 0, total: 0 })

function handleMapReady({ AMap, map }) {
  amapInstance.value = AMap
  mapInstance.value = map
  // 地图加载完成后，自动加载武汉文旅景点
  setTimeout(() => {
    batchLoadAttractions()
  }, 1000)
}

function handleCityLocated(city) {
  currentCity.value = city
}

function handleCityChange(city) {
  currentCity.value = city
}

function handlePlaceSelected(place) {
  // 添加标记到地图
  const markerId = mapViewRef.value.addMarker(place)
  if (!markerId) return

  // 记录已标记地点
  markedPlaces.value.push({
    markerId,
    name: place.name,
    address: place.address,
    location: place.location,
    tel: place.tel || '',
  })

  // 定位到该地点
  mapViewRef.value.panTo(place.location, 15)
}

function handleMapClick(place) {
  // 地图点击添加标记（同 handlePlaceSelected 逻辑）
  const markerId = mapViewRef.value.addMarker(place)
  if (!markerId) return

  markedPlaces.value.push({
    markerId,
    name: place.name,
    address: place.address,
    location: place.location,
    tel: place.tel || '',
  })
}

function handleLocate(place) {
  mapViewRef.value.panTo(place.location, 15)
}

function handleRemove(markerId) {
  mapViewRef.value.removeMarker(markerId)
  markedPlaces.value = markedPlaces.value.filter((p) => p.markerId !== markerId)
  mapViewRef.value.refreshMarkerNumbers()
}

function handleFitView() {
  mapViewRef.value.fitView()
}

/**
 * 批量加载武汉文旅一卡通景点
 */
async function batchLoadAttractions() {
  if (!amapInstance.value || isBatchLoading.value) return
  isBatchLoading.value = true
  batchProgress.value = { current: 0, total: wuhanAttractions.length }

  const AMap = amapInstance.value
  const placeSearch = new AMap.PlaceSearch({
    pageSize: 1,
    extensions: 'all',
    city: '武汉',
    citylimit: true,
  })

  for (let i = 0; i < wuhanAttractions.length; i++) {
    const name = wuhanAttractions[i]
    batchProgress.value.current = i + 1

    try {
      const result = await searchPlacePromise(placeSearch, name)
      if (result && result.location) {
        // 检查是否已存在相同位置的标记
        const exists = markedPlaces.value.some(
          p => Math.abs(p.location[0] - result.location[0]) < 0.001 &&
               Math.abs(p.location[1] - result.location[1]) < 0.001
        )
        if (!exists) {
          const place = {
            name: result.name,
            address: result.address || '',
            location: [result.location.lng, result.location.lat],
            tel: result.tel || '',
          }
          const markerId = mapViewRef.value.addMarker(place)
          if (markerId) {
            markedPlaces.value.push({ markerId, ...place })
          }
        }
      }
    } catch (e) {
      console.warn(`搜索失败: ${name}`, e)
    }

    // 每5个景点暂停一下，避免请求过快
    if ((i + 1) % 5 === 0) {
      await sleep(500)
    }
  }

  isBatchLoading.value = false
  // 所有标记添加完成后，调整视野
  if (markedPlaces.value.length > 0) {
    mapViewRef.value.fitView()
  }
}

function searchPlacePromise(placeSearch, keyword) {
  return new Promise((resolve, reject) => {
    placeSearch.search(keyword, (status, result) => {
      if (status === 'complete' && result.poiList && result.poiList.pois.length > 0) {
        resolve(result.poiList.pois[0])
      } else {
        resolve(null)
      }
    })
  })
}

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms))
}
</script>

<style scoped>
.app-layout {
  display: flex;
  flex-direction: column;
  height: 100vh;
  overflow: hidden;
}

/* 顶部栏 */
.app-header {
  background: #fff;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
  padding: 12px 20px;
  flex-shrink: 0;
  z-index: 100;
}

.header-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 20px;
}

.app-title {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 18px;
  font-weight: 700;
  color: #333;
  white-space: nowrap;
  flex-shrink: 0;
}

/* 主内容区 */
.app-main {
  flex: 1;
  display: flex;
  overflow: hidden;
}

/* 侧边栏 */
.sidebar {
  width: 300px;
  flex-shrink: 0;
  padding: 12px;
  overflow: hidden;
}

/* 地图区域 */
.map-area {
  flex: 1;
  padding: 0 12px 12px 0;
  position: relative;
}

/* 批量加载进度 */
.batch-progress {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(255, 255, 255, 0.95);
  padding: 12px 20px;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.15);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  z-index: 100;
}

.progress-bar {
  width: 200px;
  height: 6px;
  background: #f0f0f0;
  border-radius: 3px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #1890ff;
  border-radius: 3px;
  transition: width 0.3s;
}

.progress-text {
  font-size: 13px;
  color: #666;
}
</style>
