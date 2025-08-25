<script setup>
import { onMounted } from 'vue';
import AOS from 'aos';
import 'aos/dist/aos.css';

onMounted(() => {
  AOS.init({
    duration: 800,
    easing: 'ease-in-out',
    once: true, // animation only once
  });
});
</script>

<template>
  <!-- No visible output needed -->
  <div></div>
</template>
