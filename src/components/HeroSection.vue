<template>
  <section id="top" class="hero">
    <div class="container">
      <p class="eyebrow">{{ hero.eyebrow }}</p>
      <h1>{{ hero.title }}</h1>
      <p class="lede">{{ hero.description }}</p>
      <p v-if="hero.tip" class="fine">{{ hero.tip }}</p>
      <div class="hero-actions">
        <a class="btn" href="#tool">{{ hero.primary }}</a>
        <a class="btn-ghost" href="#how">{{ hero.secondary }}</a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { hero } from '../data/mockData';
</script>
