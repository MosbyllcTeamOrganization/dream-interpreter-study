<template>
  <section v-for="section in sections" :id="section.id" :key="section.id" class="section">
    <div class="container">
      <div class="section-head">
        <p v-if="section.kicker" class="section-kicker">{{ section.kicker }}</p>
        <h2 class="section-title">{{ section.title }}</h2>
        <p class="section-desc">{{ section.description }}</p>
      </div>
      <div :class="section.kind === 'steps' ? 'step-grid' : 'card-grid'">
        <article v-for="(item, index) in section.items" :key="item.title" class="info-card">
          <p v-if="section.kind === 'steps'" class="step-no">0{{ index + 1 }}</p>
          <h3>{{ item.title }}</h3>
          <p>{{ item.description }}</p>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
/**
 * 学习要点:
 * 同一套卡片，用数据里的 kind 区分步骤和普通介绍。
 */
import { sections } from '../data/mockData';
</script>
