<template>
  <div ref="containerRef" class="map-container"></div>
</template>

<script setup>
import { ref, shallowRef, onMounted, onUnmounted, defineExpose } from 'vue'
import AMapLoader from '@amap/amap-jsapi-loader'

const containerRef = ref(null)
const map = shallowRef(null)
const AMapInstance = shallowRef(null)
const markers = shallowRef([]) // 已添加的 marker 列表

// 高德地图配置 - 请替换为你自己的 Key 和安全密钥
const AMAP_KEY = '1774ffb1521ede4fb957ee968b88ea7c'
const AMAP_SECURITY_CODE = '3c174cff73d7c4326ff51002c5a476e7'

const emit = defineEmits(['map-ready', 'city-located', 'map-click'])

onMounted(() => {
  initMap()
})

onUnmounted(() => {
  if (map.value) {
    map.value.destroy()
    map.value = null
  }
})

function initMap() {
  // 安全密钥配置
  window._AMapSecurityConfig = {
    securityJsCode: AMAP_SECURITY_CODE,
  }

  AMapLoader.load({
    key: AMAP_KEY,
    version: '2.0',
    plugins: [
      'AMap.Scale',
      'AMap.ToolBar',
      'AMap.PlaceSearch',
      'AMap.AutoComplete',
      'AMap.Geocoder',
      'AMap.Geolocation',
      'AMap.CitySearch',
    ],
  })
    .then((AMap) => {
      AMapInstance.value = AMap
      // 埋点标识
      AMap.getConfig().appname = 'amap-jsapi-skill'

      map.value = new AMap.Map(containerRef.value, {
        viewMode: '3D',
        zoom: 11,
        center: [116.397428, 39.90923],
        pitch: 30,
        mapStyle: 'amap://styles/fresh',
      })

      // 添加控件
      map.value.addControl(new AMap.Scale())
      map.value.addControl(
        new AMap.ToolBar({
          position: 'RT',
        })
      )

      map.value.on('complete', () => {
        emit('map-ready', { AMap, map: map.value })
        // 1. 先用 IP 定位获取所在城市（无需用户授权）
        getCityByIp(AMap)
        // 2. 再尝试浏览器精确定位到当前位置
        getCurrentPosition(AMap)
        // 3. 监听地图点击事件
        map.value.on('click', (e) => {
          handleMapClick(AMap, e.lnglat)
        })
      })
    })
    .catch((e) => {
      console.error('地图加载失败:', e)
    })
}

/**
 * 在地图上添加标记
 * @param {Object} place - 地点信息 { name, address, location: [lng, lat], tel }
 * @returns {string} markerId
 */
function addMarker(place) {
  if (!map.value || !AMapInstance.value) return null

  const AMap = AMapInstance.value
  const markerId = 'marker_' + Date.now()

  const marker = new AMap.Marker({
    position: place.location,
    title: place.name,
    extData: { markerId, place },
    // 带数字序号的标记样式
    content: `
      <div class="number-marker" style="background: #1890ff;">
        <span>${markers.value.length + 1}</span>
      </div>
    `,
    offset: new AMap.Pixel(-15, -15),
  })

  // 点击标记显示信息窗
  const infoWindow = new AMap.InfoWindow({
    content: `
      <div class="info-window">
        <h3>${place.name}</h3>
        <p>${place.address || ''}</p>
        ${place.tel ? `<p>电话: ${place.tel}</p>` : ''}
      </div>
    `,
    offset: new AMap.Pixel(0, -30),
  })

  marker.on('click', () => {
    infoWindow.open(map.value, marker.getPosition())
  })

  map.value.add(marker)
  markers.value.push(marker)

  return markerId
}

/**
 * 删除标记
 * @param {string} markerId
 */
function removeMarker(markerId) {
  if (!map.value) return
  const index = markers.value.findIndex((m) => m.getExtData().markerId === markerId)
  if (index !== -1) {
    map.value.remove(markers.value[index])
    markers.value.splice(index, 1)
  }
}

/**
 * 定位到指定坐标
 * @param {Array} location - [lng, lat]
 * @param {number} zoom - 缩放级别
 */
function panTo(location, zoom = 15) {
  if (!map.value) return
  map.value.setZoomAndCenter(zoom, location, false, 300)
}

