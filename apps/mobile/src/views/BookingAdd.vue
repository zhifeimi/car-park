<template>
  <div class="page">
    <header class="signboard">
      <svg
        class="signboard-topo"
        viewBox="0 0 560 160"
        preserveAspectRatio="xMidYMid slice"
        aria-hidden="true"
      >
        <path
          d="M-30 128 C70 96, 136 144, 232 104 C318 68, 396 12, 590 28"
          fill="none"
          stroke="currentColor"
          stroke-width="1"
        />
        <path
          d="M-30 152 C84 118, 162 158, 266 116 C356 80, 424 34, 590 52"
          fill="none"
          stroke="currentColor"
          stroke-width="1"
        />
        <path
          d="M274 -12 C346 42, 434 62, 590 88"
          fill="none"
          stroke="currentColor"
          stroke-width="1"
        />
        <path
          d="M342 -12 C406 24, 476 42, 590 62"
          fill="none"
          stroke="currentColor"
          stroke-width="1"
        />
        <path
          d="M-24 44 C36 22, 92 40, 148 14 C182 -2, 214 -12, 246 -12"
          fill="none"
          stroke="currentColor"
          stroke-width="1"
        />
      </svg>
      <div class="signboard-inner">
        <div class="signboard-masthead">
          <div class="signboard-brand">
            <span class="signboard-mark" aria-hidden="true">
              <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
                <path d="M5.5 3.5h13" />
                <path d="M3 6.5h18" />
                <path d="M6.5 6.5v14M17.5 6.5v14" />
                <path d="M4 20.5h16" />
                <path d="M10 17.5v-7h2.2a2 2 0 0 1 0 4H10" />
              </svg>
            </span>
            <span v-if="siteName" class="signboard-site">{{ siteName }}</span>
          </div>
          <lang-switch />
        </div>
        <h1 class="signboard-title">{{ t('booking.title') }}</h1>
      </div>
    </header>

    <div class="form">
      <section class="card">
        <van-cell :title="t('booking.parkLocation')" required :border="false" class="section-cell" />
        <van-radio-group v-model="form.park" class="park-radios">
          <div
            v-for="park in parkList"
            :key="park.id"
            :class="['lot-option', { 'is-selected': form.park === park.name }]"
            @click="form.park = park.name"
          >
            <van-radio :name="park.name">{{ park.name }}</van-radio>
            <span v-if="formatOpenHours(park)" class="lot-hours">{{ formatOpenHours(park) }}</span>
          </div>
        </van-radio-group>
        <van-field
          v-model="form.bookingDate"
          class="date-field"
          :label="t('booking.bookingDate')"
          :placeholder="t('booking.selectDatePlaceholder')"
          readonly
          required
          is-link
          :border="false"
          @click="showCalendar = true"
        />
        <div class="availability" aria-live="polite">
          <div class="availability-row">
            <div>
              <div class="availability-label">{{ t('booking.leftLots') }}</div>
              <div class="availability-total">{{ t('booking.totalLots') }} {{ displayLotNum || '—' }}</div>
            </div>
            <strong :class="['availability-count', { full: isFull }]">
              {{ displayLeftLotNum || '—' }}
            </strong>
          </div>
          <div class="capacity-track" aria-hidden="true">
            <div
              :class="['capacity-fill', { full: isFull }]"
              :style="{ width: `${occupancyPercent}%` }"
            />
          </div>
        </div>
      </section>

      <!-- below the lot picker: how the plate is entered depends on the lot's country -->
      <section class="card">
        <van-field
          v-if="!cnPlate"
          v-model="form.carPlate"
          class="plate-field"
          :label="t('booking.carPlate')"
          :placeholder="t('booking.carPlatePlaceholderIntl')"
          maxlength="16"
          autocapitalize="characters"
          autocomplete="off"
          :spellcheck="false"
          required
          @blur="form.carPlate = normalizePlate(form.carPlate)"
        />
        <van-field
          v-else
          v-model="form.carPlate"
          class="plate-field"
          :label="t('booking.carPlate')"
          :placeholder="t('booking.carPlatePlaceholder')"
          readonly
          required
          is-link
          @click="showKeyboard = true"
        />
        <van-field
          v-model="form.cellPhone"
          class="phone-field"
          :label="t('booking.cellPhone')"
          :placeholder="t(intl ? 'booking.cellPhonePlaceholderIntl' : 'booking.cellPhonePlaceholder')"
          type="tel"
          autocomplete="tel"
          :maxlength="intl ? 20 : 11"
          required
        />
      </section>

      <section class="card notice-card">
        <van-checkbox v-model="form.notice" shape="round">
          {{ t('booking.agreeNotice') }}
        </van-checkbox>
        <div class="notice-list">
          <p v-for="(line, index) in noticeLines" :key="index" class="notice-text">
            {{ line }}
          </p>
        </div>
      </section>
    </div>

    <footer class="site-footer">
      <a href="https://zhifei.org" target="_blank" rel="noopener noreferrer">Zhifei.org</a>
    </footer>

    <div class="submit-bar">
      <div class="submit-bar-inner">
        <van-button
          type="primary"
          size="large"
          block
          class="submit-btn"
          :loading="submitting"
          @click="submit"
        >
          {{ t('booking.submit') }}
        </van-button>
      </div>
    </div>

    <van-calendar
      v-model:show="showCalendar"
      :min-date="minDate"
      @confirm="onDateConfirm"
    />

    <plate-keyboard
      v-if="cnPlate"
      v-model:show="showKeyboard"
      :plate="form.carPlate"
      :confirm-text="t('booking.done')"
      :letters-text="t('booking.keyboardLetters')"
      :provinces-text="t('booking.keyboardProvinces')"
      :backspace-text="t('booking.keyboardBackspace')"
      @input="onPlateKey"
      @backspace="onPlateBackspace"
    />
  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import { showFailToast, showSuccessToast } from 'vant'
