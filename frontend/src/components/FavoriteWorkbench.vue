<template>
  <div class="favorite-workbench">
    <!-- 工作台头部 -->
    <div class="workbench-header">
      <div class="header-title">
        <el-icon :size="18" class="text-yellow-400"><StarFilled /></el-icon>
        <h3 class="section-title">节点收藏工作台</h3>
        <el-tag type="warning" size="small" effect="dark">收藏 {{ store.favoritesCount }}</el-tag>
      </div>
      <div class="header-actions">
        <el-button
          v-if="store.favoritesCount > 0"
          type="danger"
          size="small"
          plain
          @click="handleClearAll"
        >
          清空收藏
        </el-button>
      </div>
    </div>

    <!-- 空状态 -->
    <div v-if="store.favoritesCount === 0" class="empty-state">
      <el-empty description="还没有收藏的节点">
        <template #image>
          <el-icon :size="64" class="text-slate-600"><Star /></el-icon>
        </template>
        <p class="empty-tip">在左侧节点树中点击 ☆ 图标，将常用变量节点加入收藏</p>
      </el-empty>
    </div>

    <!-- 收藏卡片网格 -->
    <div v-else class="favorite-grid">
      <div
        v-for="(node, index) in store.favoriteNodes"
        :key="node.id"
        class="favorite-card"
        :style="{ borderLeftColor: palette[index % palette.length] }"
      >
        <!-- 卡片头部 -->
        <div class="card-header">
          <div class="card-title">
            <el-icon class="text-green-400"><DataLine /></el-icon>
            <span class="card-name">{{ node.name }}</span>
          </div>
          <el-tooltip :content="isFavorite(node.id) ? '取消收藏' : '加入收藏'" placement="top">
            <el-icon
              class="star-btn"
              :class="isFavorite(node.id) ? 'star-active' : 'star-idle'"
              @click="handleToggleFavorite(node)"
            >
              <StarFilled v-if="isFavorite(node.id)" />
              <Star v-else />
            </el-icon>
          </el-tooltip>
        </div>

        <p v-if="node.description" class="card-desc">{{ node.description }}</p>

        <!-- 实时值 -->
        <div class="card-value-row">
          <span class="card-value" :class="valueColorClass(node)">
            {{ formatValue(node) }}
            <span v-if="node.unit" class="card-unit">{{ node.unit }}</span>
          </span>
          <el-tag
            :type="qualityTagType(currentQuality(node))"
            size="small"
            effect="dark"
            class="quality-tag"
          >
            <span class="quality-dot" :class="qualityDotClass(currentQuality(node))"></span>
            {{ currentQuality(node) }}
          </el-tag>
        </div>

        <!-- 趋势区域 -->
        <div v-if="isNumeric(node)" class="card-trend">
          <v-chart :option="buildSparklineOption(node, palette[index % palette.length])" autoresize class="sparkline" />
          <div class="trend-stats">
            <div class="stat-item">
              <span class="stat-label">最小</span>
              <span class="stat-value text-cyan-300">{{ trendStats(node).min }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">最大</span>
              <span class="stat-value text-orange-300">{{ trendStats(node).max }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">平均</span>
              <span class="stat-value text-emerald-300">{{ trendStats(node).avg }}</span>
            </div>
          </div>
        </div>
        <div v-else class="card-trend boolean-trend">
          <div class="boolean-indicator" :class="booleanValue(node) ? 'bool-on' : 'bool-off'">
            <el-icon :size="20">
              <CircleCheckFilled v-if="booleanValue(node)" />
              <CircleCloseFilled v-else />
            </el-icon>
            <span>{{ booleanValue(node) ? 'ON' : 'OFF' }}</span>
          </div>
        </div>

        <!-- 底部信息 -->
        <div class="card-footer">
          <el-tag size="small" type="info" effect="plain">{{ node.dataType }}</el-tag>
          <span class="update-time">{{ formatTime(lastUpdate(node)) }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import VChart from 'vue-echarts'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart } from 'echarts/charts'
import { GridComponent, TooltipComponent } from 'echarts/components'
import { StarFilled, Star, DataLine, CircleCheckFilled, CircleCloseFilled } from '@element-plus/icons-vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { useOpcuaStore } from '../store/opcua'
import type { OPCUANode } from '../types'

use([CanvasRenderer, LineChart, GridComponent, TooltipComponent])

const store = useOpcuaStore()

const palette = ['#67c23a', '#06b6d4', '#60a5fa', '#a78bfa', '#f472b6', '#fb923c', '#34d399', '#facc15']

function isFavorite(nodeId: string): boolean {
  return store.isFavorite(nodeId)
}

function isNumeric(node: OPCUANode): boolean {
  return node.dataType === 'Double' || node.dataType === 'Int32' || node.dataType === 'Float'
}

function booleanValue(node: OPCUANode): boolean {
  return node.value === true || node.value === 'true'
}

// 当前实时值
function currentValue(node: OPCUANode): number | boolean | string | undefined {
  const data = store.realTimeData.get(node.id)
  if (data) return data.value
  return node.value
}

function currentQuality(node: OPCUANode): 'Good' | 'Bad' | 'Uncertain' | 'Unknown' {
  const data = store.realTimeData.get(node.id)
  if (data) return data.quality
  return node.quality ?? 'Unknown'
}

function formatValue(node: OPCUANode): string {
  const val = currentValue(node)
  if (val === undefined || val === null) return '--'
  if (node.dataType === 'Boolean' || typeof val === 'boolean') {
    return val ? '运行中' : '已停止'
  }
  if (typeof val === 'number') {
    if (node.dataType === 'Double') return val.toFixed(2)
    if (node.dataType === 'Int32') return String(val)
    return String(val)
  }
  return String(val)
}

function valueColorClass(node: OPCUANode): string {
  if (node.dataType === 'Boolean' || typeof currentValue(node) === 'boolean') {
    return booleanValue(node) ? 'text-green-400' : 'text-red-400'
  }
  return 'text-cyan-300'
}

function qualityTagType(quality: string) {
  if (quality === 'Good') return 'success'
  if (quality === 'Bad') return 'danger'
  if (quality === 'Uncertain') return 'warning'
  return 'info'
}

function qualityDotClass(quality: string): string {
  if (quality === 'Good') return 'dot-good'
  if (quality === 'Bad') return 'dot-bad'
  if (quality === 'Uncertain') return 'dot-uncertain'
  return 'dot-unknown'
}

function lastUpdate(node: OPCUANode): number {
  const data = store.realTimeData.get(node.id)
  return data?.timestamp ?? 0
}

function formatTime(timestamp: number): string {
  if (!timestamp) return '尚未更新'
  return new Date(timestamp).toLocaleTimeString('zh-CN', { hour12: false })
}

// 趋势统计
function trendStats(node: OPCUANode): { min: string; max: string; avg: string } {
  const history = store.dataHistory.get(node.id) || []
  if (history.length === 0) return { min: '--', max: '--', avg: '--' }
  const values = history.map(h => h.value)
  const min = Math.min(...values)
  const max = Math.max(...values)
  const avg = values.reduce((a, b) => a + b, 0) / values.length
  const fmt = (n: number) => Math.abs(n) >= 100 ? n.toFixed(0) : n.toFixed(2)
  return { min: fmt(min), max: fmt(max), avg: fmt(avg) }
}

// 构建迷你趋势图
function buildSparklineOption(node: OPCUANode, color: string) {
  const history = store.dataHistory.get(node.id) || []
  const data = history.map(h => [h.timestamp, h.value])
  return {
    grid: { left: 4, right: 4, top: 6, bottom: 4 },
    xAxis: { type: 'time' as const, show: false, boundaryGap: false },
    yAxis: { type: 'value' as const, show: false, scale: true },
    tooltip: {
      trigger: 'axis' as const,
      formatter: (params: any) => {
        const p = Array.isArray(params) ? params[0] : params
        const val = p?.value?.[1] ?? ''
        const time = p?.axisValueLabel ?? ''
        return `${node.name}<br/>${time}<br/>值: ${val}${node.unit ? ' ' + node.unit : ''}`
      }
    },
    series: [{
      type: 'line',
      data,
      smooth: true,
      symbol: 'none',
      lineStyle: { color, width: 2 },
      areaStyle: {
        color: {
          type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: color + '55' },
            { offset: 1, color: color + '05' }
          ]
        }
      }
    }]
  }
}

