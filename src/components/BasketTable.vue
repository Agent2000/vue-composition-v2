<script setup>
import BasketTableItem from './BasketTableItem.vue'
import BasketTableSummary from './BasketTableSummary.vue'
defineProps({
  basket: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <table class="basket-table">
    <thead class="basket-table__header">
      <tr>
        <th>Product Details</th>
        <th>Price</th>
        <th>Quantity</th>
        <th>Subtotal</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody class="basket-table__body">
      <tr v-for="(item, index) in basket" :key="item.id">
        <BasketTableItem :item="item" :index="index" @remove="$emit('remove', index)" @increase="$emit('increase', item)" @decrease="$emit('decrease', item)" />
      </tr>
      <tr v-if="basket.length === 0">
        <td colspan="5">
          <p class="basket-table__empty">No items</p>
        </td>
      </tr>

      <tr v-if="basket.length > 0">
        <BasketTableSummary />
      </tr>
    </tbody>
  </table>
</template>