import { PlateKeyboard } from '@car-park/ui'
import { addBooking, getLeftLotNum, listParks } from '@/api/parking'
import {
  CN_MOBILE_REGEX,
  CN_PLATE_REGEX,
  COUNTRY_CODES,
  E164_REGEX,
  formatDateTime,
  isMainlandChina,
  normalizePhone,
  normalizePlate,
  PHONE_STORAGE_KEY,
  PLATE_REGEX,
  PLATE_STORAGE_KEY,
} from '@car-park/utils'
import { useI18n } from '@/locales'
import LangSwitch from '@/components/LangSwitch.vue'

const router = useRouter()
const { t, siteName } = useI18n()

// Deployment region (packages/ui/DESIGN.md) — phone format only. 'cn' (default,
// the deployed H5): 11-digit mainland mobile. 'intl': number with country code.
const intl = import.meta.env.VITE_REGION === 'intl'

const MAX_PLATE_LENGTH = 8 // new-energy plates are 8 chars; ordinary plates 7

// "Today" is the park's date, which the server decides (its park clock) and returns
// with the park list. The phone's clock is only a placeholder until that arrives:
// a phone in another zone would otherwise pre-fill or allow a day the server rejects.
const today = ref(formatDateTime(new Date()))

const parkList = ref([])
const selectedPark = reactive({ lotNum: null, leftLotNum: null })
const form = reactive({
  carPlate: '',
  cellPhone: '',
  park: '',
  bookingDate: today.value,
  notice: false,
})
// Plate entry follows the chosen lot's country (Park.country): the province
// keyboard + strict mainland format only for a mainland-China lot; free text
// for every other valid lot, and before a lot is picked.
const chosenPark = computed(() => parkList.value.find((p) => p.name === form.park))
const cnPlate = computed(() => isMainlandChina(chosenPark.value?.country))
const showKeyboard = ref(false)
const showCalendar = ref(false)
const submitting = ref(false)
const minDate = computed(() => {
  const [y, m, d] = today.value.split('-').map(Number)
  return new Date(y, m - 1, d)
})

