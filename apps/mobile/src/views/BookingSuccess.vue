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
        <h1 class="signboard-title">{{ t('success.title') }}</h1>
      </div>
    </header>

    <div class="form">
      <article v-if="booking.id" :class="['pass', `is-${display.state}`]">
        <div class="pass-head">
          <div class="pass-status-group">
            <svg
              v-if="display.state === 'active'"
              class="pass-status-icon"
              viewBox="0 0 24 24"
              width="20"
              height="20"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <circle cx="12" cy="12" r="9.25" />
              <path d="M8.5 12.2l2.3 2.4 4.8-5.1" />
            </svg>
            <svg
              v-else
              class="pass-status-icon"
              viewBox="0 0 24 24"
              width="20"
              height="20"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <circle cx="12" cy="12" r="9.25" />
              <path d="M5.7 5.7l12.6 12.6" />
            </svg>
            <span class="pass-status">{{ display.label }}</span>
          </div>
          <span class="pass-date">{{ booking.bookingDate }}</span>
        </div>

        <div class="pass-body">
          <div class="pass-park">{{ booking.park }}</div>
          <template v-if="display.canShowQr">
            <div class="qr-frame">
              <svg class="qr-corners" viewBox="0 0 224 224" aria-hidden="true">
                <path
                  d="M2 24V2h22M200 2h22v22M222 200v22h-22M24 222H2v-22"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2.5"
                  stroke-linecap="square"
                />
              </svg>
              <img v-if="qrDataUrl" :src="qrDataUrl" class="qr-image" alt="QR Code" />
            </div>
            <p class="pass-notice">{{ t('success.notice1') }}<br />{{ t('success.notice2') }}</p>
          </template>
        </div>

        <div class="pass-tear" aria-hidden="true" />

        <dl class="pass-details">
          <div>
            <dt>{{ t('success.carPlate') }}</dt>
            <dd><span class="plate">{{ booking.carPlate }}</span></dd>
          </div>
          <div>
            <dt>{{ t('success.phone') }}</dt>
            <dd class="pass-phone">{{ booking.cellPhone }}</dd>
          </div>
        </dl>
      </article>

      <section v-else class="empty-card">
        <div class="empty-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" width="28" height="28" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 7a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v3a2 2 0 0 0 0 4v3a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-3a2 2 0 0 0 0-4V7z" />
            <path d="M9 12h6" />
          </svg>
        </div>
        <p class="empty-text">{{ t('success.noRecord') }}</p>
        <van-button type="primary" block class="empty-action" @click="goBook">
          {{ t('success.goBook') }}
        </van-button>
      </section>

      <van-button
        v-if="booking.id && display.canShowCancellationControl"
        type="danger"
        plain
        block
        class="cancel-btn"
        :disabled="submitting"
        @click="cancelBooking"
      >
        {{ t('success.cancelBooking') }}
      </van-button>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import QRCode from 'qrcode'
import { showFailToast, showSuccessToast } from 'vant'
import { getLastBooking, updateBooking } from '@/api/parking'
import {
  bookingLifecycleDisplay,
  generateQrPayload,
  PHONE_STORAGE_KEY,
  PLATE_STORAGE_KEY,
} from '@car-park/utils'
import { useI18n } from '@/locales'
import LangSwitch from '@/components/LangSwitch.vue'

const router = useRouter()
const { locale, t, siteName } = useI18n()

const booking = ref({})
const submitting = ref(false)
const qrDataUrl = ref('')

const display = computed(() =>
  bookingLifecycleDisplay(booking.value.status, locale.value),
)

function goBook() {
  router.push('/')
}

async function refreshQr() {
  if (!booking.value.id || !display.value.canShowQr) {
    qrDataUrl.value = ''
    return
  }
  try {
    const payload = generateQrPayload({
      carPlate: booking.value.carPlate,
      cellPhone: booking.value.cellPhone,
      park: booking.value.park,
      bookingDate: booking.value.bookingDate,
    })
    qrDataUrl.value = await QRCode.toDataURL(payload, {
      width: 200,
      margin: 1,
    })
  } catch {
    qrDataUrl.value = ''
  }
}

/**
 * The booking is always loaded by phone + plate via /parking/booking/last — the
 * anonymous surface has no per-id read (GET /parking/booking/{id} is gone; see issue 02).
 * Both are stored by BookingAdd before navigating, so submit-redirects and reloads
 * take this same single path.
 */
async function loadBooking() {
  const cellPhone = localStorage.getItem(PHONE_STORAGE_KEY)
  const carPlate = localStorage.getItem(PLATE_STORAGE_KEY)
  if (!cellPhone || !carPlate) return
  try {
    const last = await getLastBooking(cellPhone, carPlate)
    booking.value = last || {}
    await refreshQr()
  } catch {
    showFailToast(t('success.fetchFailed'))
  }
}

async function cancelBooking() {
  const previousStatus = booking.value.status
  booking.value.status = -1 // optimistic, matches the legacy UI behavior
  submitting.value = true
  try {
    // the server cancels only with the booking's own phone
    await updateBooking({ id: booking.value.id, cellPhone: booking.value.cellPhone, status: -1 })
    showSuccessToast(t('success.cancelSuccess'))
  } catch (err) {
    // recovery: restore UI state and refetch the truth from the server
    booking.value.status = previousStatus
    showFailToast(err?.message || t('success.cancelFailed'))
    await loadBooking()
  } finally {
    submitting.value = false
  }
}

