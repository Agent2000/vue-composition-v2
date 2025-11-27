<script setup>
import { inject } from 'vue'

const totalTax = inject('totalTax')
const totalPrice = inject('totalPrice')
</script>

<template>
  <td colspan="5">
    <div class="basket-table__summary">
      <p class="basket-table__total">
        Total <b>$ {{ totalPrice }}</b>
      </p>
      <p>Tax $ {{ totalTax }}</p>
    </div>
  </td>
</template>

<style scoped>
.basket-table__summary {
  text-align: right;
}

.basket-table__total {
  font-size: 1.4rem;
}
</style>