const noticeLines = computed(() => t('booking.noticeLines'))

// Legacy behavior: before a park is picked the two fields show the
// totals summed across every lot; after picking one they track that lot
// (with live availability for the selected date).
const displayLotNum = computed(() =>
  selectedPark.lotNum == null ? '' : String(selectedPark.lotNum),
)
const displayLeftLotNum = computed(() =>
  selectedPark.leftLotNum == null ? '' : String(selectedPark.leftLotNum),
)
const isFull = computed(() => displayLeftLotNum.value === '0')
const occupancyPercent = computed(() => {
  const total = Number(selectedPark.lotNum)
  const left = Number(selectedPark.leftLotNum)
  if (!total || Number.isNaN(total) || Number.isNaN(left)) return 0
  if (left <= 0) return 100
  const used = Math.max(0, Math.min(total, total - left))
  return Math.round((used / total) * 100)
})

function formatTimeShort(value) {
  if (!value) return ''
  return String(value).slice(0, 5)
}

function formatOpenHours(park) {
  const open = formatTimeShort(park?.openTime)
  const close = formatTimeShort(park?.closeTime)
  if (!open || !close) return ''
  return `${open}–${close}`
}

onMounted(async () => {
  try {
    const { rows, today: parkToday } = await listParks()
    if (parkToday) {
      // still on the placeholder default → move it to the park's day
      if (form.bookingDate === today.value) form.bookingDate = parkToday
      today.value = parkToday
    }
    parkList.value = rows
    selectedPark.lotNum = rows.reduce((sum, p) => sum + Number(p.lotNum || 0), 0)
    selectedPark.leftLotNum = rows.reduce((sum, p) => sum + Number(p.leftLotNum || 0), 0)
  } catch {
    showFailToast(t('booking.fetchParkFailed'))
  }
})

// leaving a mainland lot for another: the keyboard goes, the plate stays
watch(cnPlate, (cn) => {
  if (!cn) showKeyboard.value = false
})

watch(
  () => form.park,
  (park) => {
    if (!park) return
    if (form.bookingDate) {
      refreshLeftLotNum(park, form.bookingDate)
    } else {
      copyParkIntoSelected(park)
    }
  },
)

watch(
  () => form.bookingDate,
  (date) => {
    if (form.park && date) {
      refreshLeftLotNum(form.park, date)
    }
  },
)

function copyParkIntoSelected(parkName) {
  const found = parkList.value.find((p) => p.name === parkName)
  if (found) {
    // copy, so mutating selectedPark never mutates parkList rows
    selectedPark.lotNum = found.lotNum
    selectedPark.leftLotNum = found.leftLotNum
  }
}

// 查询停车场某日期剩余车位 — legacy getLeftLotNum, same endpoint/params.
async function refreshLeftLotNum(parkName, date) {
  copyParkIntoSelected(parkName)
  try {
    selectedPark.leftLotNum = await getLeftLotNum(parkName, date)
  } catch {
    // keep the copied value; the submit guard below still blocks a stale 0
  }
}

function onPlateKey(key) {
  if (form.carPlate.length < MAX_PLATE_LENGTH) {
    form.carPlate += key
  }
}

function onPlateBackspace() {
  form.carPlate = form.carPlate.slice(0, -1)
}

function onDateConfirm(date) {
  form.bookingDate = formatDateTime(date)
  showCalendar.value = false
}

