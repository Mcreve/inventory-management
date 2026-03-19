<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Budget Slider -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budget') }}</h3>
          <span class="budget-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
        </div>
        <div class="budget-slider-section">
          <div class="slider-labels">
            <span>{{ currencySymbol }}1,000</span>
            <span>{{ currencySymbol }}200,000</span>
          </div>
          <input
            type="range"
            class="budget-slider"
            :min="1000"
            :max="200000"
            :step="1000"
            v-model.number="budget"
          />
          <div class="budget-bar-wrapper">
            <div class="budget-bar-label">
              <span>{{ t('restocking.budgetUsed') }}: {{ currencySymbol }}{{ totalSelectedCost.toLocaleString() }}</span>
              <span>{{ t('restocking.budgetRemaining') }}: {{ currencySymbol }}{{ remainingBudget.toLocaleString() }}</span>
            </div>
            <div class="budget-bar">
              <div
                class="budget-bar-used"
                :style="{ width: budgetUsedPercent + '%' }"
                :class="{ 'budget-bar-over': totalSelectedCost > budget }"
              ></div>
            </div>
          </div>
        </div>
      </div>

      <!-- Success Message -->
      <div v-if="successMessage" class="success-message">
        {{ successMessage }}
      </div>

      <!-- Recommendations Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }}</h3>
          <span v-if="recommendations.length" class="rec-count">
            {{ recommendations.length }} {{ t('restocking.itemsAvailable') }}
          </span>
        </div>
        <div v-if="recLoading" class="loading">{{ t('common.loading') }}</div>
        <div v-else-if="recommendations.length === 0" class="empty-state">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table class="restock-table">
            <thead>
              <tr>
                <th class="col-select">
                  <input
                    type="checkbox"
                    :checked="allSelected"
                    @change="toggleSelectAll"
                  />
                </th>
                <th class="col-sku">{{ t('restocking.table.sku') }}</th>
                <th class="col-name">{{ t('restocking.table.itemName') }}</th>
                <th class="col-trend">{{ t('restocking.table.trend') }}</th>
                <th class="col-gap">{{ t('restocking.table.demandGap') }}</th>
                <th class="col-cost">{{ t('restocking.table.unitCost') }}</th>
                <th class="col-qty">{{ t('restocking.table.recQty') }}</th>
                <th class="col-total">{{ t('restocking.table.estCost') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.item_sku"
                :class="{ 'row-selected': selectedSkus.has(item.item_sku) }"
              >
                <td class="col-select">
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.item_sku)"
                    @change="toggleItem(item.item_sku)"
                  />
                </td>
                <td class="col-sku"><strong>{{ item.item_sku }}</strong></td>
                <td class="col-name">{{ item.item_name }}</td>
                <td class="col-trend">
                  <span :class="['badge', getTrendClass(item.trend)]">
                    {{ t(`trends.${item.trend}`) }}
                  </span>
                </td>
                <td class="col-gap">{{ item.demand_gap }}</td>
                <td class="col-cost">{{ currencySymbol }}{{ item.unit_cost.toLocaleString() }}</td>
                <td class="col-qty">
                  <input
                    type="number"
                    class="qty-input"
                    :min="1"
                    :value="getItemQty(item.item_sku)"
                    @input="updateQty(item.item_sku, $event.target.value)"
                  />
                </td>
                <td class="col-total">
                  <strong>{{ currencySymbol }}{{ getItemEstCost(item).toLocaleString() }}</strong>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Order Summary -->
      <div class="order-summary-bar">
        <div class="summary-stats">
          <div class="summary-stat">
            <span class="summary-label">{{ t('restocking.selectedItems') }}</span>
            <span class="summary-value">{{ selectedSkus.size }}</span>
          </div>
          <div class="summary-stat">
            <span class="summary-label">{{ t('restocking.totalCost') }}</span>
            <span class="summary-value" :class="{ 'over-budget': totalSelectedCost > budget }">
              {{ currencySymbol }}{{ totalSelectedCost.toLocaleString() }}
            </span>
          </div>
          <div class="summary-stat">
            <span class="summary-label">{{ t('restocking.budgetRemaining') }}</span>
            <span class="summary-value" :class="{ 'over-budget': remainingBudget < 0 }">
              {{ currencySymbol }}{{ remainingBudget.toLocaleString() }}
            </span>
          </div>
        </div>
        <button
          class="place-order-btn"
          :disabled="!canSubmit || submitting"
          @click="placeOrder"
        >
          {{ submitting ? t('restocking.submitting') : t('restocking.placeOrder') }}
        </button>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const loading = ref(false)
    const recLoading = ref(false)
    const error = ref(null)
    const successMessage = ref(null)
    const submitting = ref(false)

    const budget = ref(50000)
    const recommendations = ref([])

    // Map of item_sku -> quantity (user-editable)
    const itemQtys = ref({})
    // Set of selected item_skus
    const selectedSkus = ref(new Set())

    const loadRecommendations = async () => {
      recLoading.value = true
      try {
        const data = await api.getRestockRecommendations(budget.value)
        recommendations.value = data

        // Initialize quantities and selections for new recommendations
        const newQtys = {}
        const newSelected = new Set()
        data.forEach(item => {
          newQtys[item.item_sku] = itemQtys.value[item.item_sku] ?? item.recommended_quantity
          if (selectedSkus.value.has(item.item_sku)) {
            newSelected.add(item.item_sku)
          }
        })
        itemQtys.value = newQtys
        selectedSkus.value = newSelected
      } catch (err) {
        error.value = 'Failed to load recommendations: ' + err.message
        console.error(err)
      } finally {
        recLoading.value = false
      }
    }

    // Debounce budget changes before fetching
    let budgetTimer = null
    watch(budget, () => {
      clearTimeout(budgetTimer)
      budgetTimer = setTimeout(() => {
        loadRecommendations()
      }, 400)
    })

    const getItemQty = (sku) => {
      return itemQtys.value[sku] ?? 1
    }

    const updateQty = (sku, value) => {
      const qty = Math.max(1, parseInt(value) || 1)
      itemQtys.value = { ...itemQtys.value, [sku]: qty }
    }

    const getItemEstCost = (item) => {
      const qty = getItemQty(item.item_sku)
      return qty * item.unit_cost
    }

    const toggleItem = (sku) => {
      const next = new Set(selectedSkus.value)
      if (next.has(sku)) {
        next.delete(sku)
      } else {
        next.add(sku)
      }
      selectedSkus.value = next
    }

    const allSelected = computed(() => {
      return recommendations.value.length > 0 &&
        recommendations.value.every(item => selectedSkus.value.has(item.item_sku))
    })

    const toggleSelectAll = () => {
      if (allSelected.value) {
        selectedSkus.value = new Set()
      } else {
        selectedSkus.value = new Set(recommendations.value.map(item => item.item_sku))
      }
    }

    const totalSelectedCost = computed(() => {
      let total = 0
      recommendations.value.forEach(item => {
        if (selectedSkus.value.has(item.item_sku)) {
          total += getItemEstCost(item)
        }
      })
      return total
    })

    const remainingBudget = computed(() => budget.value - totalSelectedCost.value)

    const budgetUsedPercent = computed(() => {
      if (budget.value === 0) return 0
      return Math.min(100, (totalSelectedCost.value / budget.value) * 100)
    })

    const canSubmit = computed(() => {
      return selectedSkus.value.size > 0 && totalSelectedCost.value <= budget.value
    })

    const getTrendClass = (trend) => {
      const map = { increasing: 'increasing', stable: 'stable', decreasing: 'decreasing' }
      return map[trend] || 'info'
    }

    const placeOrder = async () => {
      if (!canSubmit.value || submitting.value) return
      submitting.value = true
      try {
        const selectedItems = recommendations.value
          .filter(item => selectedSkus.value.has(item.item_sku))
          .map(item => ({
            item_sku: item.item_sku,
            item_name: item.item_name,
            quantity: getItemQty(item.item_sku),
            unit_cost: item.unit_cost
          }))

        await api.submitRestockOrder(selectedItems, budget.value)
        successMessage.value = t('restocking.orderSuccess')
        selectedSkus.value = new Set()
        await loadRecommendations()

        // Clear success message after 5s
        setTimeout(() => {
          successMessage.value = null
        }, 5000)
      } catch (err) {
        error.value = 'Failed to submit order: ' + err.message
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => loadRecommendations())

    return {
      t,
      currencySymbol,
      loading,
      recLoading,
      error,
      successMessage,
      submitting,
      budget,
      recommendations,
      itemQtys,
      selectedSkus,
      allSelected,
      totalSelectedCost,
      remainingBudget,
      budgetUsedPercent,
      canSubmit,
      getItemQty,
      updateQty,
      getItemEstCost,
      toggleItem,
      toggleSelectAll,
      getTrendClass,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding-bottom: 6rem;
}

/* Budget slider section */
.budget-slider-section {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
}

.budget-slider {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(59, 130, 246, 0.4);
  transition: box-shadow 0.2s;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.15);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(59, 130, 246, 0.4);
}

.budget-slider::-webkit-slider-runnable-track {
  height: 6px;
  border-radius: 3px;
  background: linear-gradient(
    to right,
    #3b82f6 0%,
    #3b82f6 calc(v-bind('budgetUsedPercent') * 1%),
    #e2e8f0 calc(v-bind('budgetUsedPercent') * 1%)
  );
}

.budget-bar-wrapper {
  margin-top: 0.25rem;
}

.budget-bar-label {
  display: flex;
  justify-content: space-between;
  font-size: 0.813rem;
  color: #64748b;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.budget-bar {
  width: 100%;
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
}

.budget-bar-used {
  height: 100%;
  background: #3b82f6;
  border-radius: 4px;
  transition: width 0.3s ease, background 0.2s;
}

.budget-bar-used.budget-bar-over {
  background: #ef4444;
}

.budget-value {
  font-size: 1.375rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

/* Recommendations table */
.restock-table {
  table-layout: fixed;
  width: 100%;
}

.col-select { width: 44px; }
.col-sku    { width: 110px; }
.col-name   { width: auto; }
.col-trend  { width: 120px; }
.col-gap    { width: 110px; }
.col-cost   { width: 110px; }
.col-qty    { width: 110px; }
.col-total  { width: 120px; }

.row-selected {
  background: #eff6ff;
}

.row-selected:hover {
  background: #dbeafe !important;
}

.qty-input {
  width: 80px;
  padding: 0.25rem 0.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.875rem;
  color: #0f172a;
  text-align: right;
  outline: none;
  transition: border-color 0.15s;
}

.qty-input:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.15);
}

.rec-count {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 500;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

/* Success message */
.success-message {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
}

/* Order summary bar */
.order-summary-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: #1e293b;
  color: white;
  padding: 1rem 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  z-index: 50;
  box-shadow: 0 -4px 12px rgba(0, 0, 0, 0.15);
}

.summary-stats {
  display: flex;
  gap: 2.5rem;
}

.summary-stat {
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
}

.summary-label {
  font-size: 0.75rem;
  color: #94a3b8;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.summary-value {
  font-size: 1.125rem;
  font-weight: 700;
  color: white;
}

.summary-value.over-budget {
  color: #f87171;
}

.place-order-btn {
  padding: 0.75rem 2rem;
  background: #3b82f6;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, opacity 0.2s;
  white-space: nowrap;
}

.place-order-btn:hover:not(:disabled) {
  background: #2563eb;
}

.place-order-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}
</style>
