<template>
  <div class="dashboard">
    <section class="kpi-ledger" :aria-label="t('nav.dashboard')">
      <div class="kpi-cell kpi-cell--primary">
        <div class="kpi-head">
          <span class="kpi-label">{{ t('dashboard.todayBooking') }}</span>
          <svg class="kpi-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <rect x="3" y="4" width="18" height="18" rx="2" ry="2" />
            <line x1="16" y1="2" x2="16" y2="6" />
            <line x1="8" y1="2" x2="8" y2="6" />
            <line x1="3" y1="10" x2="21" y2="10" />
          </svg>
        </div>
        <div class="kpi-value">{{ formatCount(sum(statistic.todayBooking)) }}</div>
      </div>

      <div class="kpi-cell">
        <div class="kpi-head">
          <span class="kpi-label">{{ t('dashboard.weekBooking') }}</span>
          <svg class="kpi-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <polyline points="22 12 18 12 15 21 9 3 6 12 2 12" />
          </svg>
        </div>
        <div class="kpi-value">{{ formatCount(sum(statistic.weekBooking)) }}</div>
      </div>

      <div class="kpi-cell">
        <div class="kpi-head">
          <span class="kpi-label">{{ t('dashboard.monthBooking') }}</span>
          <svg class="kpi-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M12 20V10" />
            <path d="M18 20V4" />
            <path d="M6 20v-4" />
          </svg>
        </div>
        <div class="kpi-value">{{ formatCount(sum(statistic.monthBooking)) }}</div>
      </div>

      <div class="kpi-cell">
        <div class="kpi-head">
          <span class="kpi-label">{{ t('dashboard.yearBooking') }}</span>
          <svg class="kpi-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="12" cy="12" r="10" />
            <polyline points="12 6 12 12 16 14" />
          </svg>
        </div>
        <div class="kpi-value">{{ formatCount(sum(statistic.yearBooking)) }}</div>
      </div>
    </section>

    <section class="workspace-row">
      <div class="panel today-panel">
        <div class="panel-head">
          <h2 class="panel-title">{{ t('dashboard.todayParkBookings') }}</h2>
          <el-date-picker
            v-model="date"
            type="datetime"
            :placeholder="t('dashboard.selectDatePlaceholder')"
            class="benchmark-picker"
            @change="loadStatistic"
          />
        </div>
        <el-table
          :data="statistic.todayBooking"
          :empty-text="t('dashboard.noBookingsToday')"
          class="inner-table"
        >
          <el-table-column prop="park" :label="t('dashboard.park')" min-width="160" />
          <el-table-column prop="booking" :label="t('dashboard.bookingCount')" width="210">
            <template #default="{ row }">
              <div class="booking-meter">
                <div class="meter-track" aria-hidden="true">
                  <div class="meter-fill" :style="{ width: bookingBarWidth(row.booking) }" />
                </div>
                <span class="booking-count">{{ formatCount(row.booking) }}</span>
              </div>
            </template>
          </el-table-column>
        </el-table>
      </div>

      <div class="panel park-panel">
        <div class="panel-head">
          <h2 class="panel-title">{{ t('dashboard.parkOverview') }}</h2>
        </div>
        <div v-if="parks.length" class="park-list">
          <div v-for="p in parks" :key="p.id" class="park-item">
            <div class="park-top">
              <span class="park-name">{{ p.name }}</span>
              <span class="park-time">{{ formatOpenHours(p.openTime, p.closeTime) }}</span>
            </div>
            <div class="park-bottom">
              <div class="capacity-track" aria-hidden="true">
                <div
                  class="capacity-fill"
                  :class="capacityTone(p)"
                  :style="{ width: occupancyWidth(p) }"
                />
              </div>
              <div class="park-slots">
                <span class="slot-available" :class="capacityTone(p)">
                  {{ p.leftLotNum ?? 0 }}
                </span>
                <span class="slot-sep">/</span>
                <span class="slot-total">{{ p.lotNum ?? 0 }}</span>
                <span class="slot-label">{{ t('dashboard.available') }}</span>
              </div>
            </div>
          </div>
        </div>
        <el-empty v-else :description="t('dashboard.noParks')" :image-size="48" />
      </div>
    </section>

    <section class="panel history-panel">
      <div class="panel-head">
        <h2 class="panel-title">{{ t('dashboard.recentBookings') }}</h2>
        <span class="panel-meta">{{ t('dashboard.recent10Bookings') }}</span>
      </div>

      <div v-if="bookings.length" class="ledger">
        <div class="ledger-head" aria-hidden="true">
          <span>{{ t('booking.carPlate') }}</span>
          <span>{{ t('booking.park') }}</span>
          <span>{{ t('booking.bookingDate') }}</span>
          <span>{{ t('booking.phone') }}</span>
          <span>{{ t('common.status') }}</span>
          <span class="ledger-right">{{ t('booking.bookingTime') }}</span>
        </div>
        <div v-for="item in bookings" :key="item.id" class="ledger-row">
          <div class="ledger-plate">
            <span class="plate-stamp">{{ item.carPlate }}</span>
          </div>
          <div class="ledger-park">{{ item.park }}</div>
          <div class="ledger-date">{{ item.bookingDate }}</div>
          <div class="ledger-phone">{{ item.cellPhone }}</div>
          <div class="ledger-status">
            <el-tag :type="tagTypeFor(item.status)" round>
              {{ displayFor(item.status).label }}
            </el-tag>
          </div>
          <div class="ledger-time ledger-right">{{ item.createTime }}</div>
        </div>
      </div>
      <el-empty v-else :description="t('dashboard.noBookings')" :image-size="60" />
    </section>
  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { getStatisticInfo, listBooking, listPark } from '@/api/parking'
