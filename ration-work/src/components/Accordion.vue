<template>
  <template v-for="(item, index) in faqData" :key="index">
    <li
      ref="parentRefs"
      :class="[currentIndex === index ? 'uc-open' : '', parentClass]"
      :style="{
        backgroundColor: currentIndex === index ? '#F5F9FB' : '#FFFFFF',
        fontFamily: `'Graphik Trial', sans-serif`
      }"
      @click="toggle(index)"
    >
      <!-- Question -->
      <a
        ref="questionRefs"
        class="uc-accordion-title fs-5 sm:fs-4 cursor-pointer block"
        role="button"
        :style="{ color: '#00141F' }"
      >
        {{ item.question }}
      </a>

      <!-- Answer with transition height -->
      <div
        ref="answerRefs"
        class="uc-accordion-content overflow-hidden transition-all duration-500 ease-in-out"
        :style="{
          height: currentIndex === index ? answerHeights[index] + 'px' : '0px',
          marginTop: currentIndex === index ? '20px' : '0px'
        }"
      >
        <p>{{ item.answer }}</p>
      </div>
    </li>
  </template>
</template>

<script setup>
import { ref, onMounted, nextTick } from "vue";
import { accordionItems } from "../../data/faq";

defineProps({
  faqData: {
    type: Array,
    default: () => accordionItems,
  },
  parentClass: {
    type: String,
    default: "",
  },
});

const currentIndex = ref(0);
const parentRefs = ref([]);
const questionRefs = ref([]);
const answerRefs = ref([]);
const answerHeights = ref([]);

// measure heights after mount
onMounted(async () => {
  await nextTick();
  answerHeights.value = answerRefs.value.map((el) =>
    el ? el.scrollHeight : 0
  );
});

function toggle(index) {
  currentIndex.value = currentIndex.value === index ? -1 : index;
}
</script>
