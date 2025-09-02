<template>
  <div id="faq" class="faq section panel">
    <div class="section-outer panel">
      <div class="container">
        <div
          class="section-inner panel mb-5"
          data-anime="onview: -200; targets: >*; translateY: [48, 0]; opacity: [0, 1]; easing: easeOutCubic; duration: 500; delay: anime.stagger(100, {start: 200});"
        >
          <div class="row child-cols-12 col-match gy-2 lg:gy-6">
            <!-- Title -->
            <div>
              <div class="vstack items-center text-center gap-2 text-dark dark:text-dark">
                <h2
                  class="h3 sm:h1 xl:display-6 m-0 text-dark dark:text-dark"
                  style="font-family: 'PolySans Trial', sans-serif"
                >
                  Frequently Asked <br />
                  <span>Questions</span>
                </h2>
              </div>
            </div>

            <!-- Accordion -->
            <div>
              <div class="panel">
                <ul
                  class="uc-accordion gap-1 max-w-full mx-auto text-dark dark:text-dark"
                  data-uc-accordion="targets: > li; multiple: false;"
                  style="font-family: 'Graphik Trial', sans-serif"
                >
                  <Accordion parentClass="panel p-3 lg:p-4 rounded-1-5 dark:bg-opacity-15" />
                </ul>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import Accordion from "../components/Accordion.vue";
</script>
