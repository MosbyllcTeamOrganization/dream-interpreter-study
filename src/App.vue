<template>
  <div>
    <p class="study-banner">Vue 3 学习页：只复刻首页界面。交互只发生在浏览器本地，没有后端，也没有环境变量。</p>
    <SiteHeader />
    <main>
      <HeroSection />
      <DreamTool />
      <InfoSections />
      <FaqSection />
      <CtaBand />
    </main>
    <SiteFooter />
  </div>
</template>

<script setup>
/**
 * 学习要点:
 * 根组件只负责把首页区块按顺序拼起来。
 */
import SiteHeader from './components/SiteHeader.vue';
import HeroSection from './components/HeroSection.vue';
import DreamTool from './components/DreamTool.vue';
import InfoSections from './components/InfoSections.vue';
import FaqSection from './components/FaqSection.vue';
import CtaBand from './components/CtaBand.vue';
import SiteFooter from './components/SiteFooter.vue';
</script>
