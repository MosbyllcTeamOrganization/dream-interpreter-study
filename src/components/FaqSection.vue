<template>
  <section id="faq" class="section">
    <div class="container">
      <div class="section-head">
        <p class="section-kicker">{{ faqIntro.kicker }}</p>
        <h2 class="section-title">{{ faqIntro.title }}</h2>
        <p class="section-desc">{{ faqIntro.description }}</p>
      </div>
      <div class="faq-list">
        <article v-for="(item, index) in faqs" :key="item.question" class="faq-item" :class="{ open: openIndex === index }">
          <button type="button" @click="toggle(index)">
            <span>{{ item.question }}</span>
            <span>{{ openIndex === index ? '−' : '+' }}</span>
          </button>
          <p v-show="openIndex === index">{{ item.answer }}</p>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
/**
 * 学习要点:
 * ref 记住当前展开项。再点同一项就收起。v-show 只切换显示。
 */
import { ref } from 'vue';
import { faqIntro, faqs } from '../data/mockData';

const openIndex = ref(0);
const toggle = (index) => {
  openIndex.value = openIndex.value === index ? null : index;
};
</script>
