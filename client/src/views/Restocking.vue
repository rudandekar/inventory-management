<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
      <p class="filter-note">{{ t('restocking.filterNote') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div class="stats-grid">
        <div class="stat-card warning">
          <div class="stat-label">{{ t('restocking.stats.belowReorder') }}</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.stats.budget') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
        </div>
        <div class="stat-card" :class="overBudget ? 'danger' : 'success'">
          <div class="stat-label">{{ t('restocking.stats.selectedTotal') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ selectedTotal.toLocaleString() }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budget.title') }}</h3>
        </div>
        <div class="slider-row">
          <input
            type="range"
            class="budget-slider"
            :min="0"
            :max="sliderMax"
            :step="sliderStep"
            v-model.number="budget"
          />
          <div class="slider-readout">
            <span class="readout-label">{{ t('restocking.budget.label') }}:</span>
            <span class="readout-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            {{ t('restocking.recommendations') }} ({{ recommendations.length }})
          </h3>
        </div>
        <div v-if="!recommendations.length" class="empty-state">
          {{ t('restocking.empty') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th class="col-select">{{ t('restocking.table.select') }}</th>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.name') }}</th>
                <th>{{ t('restocking.table.category') }}</th>
                <th class="col-num">{{ t('restocking.table.onHand') }}</th>
                <th class="col-num">{{ t('restocking.table.reorderPoint') }}</th>
                <th class="col-num">{{ t('restocking.table.recommendQty') }}</th>
                <th class="col-num">{{ t('restocking.table.unitCost') }}</th>
                <th class="col-num">{{ t('restocking.table.subtotal') }}</th>
                <th>{{ t('restocking.table.urgency') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="rec in recommendations" :key="rec.sku" :class="{ 'row-selected': selectedSkus.has(rec.sku) }">
                <td class="col-select">
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(rec.sku)"
                    @change="toggleSelection(rec.sku)"
                  />
                </td>
                <td><code>{{ rec.sku }}</code></td>
                <td>{{ translateProductName(rec.name) }}</td>
                <td>{{ rec.category }}</td>
                <td class="col-num">{{ rec.quantity_on_hand }}</td>
                <td class="col-num">{{ rec.reorder_point }}</td>
                <td class="col-num"><strong>{{ rec.recommend_qty }}</strong></td>
                <td class="col-num">{{ currencySymbol }}{{ rec.unit_cost.toFixed(2) }}</td>
                <td class="col-num">{{ currencySymbol }}{{ rec.subtotal.toLocaleString() }}</td>
                <td><span :class="['badge', urgencyClass(rec.urgency)]">{{ urgencyLabel(rec.urgency) }}</span></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="action-bar">
        <div class="action-message">
          <div v-if="overBudget" class="msg-error">{{ t('restocking.overBudget') }}</div>
          <div v-else-if="successMessage" class="msg-success">{{ successMessage }}</div>
        </div>
        <button
          class="btn-place-order"
          :disabled="!canSubmit"
          @click="placeOrder"
        >
          {{ submitting ? t('restocking.placing') : t('restocking.placeOrder') }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency, translateProductName } = useI18n()
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successMessage = ref('')
    const inventory = ref([])
    const budget = ref(0)
    const selectedSkus = ref(new Set())

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const recommendations = computed(() => {
      return inventory.value
        .filter(item => item.quantity_on_hand <= item.reorder_point)
        .map(item => {
          const recommend_qty = Math.max(1, (item.reorder_point * 2) - item.quantity_on_hand)
          const subtotal = Math.round(recommend_qty * item.unit_cost * 100) / 100
          // Urgency as a 0..1 ratio of how deep below reorder point an item is.
          // reorder_point may be 0 for edge data, so guard against divide-by-zero.
          const denom = item.reorder_point > 0 ? item.reorder_point : 1
          const urgency = Math.max(0, (item.reorder_point - item.quantity_on_hand) / denom)
          return { ...item, recommend_qty, subtotal, urgency }
        })
        .sort((a, b) => b.urgency - a.urgency)
    })

    const selectedItems = computed(() =>
      recommendations.value.filter(r => selectedSkus.value.has(r.sku))
    )

    const selectedTotal = computed(() =>
      Math.round(selectedItems.value.reduce((sum, r) => sum + r.subtotal, 0) * 100) / 100
    )

    const overBudget = computed(() => selectedTotal.value > budget.value)

    const totalRecommendedCost = computed(() =>
      recommendations.value.reduce((sum, r) => sum + r.subtotal, 0)
    )

    const sliderMax = computed(() => {
      // Round up to the next $10K so the slider gives headroom beyond the
      // max recommended spend; floor at $10K so the control is usable even
      // when nothing is below reorder point.
      const base = Math.max(totalRecommendedCost.value, 10000)
      return Math.ceil(base / 10000) * 10000
    })

    const sliderStep = computed(() => {
      // Larger budgets warrant coarser steps so the slider feels responsive.
      if (sliderMax.value >= 1000000) return 10000
      if (sliderMax.value >= 100000) return 1000
      return 500
    })

    const canSubmit = computed(() =>
      !submitting.value && selectedItems.value.length > 0 && !overBudget.value
    )

    const urgencyLabel = (u) => {
      if (u >= 0.5) return t('priority.high')
      if (u >= 0.2) return t('priority.medium')
      return t('priority.low')
    }

    const urgencyClass = (u) => {
      if (u >= 0.5) return 'high'
      if (u >= 0.2) return 'medium'
      return 'low'
    }

    const toggleSelection = (sku) => {
      const next = new Set(selectedSkus.value)
      if (next.has(sku)) next.delete(sku)
      else next.add(sku)
      selectedSkus.value = next
      successMessage.value = ''
    }

    // Greedy pre-selection: pick most-urgent items until the next one would
    // blow the budget. Users override with checkboxes afterwards.
    const autoSelect = () => {
      const next = new Set()
      let running = 0
      for (const rec of recommendations.value) {
        if (running + rec.subtotal <= budget.value) {
          next.add(rec.sku)
          running += rec.subtotal
        }
      }
      selectedSkus.value = next
    }

    const loadInventory = async () => {
      try {
        loading.value = true
        error.value = null
        inventory.value = await api.getInventory(getCurrentFilters())
        // Default budget covers the full recommended spend, but give the user
        // a sane non-zero minimum so the slider isn't stuck at 0.
        const defaultBudget = Math.max(totalRecommendedCost.value, 10000)
        budget.value = Math.ceil(defaultBudget / 1000) * 1000
        autoSelect()
      } catch (err) {
        error.value = 'Failed to load inventory: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (!canSubmit.value) return
      try {
        submitting.value = true
        successMessage.value = ''
        const payload = {
          items: selectedItems.value.map(r => ({
            sku: r.sku,
            name: r.name,
            quantity: r.recommend_qty,
            unit_price: r.unit_cost,
          })),
          budget: budget.value,
        }
        await api.submitRestockOrder(payload)
        successMessage.value = t('restocking.submitted')
        selectedSkus.value = new Set()
      } catch (err) {
        error.value = 'Failed to submit order: ' + (err.response?.data?.detail || err.message)
      } finally {
        submitting.value = false
      }
    }

    // Re-fetch inventory when the shared warehouse/category filters change.
    // Time-period and status filters intentionally ignored — inventory has no
    // time dimension and order status is orthogonal to restocking.
    watch([selectedLocation, selectedCategory], loadInventory)

    onMounted(loadInventory)

    return {
      t,
      loading,
      error,
      submitting,
      successMessage,
      budget,
      sliderMax,
      sliderStep,
      recommendations,
      selectedSkus,
      selectedTotal,
      overBudget,
      canSubmit,
      currencySymbol,
      urgencyLabel,
      urgencyClass,
      toggleSelection,
      placeOrder,
      translateProductName,
    }
  }
}
</script>

<style scoped>
.filter-note {
  margin-top: 0.375rem;
  font-size: 0.813rem;
  color: var(--color-text-muted);
  font-style: italic;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  padding: 0.5rem 0;
}

.budget-slider {
  flex: 1;
  -webkit-appearance: none;
  appearance: none;
  height: 6px;
  border-radius: 3px;
  background: var(--color-border);
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: var(--color-accent);
  cursor: pointer;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: var(--color-accent);
  cursor: pointer;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.slider-readout {
  display: flex;
  align-items: baseline;
  gap: 0.5rem;
  min-width: 220px;
  justify-content: flex-end;
}

.readout-label {
  font-size: 0.813rem;
  color: var(--color-text-secondary);
  font-weight: 500;
}

.readout-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-text-primary);
  font-variant-numeric: tabular-nums;
}

.col-select {
  width: 60px;
  text-align: center;
}

.col-num {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

.row-selected {
  background: var(--color-accent-soft);
}

.row-selected:hover {
  background: var(--color-info-soft) !important;
}

.empty-state {
  padding: 2rem;
  text-align: center;
  color: var(--color-text-secondary);
  font-size: 0.938rem;
}

.action-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.25rem;
  background: white;
  border: 1px solid var(--color-border);
  border-radius: 10px;
  position: sticky;
  bottom: 1rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
}

.action-message {
  flex: 1;
  font-size: 0.875rem;
}

.msg-error {
  color: var(--color-danger);
  font-weight: 500;
}

.msg-success {
  color: var(--color-success);
  font-weight: 500;
}

.btn-place-order {
  padding: 0.75rem 1.75rem;
  background: var(--color-accent);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
  white-space: nowrap;
}

.btn-place-order:hover:not(:disabled) {
  background: var(--color-accent-hover);
  transform: translateY(-1px);
}

.btn-place-order:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

code {
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-size: 0.813rem;
  color: var(--color-slate-600);
  background: var(--color-border-subtle);
  padding: 1px 6px;
  border-radius: 4px;
}
</style>