function validate() {
  if (!form.carPlate) return t('booking.validation.plateRequired')
  if (form.park && !COUNTRY_CODES.includes(chosenPark.value?.country?.trim().toUpperCase())) {
    return t('booking.validation.parkCountryInvalid')
  }
  if (cnPlate.value ? !CN_PLATE_REGEX.test(form.carPlate) : !PLATE_REGEX.test(form.carPlate)) {
    return t(cnPlate.value ? 'booking.validation.plateInvalid' : 'booking.validation.plateInvalidIntl')
  }
  if (!form.cellPhone) return t('booking.validation.phoneRequired')
  if (intl ? !E164_REGEX.test(form.cellPhone) : !CN_MOBILE_REGEX.test(form.cellPhone)) {
    return t(intl ? 'booking.validation.phoneInvalidIntl' : 'booking.validation.phoneInvalid')
  }
  if (!form.park) return t('booking.validation.parkRequired')
  if (!form.bookingDate) return t('booking.validation.dateRequired')
  if (!form.notice) return t('booking.validation.noticeRequired')
  return null
}

async function submit() {
  // what the server stores is also the /last lookup key, so normalize first
  form.carPlate = normalizePlate(form.carPlate)
  if (intl) {
    form.cellPhone = normalizePhone(form.cellPhone)
  }
  const error = validate()
  if (error) {
    showFailToast(error)
    return
  }
  if (selectedPark.leftLotNum === 0) {
    showFailToast(t('booking.validation.noLots'))
    return
  }
  submitting.value = true
  try {
    await addBooking({
      carPlate: form.carPlate,
      cellPhone: form.cellPhone,
      park: form.park,
      bookingDate: form.bookingDate,
    })
    // The success page loads the booking by phone + plate via /parking/booking/last.
    // Store the key only once the booking exists: a rejected attempt must not replace
    // the key of the visitor's real booking (they would lose its QR).
    localStorage.setItem(PHONE_STORAGE_KEY, form.cellPhone)
    localStorage.setItem(PLATE_STORAGE_KEY, form.carPlate)
    showSuccessToast(t('booking.bookingSuccess'))
    setTimeout(() => router.push('/success'), 600)
  } catch (err) {
    submitting.value = false
    showFailToast(err?.message || t('booking.bookingFailed'))
  }
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding-bottom: calc(96px + env(safe-area-inset-bottom));
  box-sizing: border-box;
}

.form {
  display: flex;
  flex-direction: column;
  gap: var(--np-space-3);
  max-width: 520px;
  margin: 0 auto;
  padding: var(--np-space-4) var(--np-space-4) var(--np-space-3);
  box-sizing: border-box;
}

.card {
  background: var(--np-surface);
  border: 1px solid var(--np-line);
  border-radius: var(--np-radius-lg);
  overflow: hidden;
  box-shadow: var(--np-shadow);
}

.section-cell {
  font-weight: 600;
  color: var(--np-ink);
  padding-bottom: var(--np-space-2);
}

.park-radios {
  display: flex;
  flex-direction: column;
  gap: var(--np-space-2);
  padding: 0 var(--np-space-4) var(--np-space-3);
}

.lot-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--np-space-3);
  min-height: 54px;
  padding: var(--np-space-2) var(--np-space-3);
  border: 1px solid var(--np-line);
  border-radius: var(--np-radius-md);
  background: var(--np-surface);
  box-sizing: border-box;
  cursor: pointer;
  transition:
    border-color var(--np-duration-fast) var(--np-ease),
    background-color var(--np-duration-fast) var(--np-ease);
}

.lot-option:active {
  background: var(--np-sunken);
}

.lot-option.is-selected {
  border-color: var(--np-brand);
  background: var(--np-brand-soft);
}

.lot-option :deep(.van-radio) {
  flex: 1;
  min-width: 0;
  font-size: var(--np-text-md);
}

.lot-option :deep(.van-radio__label) {
  line-height: 1.35;
  color: var(--np-ink);
}

.lot-option.is-selected :deep(.van-radio__label) {
  font-weight: 600;
}

.lot-hours {
  flex-shrink: 0;
  white-space: nowrap;
  font-size: var(--np-text-sm);
  color: var(--np-ink-3);
  font-variant-numeric: tabular-nums;
}

.lot-option.is-selected .lot-hours {
  color: var(--np-brand-strong);
  font-weight: 600;
}

.date-field {
  border-top: 1px solid var(--np-line);
}

