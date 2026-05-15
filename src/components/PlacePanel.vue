<template>
  <div v-if="places.length > 0" class="place-panel">
    <div class="panel-header">
      <span class="panel-title">
        <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" />
          <circle cx="12" cy="10" r="3" />
        </svg>
        已标记 ({{ places.length }})
      </span>
      <span class="panel-actions">
        <button class="fit-view-btn" @click="$emit('fit-view')" title="适应所有标记">
          <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M8 3H5a2 2 0 0 0-2 2v3" />
            <path d="M21 8V5a2 2 0 0 0-2-2h-3" />
            <path d="M3 16v3a2 2 0 0 0 2 2h3" />
            <path d="M16 21h3a2 2 0 0 0 2-2v-3" />
          </svg>
        </button>
      </span>
    </div>

    <div class="panel-list">
      <div
        v-for="(place, index) in places"
        :key="place.markerId"
        class="place-item"
        @click="$emit('locate', place)"
      >
        <div class="place-index">{{ index + 1 }}</div>
        <div class="place-info">
          <div class="place-name">{{ place.name }}</div>
          <div class="place-addr">{{ place.address }}</div>
        </div>
        <button class="place-delete" @click.stop="$emit('remove', place.markerId)" title="删除标记">
          <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="6" x2="6" y2="18" />
            <line x1="6" y1="6" x2="18" y2="18" />
          </svg>
        </button>
      </div>
    </div>
  </div>

  <!-- 空状态 -->
  <div v-else class="place-panel-empty">
    <p>点击地图或搜索地点来添加标记</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  places: {
    type: Array,
    default: () => [],
  },
  amapInstance: {
    type: Object,
    default: null,
  },
  currentCity: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['locate', 'remove', 'fit-view'])
</script>

<style scoped>
.place-panel {
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  overflow: hidden;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 14px 10px;
  border-bottom: 1px solid #f0f0f0;
}

.panel-title {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  font-weight: 600;
  color: #333;
}

.fit-view-btn {
  background: none;
  border: none;
  color: #999;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  transition: all 0.2s;
}

.fit-view-btn:hover {
  background: #f0f0f0;
  color: #1890ff;
}

.panel-list {
  flex: 1;
  overflow-y: auto;
  padding: 6px 0;
}

.place-item {
  display: flex;
  align-items: center;
  padding: 10px 14px;
  cursor: pointer;
  transition: background 0.15s;
  gap: 10px;
}

.place-item:hover {
  background: #f7f9fc;
}

.place-index {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #1890ff;
  color: #fff;
  font-size: 12px;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.place-info {
  flex: 1;
  min-width: 0;
}

.place-name {
  font-size: 13px;
  color: #333;
  font-weight: 500;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.place-addr {
  font-size: 11px;
  color: #999;
  margin-top: 2px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.place-delete {
  flex-shrink: 0;
  background: none;
  border: none;
  color: #ccc;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  transition: all 0.2s;
  opacity: 0;
}

.place-item:hover .place-delete {
  opacity: 1;
}

.place-delete:hover {
  background: #fff1f0;
  color: #ff4d4f;
}

/* 空状态 */
.place-panel-empty {
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  padding: 20px;
}

.place-panel-empty p {
  margin-top: 12px;
  font-size: 13px;
  color: #bbb;
}
</style>
