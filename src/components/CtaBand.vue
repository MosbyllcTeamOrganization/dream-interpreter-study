<template>
  <section class="cta">
    <div class="container">
      <h2>{{ cta.title }}</h2>
      <p class="lede">{{ cta.description }}</p>
      <a class="btn" href="#tool">{{ cta.button }}</a>
    </div>
  </section>
</template>

<script setup>
import { cta } from '../data/mockData';
</script>
