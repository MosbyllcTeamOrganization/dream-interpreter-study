<template>
  <section id="tool" class="tool-wrap">
    <div class="container">
      <div class="tool-card">
        <p class="eyebrow">Write what you remember</p>
        <h2>Now, let the dream unfold.</h2>
        <p class="lede">Your fragments are memory anchors. Add what happened around them. This reflection is not a prediction.</p>
        <label class="field">The dream
          <textarea v-model="dreamText" placeholder="I was in my childhood kitchen. A front tooth came out in my hand, and nobody else noticed."></textarea>
        </label>
        <p class="fine">How did you feel on waking?</p>
        <div class="chip-row">
          <button
            v-for="feeling in feelings"
            :key="feeling.id"
            class="chip"
            :class="{ active: selectedFeeling === feeling.id }"
            type="button"
            @click="selectedFeeling = feeling.id"
          >
            {{ feeling.label }}
          </button>
        </div>
        <div class="action-row">
          <button class="btn" type="button" :disabled="busy" @click="reveal">{{ busy ? 'Reading…' : 'Reveal my dream\'s meaning' }}</button>
        </div>
        <p v-if="error" class="status">{{ error }}</p>
        <div v-if="reading" class="result">
          <div class="result-block">
            <strong>The scene</strong>
            <p>{{ reading.scene }}</p>
          </div>
          <div class="result-block">
            <strong>A possible reading</strong>
            <p>{{ reading.note }}</p>
          </div>
          <label class="field">One detail that was missing
            <textarea v-model="followup" placeholder="Add the missing detail, still in your own words."></textarea>
          </label>
          <div class="action-row">
            <button class="btn-ghost" type="button" @click="revise">Revise the reading</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
/**
 * 学习要点:
 * 1. v-model 让文本框和 ref 保持同步
 * 2. setTimeout 只用来演示等待状态，没有请求服务器
 */
import { ref } from 'vue';
import { feelings } from '../data/mockData';

const dreamText = ref('');
const followup = ref('');
const selectedFeeling = ref('curious');
const reading = ref(null);
const error = ref('');
const busy = ref(false);

function sceneSentence(text) {
  const clean = text.trim().replace(/\s+/g, ' ');
  const stop = clean.search(/[.!?]/);
  return stop === -1 ? clean : clean.slice(0, stop + 1);
}

function reveal() {
  error.value = '';
  if (dreamText.value.trim().length < 12) {
    error.value = 'Add a little more of what you saw.';
    reading.value = null;
    return;
  }
  busy.value = true;
  const text = dreamText.value;
  const feeling = feelings.find((item) => item.id === selectedFeeling.value);
  window.setTimeout(() => {
    reading.value = {
      scene: sceneSentence(text),
      note: (feeling ? feeling.note : 'The feeling was not named.') + ' The page is using only the sentence you wrote.',
    };
    busy.value = false;
  }, 600);
}

function revise() {
  if (!reading.value) return;
  const extra = followup.value.trim();
  if (!extra) {
    error.value = 'Add the missing detail before revising.';
    return;
  }
  error.value = '';
  reading.value = {
    ...reading.value,
    note: reading.value.note + ' Added detail: ' + extra,
  };
}
</script>