function handleToggleFavorite(node: OPCUANode) {
  store.toggleFavorite(node)
  if (!store.isFavorite(node.id)) {
    ElMessage.info(`已取消收藏: ${node.name}`)
  }
}

function handleClearAll() {
  ElMessageBox.confirm('确定要清空所有收藏的节点吗？', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    const ids = [...store.favoriteNodeIds]
    ids.forEach(id => store.removeFavorite(id))
    ElMessage.success('已清空收藏')
  }).catch(() => {})
}
</script>

<style scoped>
.favorite-workbench {
  height: 100%;
  overflow-y: auto;
  padding: 12px;
}

.workbench-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.header-title {
  display: flex;
  align-items: center;
  gap: 8px;
}

.section-title {
  font-size: 16px;
  font-weight: bold;
  color: #22d3ee;
  padding-left: 8px;
  border-left: 3px solid #06b6d4;
  margin: 0;
}

.empty-state {
  display: flex;
  justify-content: center;
  align-items: center;
  padding-top: 60px;
}

.empty-tip {
  font-size: 13px;
  color: #64748b;
  margin-top: 12px;
}

.favorite-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 14px;
}

.favorite-card {
  background: rgba(30, 41, 59, 0.8);
  border: 1px solid rgba(71, 85, 105, 0.5);
  border-left: 3px solid #06b6d4;
  border-radius: 8px;
  padding: 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.favorite-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.35);
  border-color: rgba(34, 211, 238, 0.4);
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.card-title {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  font-weight: 600;
  color: #e2e8f0;
  overflow: hidden;
}

