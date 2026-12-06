<template>
  <footer class="footer">
    <div class="container footer-grid">
      <div>
        <strong>{{ brand.name }}</strong>
        <p>{{ footer.blurb }}</p>
      </div>
      <div>
        <strong>On this page</strong>
        <a v-for="link in navLinks" :key="link.href" :href="link.href">{{ link.label }}</a>
      </div>
      <div>
        <strong>Study note</strong>
        <p>{{ footer.note }}</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { brand, footer, navLinks } from '../data/mockData';
</script>
