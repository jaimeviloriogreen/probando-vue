<script setup>
  import { ref } from "vue";

  const count = ref(0);
</script>
<template>
  <button class="btn" @click="count++">{{ count }}</button>
</template>

<style scoped>
  .btn {
    font-size: 1.125rem;
    padding: 0.5rem;
    cursor: pointer;
  }
</style>
