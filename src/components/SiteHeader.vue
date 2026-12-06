<template>
  <header class="navbar">
    <div class="container nav-content">
      <a class="brand" href="#top">
        <span class="logo-mark">{{ brand.mark }}</span>
        <span>{{ brand.name }}</span>
        <span class="study-pill">Vue study</span>
      </a>
      <nav class="nav-links">
        <a v-for="link in navLinks" :key="link.href" :href="link.href">{{ link.label }}</a>
      </nav>
      <a class="nav-btn" href="#tool">{{ brand.action }}</a>
    </div>
  </header>
</template>

<script setup>
/**
 * 学习要点:
 * v-for 渲染导航。链接都是页面内锚点，不会跳到后台或外部账号页。
 */
import { brand, navLinks } from '../data/mockData';
</script>
