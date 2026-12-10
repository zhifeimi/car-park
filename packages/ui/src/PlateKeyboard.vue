<template>
  <van-popup v-model:show="show" position="bottom" round :close-on-click-overlay="true">
    <div class="keyboard">
      <!-- Provinces: 31 keys need their own panel. In one row they shrink to ~12px and overlap. -->
      <div v-if="panel === 'province'" class="kb-grid">
        <button
          v-for="key in PROVINCES"
          :key="key"
          type="button"
          class="kb-key kb-key-province"
          @click="onKey(key)"
        >
          {{ key }}
        </button>
        <button
          type="button"
          class="kb-key kb-key-backspace"
          :aria-label="backspaceText"
          @click="emit('backspace')"
        >
          <van-icon name="delete-o" size="20" />
        </button>
      </div>

      <template v-else>
        <div class="kb-row">
          <button
            v-for="key in LETTERS_ROW_1"
            :key="key"
            type="button"
            class="kb-key"
            @click="onKey(key)"
          >
            {{ key }}
          </button>
        </div>
        <div class="kb-row">
          <button
            v-for="key in LETTERS_ROW_2"
            :key="key"
            type="button"
            class="kb-key"
            @click="onKey(key)"
          >
            {{ key }}
          </button>
        </div>
        <div class="kb-row">
          <button
            v-for="key in DIGITS"
            :key="key"
            type="button"
            class="kb-key"
            @click="onKey(key)"
          >
            {{ key }}
          </button>
          <button
            type="button"
            class="kb-key kb-key-backspace"
            :aria-label="backspaceText"
            @click="emit('backspace')"
          >
            <van-icon name="delete-o" size="20" />
          </button>
        </div>
      </template>

      <div class="kb-row kb-row-actions">
        <button type="button" class="kb-key kb-key-switch" @click="togglePanel">
          {{ panel === 'province' ? lettersText : provincesText }}
        </button>
        <button type="button" class="kb-key kb-key-confirm" @click="show = false">
          {{ confirmText }}
        </button>
      </div>
    </div>
  </van-popup>
</template>

<script setup>
import { ref, watch } from 'vue'
import { DIGITS, LETTERS_ROW_1, LETTERS_ROW_2, PROVINCES } from '@car-park/utils'

const show = defineModel('show', { type: Boolean, default: false })
const props = defineProps({
  /** The plate typed so far. The province panel shows while it is empty, as a plate starts with a province. */
  plate: { type: String, default: '' },
  confirmText: { type: String, default: 'Done' },
  /** Switch-key labels and the backspace key's accessible name */
  lettersText: { type: String, default: 'ABC' },
  provincesText: { type: String, default: '省' },
  backspaceText: { type: String, default: 'Delete' },
})
const emit = defineEmits(['input', 'backspace'])

// Follows the plate: empty → provinces, after the first character → letters and digits.
// The switch key overrides it until the plate next becomes empty or non-empty.
const panel = ref('province')
watch(
  () => props.plate.length === 0,
  (empty) => {
    panel.value = empty ? 'province' : 'alnum'
  },
  { immediate: true },
)

function togglePanel() {
  panel.value = panel.value === 'province' ? 'alnum' : 'province'
}

function onKey(key) {
  emit('input', key)
}
</script>

<style scoped>
.keyboard {
  padding: 12px 8px calc(12px + env(safe-area-inset-bottom));
  background: var(--np-sunken, #e6e9e3);
  border-top: 1px solid var(--np-line, #dde1d9);
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-family: var(--np-font, system-ui, -apple-system, BlinkMacSystemFont, sans-serif);
}

.kb-row {
  display: flex;
  justify-content: center;
  gap: 5px;
}

.kb-row-actions {
  margin-top: 2px;
  gap: 8px;
}

/* 8 columns × 4 rows = 31 provinces + backspace, every key the same width */
.kb-grid {
  display: grid;
  grid-template-columns: repeat(8, minmax(0, 1fr));
  gap: 7px 5px;
}

.kb-key {
  flex: 1 1 0;
  min-width: 0;
  height: 44px;
  padding: 0;
  border: 1px solid var(--np-line, #dde1d9);
  border-radius: var(--np-radius-md, 8px);
  background: var(--np-surface, #ffffff);
  font-family: inherit;
  font-size: 16px;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  color: var(--np-ink, #141915);
  box-shadow: 0 1px 0 var(--np-line-strong, #c8cec3);
  cursor: pointer;
  user-select: none;
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
  transition:
    background-color var(--np-duration-fast, 150ms) var(--np-ease, cubic-bezier(0.22, 1, 0.36, 1)),
    transform var(--np-duration-fast, 150ms) var(--np-ease, cubic-bezier(0.22, 1, 0.36, 1)),
    border-color var(--np-duration-fast, 150ms) var(--np-ease, cubic-bezier(0.22, 1, 0.36, 1));
}

.kb-key:active {
  background: var(--np-brand-soft, #e6f0ea);
  border-color: var(--np-brand, #23533a);
  transform: translateY(1px);
  box-shadow: none;
}

.kb-key-province {
  font-size: 17px;
  font-weight: 500;
}

.kb-key-backspace {
  flex: 1.6 1 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--np-surface-subtle, #f8f9f6);
  color: var(--np-ink-2, #424943);
}

.kb-key-switch {
  height: 46px;
  background: var(--np-surface-subtle, #f8f9f6);
  color: var(--np-ink-2, #424943);
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 0.04em;
}

.kb-key-confirm {
  flex: 2.5 1 0;
  height: 46px;
  background: var(--np-brand, #23533a);
  border-color: var(--np-brand, #23533a);
  color: var(--np-on-brand, #ffffff);
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 0.04em;
  box-shadow: 0 1px 0 var(--np-brand-strong, #193e2b);
}

.kb-key-confirm:active {
  background: var(--np-brand-strong, #193e2b);
  border-color: var(--np-brand-strong, #193e2b);
  transform: translateY(1px);
  box-shadow: none;
}

@media (prefers-reduced-motion: reduce) {
  .kb-key {
    transition: none;
  }

  .kb-key:active,
  .kb-key-confirm:active {
    transform: none;
  }
}
</style>
