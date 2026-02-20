<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import NavBar from './components/NavBar.vue';
import Footer from './components/Footer.vue';

const products = ref([
  {
    "id": 1,
    "name": "Cozy Sneakers",
    "description": "High-quality sneakers that go with everything you wear.",
    "image": "/images/im1.png",
    "badge": "NEW",
    "price": 120,
    "discount": 20,
    "stock": 10,
    "tags": ["Fashion", "Casual", "Sport"]
  },
  {
    "id": 2,
    "name": "Running Shoes",
    "description": "Built for speed and comfort on any terrain.",
    "image": "/images/im2.png",
    "badge": "",
    "price": 90,
    "discount": 10,
    "stock": 5,
    "tags": ["Sport", "Running"]
  },
  {
    "id": 3,
    "name": "Casual Boots",
    "description": "Rugged boots for everyday adventures.",
    "image": "/images/im3.png",
    "badge": "SALE",
    "price": 150,
    "discount": 0,
    "stock": 8,
    "tags": ["Casual", "Winter"]
  },
  {
    "id": 4,
    "name": "Flip Flops",
    "description": "Light and breezy for sunny days.",
    "image": "/images/im2.png",
    "badge": "",
    "price": 30,
    "discount": 50,
    "stock": 20,
    "tags": ["Summer", "Casual"]
  }
]);

const handleBuy = (productId) => {
  const product = products.value.find(p => p.id === productId);
  if (product && product.stock > 0) {
    product.stock--;
    console.log(`Stock decreased for product ${productId}. Remaining: ${product.stock}`);
  }
};

onMounted(() => {
  console.log("App mounted");
});

onUnmounted(() => {
  console.log("App unmounted");
});
</script>

<template>
  <div class="min-h-screen bg-base-100 flex flex-col pb-10">
    <NavBar />
    <main class="container mx-auto px-4 mt-8 mb-20 flex-grow">
      <router-view :products="products" @buy="handleBuy" />
    </main>
    <Footer />
  </div>
</template>

<style>
</style>