onMounted(loadBooking)
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding-bottom: calc(var(--np-space-5) + env(safe-area-inset-bottom));
  box-sizing: border-box;
}

.form {
  display: flex;
  flex-direction: column;
  gap: var(--np-space-4);
  max-width: 520px;
  margin: 0 auto;
  padding: var(--np-space-4);
  box-sizing: border-box;
}

/* Physical gate permit: status header band, QR stage, perforated tear line, vehicle stub. */
.pass {
  background: var(--np-surface);
  border: 1px solid var(--np-line);
  border-radius: var(--np-radius-lg);
  box-shadow: var(--np-shadow-raised);
  overflow: hidden;
}

.pass-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--np-space-3);
  padding: var(--np-space-3) var(--np-space-4);
  background: var(--np-neutral-soft);
  color: var(--np-neutral);
  border-bottom: 1px solid var(--np-line);
}

.pass.is-active .pass-head {
  background: var(--np-success-soft);
  color: var(--np-success);
}

.pass-status-group {
  display: inline-flex;
  align-items: center;
  gap: var(--np-space-2);
  min-width: 0;
}

.pass-status-icon {
  flex-shrink: 0;
}

.pass-status {
  font-size: var(--np-text-lg);
  font-weight: 700;
  line-height: 1.25;
}

.pass-date {
  flex-shrink: 0;
  font-size: var(--np-text-md);
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.pass-body {
  padding: var(--np-space-5) var(--np-space-4);
  text-align: center;
}

.pass-park {
  font-size: var(--np-text-xl);
  font-weight: 700;
  line-height: 1.25;
  letter-spacing: -0.02em;
  color: var(--np-ink);
}

/* Precision QR scanner frame with four architectural corner brackets. */
.qr-frame {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 224px;
  height: 224px;
  margin: var(--np-space-4) auto var(--np-space-3);
  padding: var(--np-space-3);
  background: var(--np-surface);
  box-sizing: border-box;
}

.qr-corners {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  color: var(--np-line-strong);
  pointer-events: none;
}

.qr-image {
  display: block;
  width: 200px;
  height: 200px;
}

.pass-notice {
  margin: 0;
  font-size: var(--np-text-sm);
  line-height: 1.6;
  color: var(--np-ink-2);
}

/* Perforated tear line with circular ticket punch-outs. */
.pass-tear {
  position: relative;
  margin: 0 var(--np-space-4);
  border-top: 2px dashed var(--np-line-strong);
}

.pass-tear::before,
.pass-tear::after {
  content: '';
  position: absolute;
  top: -11px;
  width: 20px;
  height: 20px;
  border: 1px solid var(--np-line);
  border-radius: 50%;
  background: var(--np-paper);
  box-sizing: border-box;
}

.pass-tear::before {
  left: calc(-1 * var(--np-space-4) - 11px);
}

.pass-tear::after {
  right: calc(-1 * var(--np-space-4) - 11px);
}

.pass-details {
  display: flex;
  flex-direction: column;
  gap: var(--np-space-3);
  margin: 0;
  padding: var(--np-space-4) var(--np-space-4) var(--np-space-5);
}

.pass-details > div {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--np-space-3);
}

.pass-details dt {
  font-size: var(--np-text-sm);
  font-weight: 500;
  color: var(--np-ink-3);
}

.pass-details dd {
  margin: 0;
  font-size: var(--np-text-md);
  font-weight: 600;
  color: var(--np-ink);
  font-variant-numeric: tabular-nums;
}

.pass-phone {
  letter-spacing: 0.02em;
}

/* Stamped license plate emblem for instant visual verification at the gate. */
.plate {
  display: inline-block;
  padding: 4px 12px;
  border: 2px solid var(--np-ink);
  border-radius: var(--np-radius-sm);
  background: var(--np-surface-subtle);
  font-size: var(--np-text-lg);
  font-weight: 800;
  line-height: 1.25;
  letter-spacing: 0.1em;
  color: var(--np-ink);
  font-variant-numeric: tabular-nums;
}

.pass:not(.is-active) .plate {
  border-color: var(--np-neutral);
  color: var(--np-ink-2);
}

.empty-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--np-space-4);
  padding: var(--np-space-6) var(--np-space-5);
  background: var(--np-surface);
  border: 1px solid var(--np-line);
  border-radius: var(--np-radius-lg);
  box-shadow: var(--np-shadow);
  text-align: center;
}

.empty-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 56px;
  border-radius: var(--np-radius-lg);
  background: var(--np-surface-subtle);
  border: 1px solid var(--np-line);
  color: var(--np-ink-3);
}

.empty-text {
  margin: 0;
  font-size: var(--np-text-md);
  line-height: 1.5;
  color: var(--np-ink-2);
}

.empty-action {
  min-height: var(--np-tap);
  font-weight: 600;
}

.cancel-btn {
  min-height: var(--np-tap);
  font-weight: 600;
  transition:
    background-color var(--np-duration-fast) var(--np-ease),
    border-color var(--np-duration-fast) var(--np-ease),
    transform var(--np-duration-fast) var(--np-ease);
}

.cancel-btn:active {
  transform: scale(0.985);
}

@media (prefers-reduced-motion: reduce) {
  .cancel-btn:active {
    transform: none;
  }
}
</style>