/**
 * 自适应视窗包含所有标记
 */
function fitView() {
  if (!map.value || markers.value.length === 0) return
  map.value.setFitView(markers.value, false, [60, 60, 60, 60], 15)
}

/**
 * 获取已添加标记数量
 */
function getMarkerCount() {
  return markers.value.length
}

/**
 * 更新所有标记的序号
 */
/**
 * 通过 IP 定位获取所在城市（无需用户授权，速度快）
 */
function getCityByIp(AMap) {
  const citySearch = new AMap.CitySearch()
  citySearch.getLocalCity((status, result) => {
    if (status === 'complete' && result.info === 'OK') {
      const city = result.city || ''
      const bounds = result.bounds
      if (city) {
        // 将定位到的城市传给父组件，用于搜索限定
        emit('city-located', city)
      }
      if (bounds) {
        // 地图视野调整到城市范围
        map.value.setBounds(bounds)
      }
      console.log('IP定位城市:', city)
    } else {
      console.warn('IP定位失败:', result)
    }
  })
}

/**
 * 处理地图点击事件 — 逆地理编码获取地址后添加标记
 */
function handleMapClick(AMap, lnglat) {
  const geocoder = new AMap.Geocoder({ radius: 500 })
  geocoder.getAddress(lnglat, (status, result) => {
    let name = '标记点'
    let address = ''
    if (status === 'complete' && result.regeocode) {
      address = result.regeocode.formattedAddress || ''
      // 取简短地址作为名称
      const poi = result.regeocode.pois?.[0]
      if (poi) {
        name = poi.name
        address = poi.address || address
      } else {
        // 没有附近 POI，用格式化地址的前段
        const parts = address.split(';')
        name = parts[0].substring(0, 20)
      }
    }
    emit('map-click', {
      name,
      address,
      location: [lnglat.getLng(), lnglat.getLat()],
      tel: '',
    })
  })
}

/**
 * 获取当前位置并定位到地图中心（浏览器 GPS 定位，需用户授权）
 */
function getCurrentPosition(AMap) {
  const geolocation = new AMap.Geolocation({
    enableHighAccuracy: true, // 是否使用高精度定位
    timeout: 10000,           // 超过10秒后停止定位
    buttonPosition: 'LB',     // 定位按钮位置
    buttonOffset: new AMap.Pixel(10, 20),
    zoomToAccuracy: true,     // 定位成功后是否自动调整地图视野到定位点
    showCircle: true,         // 定位成功后显示定位精度圆
    circleOptions: {
      strokeColor: '#1890ff',
      strokeOpacity: 0.5,
      strokeWeight: 1,
      fillColor: '#1890ff',
      fillOpacity: 0.15,
    },
  })

  map.value.addControl(geolocation)

  geolocation.getCurrentPosition((status, result) => {
    if (status === 'complete') {
      console.log('定位成功:', result)
      // 定位成功，地图会自动调整到定位点（zoomToAccuracy: true）
    } else {
      console.warn('定位失败:', result)
      // 定位失败时保持 IP 定位的城市中心点
    }
  })
}

function refreshMarkerNumbers() {
  const AMap = AMapInstance.value
  if (!AMap) return
  markers.value.forEach((marker, index) => {
    marker.setContent(`
      <div class="number-marker" style="background: #1890ff;">
        <span>${index + 1}</span>
      </div>
    `)
  })
}

defineExpose({
  addMarker,
  removeMarker,
  panTo,
  fitView,
  getMarkerCount,
  refreshMarkerNumbers,
  map,
  AMapInstance,
})
</script>

<style scoped>
.map-container {
  width: 100%;
  height: 100%;
}

:deep(.number-marker) {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
  border: 2px solid #fff;
  cursor: pointer;
  transition: transform 0.2s;
}

:deep(.number-marker:hover) {
  transform: scale(1.15);
}

:deep(.info-window) {
  padding: 8px 12px;
}

:deep(.info-window h3) {
  margin: 0 0 6px 0;
  font-size: 15px;
  color: #333;
}

:deep(.info-window p) {
  margin: 2px 0;
  font-size: 13px;
  color: #666;
}
</style>
