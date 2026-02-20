<script setup>
import { onMounted, onUnmounted } from 'vue';
import CarouselBanner from '../components/CarouselBanner.vue';
import ProductCard from '../components/ProductCard.vue';

const props = defineProps({
  products: {
    type: Array,
    required: true
  }
});

onMounted(() => {
  console.log(`HomeView mounted — ${props.products.length} products loaded`);
});

onUnmounted(() => {
  console.log("HomeView unmounted");
});
</script>

<template>
  <div class="space-y-12">
    <CarouselBanner />
    
    <section>
      <div class="flex items-center justify-between mb-8">
        <h2 class="text-3xl font-extrabold tracking-tight">Our Products</h2>
        <div class="badge badge-lg badge-outline">{{ products.length }} Items</div>
      </div>
      
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
        <ProductCard 
          v-for="product in products" 
          :key="product.id" 
          :product="product" 
        />
      </div>
    </section> section 
  </div>
</template>

<style scoped>
/* Home específico */
</style>
