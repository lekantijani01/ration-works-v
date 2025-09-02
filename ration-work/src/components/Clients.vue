<template>
  <div
    id="pre_cta"
    class="pre-cta section panel overflow-hidden bg-white"
  >
    <!-- Title -->
    <div
      class="text-center"
      style="margin-top: 400px; font-family: 'Graphik Regular', sans-serif"
    >
      <p class="m-0 text-dark dark:text-dark text-2xl">
        Our Trusted Clients
      </p>
    </div>

    <!-- Logos -->
    <div
      class="flex justify-center items-center gap-4 mt-4 text-gray-900 dark:text-white"
    >
      <img
        src="/assets/images/common/ogun-2.png"
        alt="Ogun Logo"
        class="rotate-0 opacity-100"
        width="54"
        height="54"
      />
      <img
        src="/assets/images/common/nigeria_army.png"
        alt="Nigeria Army Logo"
        class="rotate-0 opacity-100"
        width="52"
        height="52"
      />
    </div>

    <!-- Optional animated section (empty placeholder like React) -->
    <div class="section-outer panel py-2 xl:pb-8 xl:pt-0 mb-3">
      <div class="container max-w-xl mx-auto">
        <div class="section-inner">
          <!-- Example fade-in using Vue transition -->
          <transition
            enter-active-class="transition duration-700 ease-out"
            enter-from-class="opacity-0 translate-y-12"
            enter-to-class="opacity-100 translate-y-0"
          >
            <div v-if="showContent" class="flex flex-col items-center">
              <!-- Add content here if needed -->
            </div>
          </transition>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const showContent = ref(false);

onMounted(() => {
  // Trigger the animation after mount
  setTimeout(() => {
    showContent.value = true;
  }, 300);
});
</script>