.card-name {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.star-btn {
  cursor: pointer;
  font-size: 18px;
  flex-shrink: 0;
  transition: color 0.15s ease, transform 0.15s ease;
}

.star-btn:hover {
  transform: scale(1.15);
}

.star-active {
  color: #facc15;
}

.star-idle {
  color: #475569;
}

.card-desc {
  font-size: 12px;
  color: #64748b;
  margin: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.card-value-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.card-value {
  font-size: 26px;
  font-weight: bold;
  font-family: 'Courier New', monospace;
  line-height: 1.1;
}

.card-unit {
  font-size: 13px;
  color: #64748b;
  font-weight: normal;
  margin-left: 4px;
}

.quality-tag {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}

.quality-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  display: inline-block;
}

.dot-good { background: #67c23a; }
.dot-bad { background: #f56c6c; }
.dot-uncertain { background: #e6a23c; }
.dot-unknown { background: #64748b; }

.card-trend {
  background: rgba(15, 23, 42, 0.5);
  border-radius: 6px;
  padding: 6px 8px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.sparkline {
  flex: 1;
  height: 56px;
  min-width: 0;
}

.trend-stats {
  display: flex;
  flex-direction: column;
  gap: 4px;
  flex-shrink: 0;
}

.stat-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
}

.stat-label {
  color: #64748b;
  width: 24px;
}

.stat-value {
  font-family: 'Courier New', monospace;
  font-weight: 600;
}

.boolean-trend {
  justify-content: center;
  padding: 10px;
}

.boolean-indicator {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: bold;
  font-size: 14px;
  font-family: 'Courier New', monospace;
}

.bool-on { color: #67c23a; }
.bool-off { color: #f56c6c; }

.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 11px;
  color: #64748b;
}

.update-time {
  font-family: monospace;
}

@media (max-width: 1200px) {
  .favorite-grid {
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  }
}
</style>