import { bookingLifecycleDisplay } from '@car-park/utils'
import { useI18n } from '@/locales'

const { locale, t } = useI18n()

function displayFor(status) {
  return bookingLifecycleDisplay(status, locale.value)
}

function tagTypeFor(status) {
  return displayFor(status).treatment === 'positive' ? 'success' : 'info'
}

const date = ref(new Date())
const statistic = reactive({ todayBooking: [], weekBooking: [], monthBooking: [], yearBooking: [] })
const parks = ref([])
const bookings = ref([])

function sum(rows) {
  return (rows || []).reduce((acc, row) => acc + Number(row.booking || 0), 0)
}

function formatCount(value) {
  return Number(value || 0).toLocaleString(locale.value)
}

const maxTodayBooking = computed(() => {
  const counts = (statistic.todayBooking || []).map((row) => Number(row.booking || 0))
  return Math.max(1, ...counts)
})

function bookingBarWidth(count) {
  const pct = Math.round((Number(count || 0) / maxTodayBooking.value) * 100)
  return `${Math.max(0, Math.min(100, pct))}%`
}

function capacityTone(park) {
  const left = Number(park.leftLotNum ?? 0)
  const total = Number(park.lotNum ?? 0)
  if (left <= 0) return 'tone-danger'
  if (total > 0 && left / total <= 0.2) return 'tone-warning'
  return 'tone-success'
}

function occupancyWidth(park) {
  const left = Math.max(0, Number(park.leftLotNum ?? 0))
  const total = Math.max(0, Number(park.lotNum ?? 0))
  if (total === 0) return '100%'
  const used = Math.max(0, total - left)
  const pct = Math.round((used / total) * 100)
  return `${Math.max(0, Math.min(100, pct))}%`
}

function trimSeconds(time) {
  if (!time) return '—'
  return /^\d{2}:\d{2}:00$/.test(time) ? time.slice(0, 5) : time
}

function formatOpenHours(openTime, closeTime) {
  return `${trimSeconds(openTime)} – ${trimSeconds(closeTime)}`
}

async function loadStatistic() {
  const info = await getStatisticInfo(date.value)
  statistic.todayBooking = info?.todayBooking ?? []
  statistic.weekBooking = info?.weekBooking ?? []
  statistic.monthBooking = info?.monthBooking ?? []
  statistic.yearBooking = info?.yearBooking ?? []
}

async function loadParks() {
  const { rows } = await listPark({})
  parks.value = rows
}

async function loadBookings() {
  const { rows } = await listBooking({ pageNum: 1, pageSize: 10 })
  bookings.value = rows
}

onMounted(() => {
  loadStatistic()
  loadParks()
  loadBookings()
})
</script>