.date-field :deep(.van-field__control),
.phone-field :deep(.van-field__control) {
  font-variant-numeric: tabular-nums;
}

.plate-field :deep(.van-field__control:not(:placeholder-shown)) {
  font-weight: 700;
  letter-spacing: 0.1em;
  font-variant-numeric: tabular-nums;
}

/* Availability counter plate: reads like an architectural car-park sign. */
.availability {
  padding: var(--np-space-4);
  background: var(--np-surface-subtle);
  border-top: 1px solid var(--np-line);
}

.availability-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--np-space-3);
}

.availability-label {
  font-size: var(--np-text-md);
  font-weight: 600;
  color: var(--np-ink);
}

.availability-total {
  margin-top: var(--np-space-1);
  font-size: var(--np-text-sm);
  color: var(--np-ink-2);
  font-variant-numeric: tabular-nums;
}

.availability-count {
  font-size: var(--np-text-2xl);
  font-weight: 800;
  line-height: 1;
  letter-spacing: -0.035em;
  color: var(--np-success);
  font-variant-numeric: tabular-nums;
}

.availability-count.full {
  color: var(--np-danger);
}

.capacity-track {
  margin-top: var(--np-space-3);
  width: 100%;
  height: 6px;
  border-radius: 999px;
  background: var(--np-sunken);
  overflow: hidden;
}

.capacity-fill {
  height: 100%;
  border-radius: 999px;
  background: var(--np-brand);
  transition:
    width var(--np-duration) var(--np-ease),
    background-color var(--np-duration) var(--np-ease);
}

.capacity-fill.full {
  background: var(--np-danger);
}

/* Editorial field-note styling for booking guidelines. */
.notice-card {
  position: relative;
  padding: var(--np-space-4) var(--np-space-4) var(--np-space-4) calc(var(--np-space-4) + 3px);
  background: var(--np-surface-subtle);
}

.notice-card::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 3px;
  background: var(--np-brand);
}

.notice-card :deep(.van-checkbox) {
  min-height: var(--np-tap);
  align-items: center;
}

.notice-card :deep(.van-checkbox__label) {
  font-size: var(--np-text-md);
  font-weight: 600;
  line-height: 1.4;
  color: var(--np-ink);
}

.notice-list {
  margin-top: var(--np-space-2);
  padding-top: var(--np-space-3);
  border-top: 1px solid var(--np-line);
}

.notice-text {
  margin: 0;
  font-size: var(--np-text-md);
  line-height: 1.65;
  color: var(--np-ink-2);
}

.notice-text + .notice-text {
  margin-top: var(--np-space-2);
}

.site-footer {
  max-width: 520px;
  margin: 0 auto;
  padding: 0 var(--np-space-4) var(--np-space-4);
  text-align: center;
  box-sizing: border-box;
}

.site-footer a {
  display: inline-flex;
  align-items: center;
  min-height: var(--np-tap);
  color: var(--np-ink-2);
  font-size: var(--np-text-sm);
  text-decoration: none;
  transition: color var(--np-duration-fast) var(--np-ease);
}

.site-footer a:hover {
  color: var(--np-brand);
}

.site-footer a:focus-visible {
  outline: 2px solid var(--np-brand);
  outline-offset: 4px;
}

.submit-bar {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  background: var(--np-surface);
  border-top: 1px solid var(--np-line);
  z-index: 99;
}

.submit-bar-inner {
  max-width: 520px;
  margin: 0 auto;
  padding: var(--np-space-3) var(--np-space-4) calc(var(--np-space-3) + env(safe-area-inset-bottom));
  box-sizing: border-box;
}

.submit-btn {
  min-height: 52px;
  font-weight: 700;
  letter-spacing: 0.02em;
  transition:
    background-color var(--np-duration-fast) var(--np-ease),
    transform var(--np-duration-fast) var(--np-ease);
}

.submit-btn:active {
  transform: scale(0.985);
}

@media (prefers-reduced-motion: reduce) {
  .submit-btn:active {
    transform: none;
  }
}
</style>
