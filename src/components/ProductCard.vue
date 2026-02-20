<script setup>
import { onMounted, onUnmounted } from 'vue';

const props = defineProps({
  product: {
    type: Object,
    required: true
  }
});

onMounted(() => {
  console.log("ProductCard mounted");
});

onUnmounted(() => {
  console.log("ProductCard unmounted");
});
</script>

<template>
  <div class="card bg-base-100 w-full shadow-xl transition-transform hover:scale-105">
    <figure class="px-5 pt-5">
      <img :src="product.image" :alt="product.name" class="rounded-xl h-48 w-full object-cover" />
    </figure>
    <div class="card-body items-center text-center p-4">
      <div v-if="product.badge" class="badge badge-secondary mb-2">{{ product.badge }}</div>
      <h2 class="card-title text-lg">{{ product.name }}</h2>
      <p class="text-xl font-bold">${{ product.price }}</p>
      <div class="card-actions mt-4">
        <router-link :to="'/product/' + product.id" class="btn btn-primary btn-sm">View Product</router-link>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Card specific styles */
</style>