<style scoped>
.dashboard {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* 4-Column Architectural KPI Ledger */
.kpi-ledger {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  background: var(--cp-card-bg);
  border: 1px solid var(--cp-border);
  border-radius: var(--cp-card-radius);
  overflow: hidden;
}

.kpi-cell {
  position: relative;
  padding: 20px 24px;
  border-right: 1px solid var(--cp-border);
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.kpi-cell:last-child {
  border-right: none;
}

.kpi-cell--primary {
  box-shadow: inset 0 3px 0 var(--np-brand);
}

.kpi-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.kpi-label {
  font-size: var(--np-text-sm);
  font-weight: 500;
  color: var(--cp-text-muted);
  line-height: 1.4;
}

.kpi-icon {
  width: 20px;
  height: 20px;
  color: var(--np-brand);
  flex-shrink: 0;
}

.kpi-value {
  font-size: var(--np-text-2xl);
  font-weight: 700;
  line-height: 1.05;
  letter-spacing: -0.035em;
  font-variant-numeric: tabular-nums;
  color: var(--cp-text-primary);
}

/* Asymmetric Workspace Row */
.workspace-row {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 20px;
  align-items: start;
}

.panel {
  background: var(--cp-card-bg);
  border: 1px solid var(--cp-border);
  border-radius: var(--cp-card-radius);
  overflow: hidden;
}

.panel-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 16px 20px;
  border-bottom: 1px solid var(--cp-border);
}

.panel-title {
  margin: 0;
  font-size: var(--np-text-md);
  font-weight: 600;
  color: var(--cp-text-primary);
  line-height: 1.35;
}

.panel-meta {
  font-size: var(--np-text-sm);
  color: var(--cp-text-muted);
  font-variant-numeric: tabular-nums;
}

.benchmark-picker {
  width: 210px;
  flex-shrink: 0;
}

.inner-table {
  width: 100%;
}

.inner-table :deep(.el-table__inner-wrapper::before) {
  display: none;
}

.booking-meter {
  display: flex;
  align-items: center;
  gap: 12px;
}

.meter-track {
  flex: 1;
  height: 6px;
  border-radius: 999px;
  background: var(--cp-sunken);
  overflow: hidden;
}

.meter-fill {
  height: 100%;
  border-radius: 999px;
  background: var(--np-brand);
  transition: width var(--np-duration) var(--np-ease);
}

.booking-count {
  min-width: 40px;
  text-align: right;
  font-size: var(--np-text-sm);
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: var(--cp-text-primary);
}

/* Live Parking Status */
.park-list {
  display: flex;
  flex-direction: column;
}

.park-item {
  padding: 16px 20px;
  border-bottom: 1px solid var(--cp-border);
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.park-item:last-child {
  border-bottom: none;
}

.park-top {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
}

.park-name {
  font-size: var(--np-text-md);
  font-weight: 600;
  color: var(--cp-text-primary);
  line-height: 1.35;
}

.park-time {
  font-size: var(--np-text-sm);
  color: var(--cp-text-muted);
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.park-bottom {
  display: flex;
  align-items: center;
  gap: 16px;
}

.capacity-track {
  flex: 1;
  height: 6px;
  border-radius: 999px;
  background: var(--cp-sunken);
  overflow: hidden;
}

.capacity-fill {
  height: 100%;
  border-radius: 999px;
  transition: width var(--np-duration) var(--np-ease);
}

.capacity-fill.tone-success {
  background: var(--cp-success);
}

.capacity-fill.tone-warning {
  background: var(--cp-warning);
}

.capacity-fill.tone-danger {
  background: var(--cp-danger);
}

.park-slots {
  display: inline-flex;
  align-items: baseline;
  gap: 3px;
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
}

.slot-available {
  font-size: var(--np-text-lg);
  font-weight: 700;
  line-height: 1;
}

.slot-available.tone-success {
  color: var(--cp-success);
}

.slot-available.tone-warning {
  color: var(--cp-warning);
}

.slot-available.tone-danger {
  color: var(--cp-danger);
}

.slot-sep,
.slot-total,
.slot-label {
  font-size: var(--np-text-sm);
  color: var(--cp-text-muted);
}

.slot-label {
  margin-left: 4px;
}

/* Recent Bookings Architectural Grid Ledger */
.ledger {
  width: 100%;
}

.ledger-head,
.ledger-row {
  display: grid;
  grid-template-columns: 140px minmax(180px, 1.4fr) 124px 150px 116px 168px;
  align-items: center;
  gap: 16px;
  padding: 0 20px;
}

.ledger-head {
  height: 44px;
  background: var(--cp-surface-subtle);
  border-bottom: 1px solid var(--cp-border);
  font-size: var(--np-text-sm);
  font-weight: 600;
  color: var(--cp-text-secondary);
}

.ledger-row {
  min-height: 52px;
  padding-top: 10px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--cp-border);
  font-size: var(--np-text-sm);
  color: var(--cp-text-primary);
  transition: background-color var(--np-duration-fast) var(--np-ease);
}

.ledger-row:hover {
  background: var(--cp-surface-subtle);
}

.ledger-row:last-child {
  border-bottom: none;
}

.ledger-park {
  font-weight: 500;
  color: var(--cp-text-primary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.ledger-date,
.ledger-phone,
.ledger-time {
  font-variant-numeric: tabular-nums;
  color: var(--cp-text-secondary);
  white-space: nowrap;
}

.ledger-time {
  color: var(--cp-text-muted);
}

.ledger-right {
  text-align: right;
  justify-self: end;
}

@media (max-width: 1024px) {
  .kpi-ledger {
    grid-template-columns: repeat(2, 1fr);
  }

  .kpi-cell {
    border-bottom: 1px solid var(--cp-border);
  }

  .kpi-cell:nth-child(2n) {
    border-right: none;
  }

  .kpi-cell:nth-last-child(-n + 2) {
    border-bottom: none;
  }

  .workspace-row {
    grid-template-columns: 1fr;
  }

  .ledger-head {
    display: none;
  }

  .ledger-row {
    grid-template-columns: auto 1fr auto;
    gap: 8px 12px;
  }

  .ledger-date,
  .ledger-phone,
  .ledger-time {
    grid-column: span 1;
  }

  .ledger-right {
    text-align: left;
    justify-self: start;
  }
}

@media (max-width: 600px) {
  .kpi-ledger {
    grid-template-columns: 1fr;
  }

  .kpi-cell {
    border-right: none;
    border-bottom: 1px solid var(--cp-border);
  }

  .kpi-cell:last-child {
    border-bottom: none;
  }
}
</style>
