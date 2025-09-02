<template>
  <div class="section-inner panel bg-[#F8FBFC]">
    <div
      class="vstack items-center gap-3 lg:gap-4 mt-6 sm:mb-6 max-w-[750px] mx-auto text-center"
      data-anime="targets: >*; translateY: [48, 0]; opacity: [0, 1]; easing: spring(1, 80, 10, 0); duration: 450; delay: anime.stagger(100, {start: 200});"
    >
      <h1
        class="h2 sm:h1 lg:display-6 xl:display-5 mt-7 text-dark dark:text-dark"
        style="font-family: 'PolySans Bold', sans-serif"
      >
        Powering
        <span style="color: #006699">Productivity</span>, Simplifying Work
      </h1>

      <p
        class="fs-6 xl:fs-5 text-dark dark:text-dark mt-6"
        style="font-family: 'Graphik Trial', sans-serif; font-weight: 300;"
      >
        With Ration, you get more than just tools, you get a seamless ecosystem
        that simplifies communication, streamlines workflows, and powers
        productivity at every level.
      </p>
    </div>

    <!-- Image positioned at the bottom -->
    <div class="flex justify-center items-center relative">
      <img
        src="/assets/images/common/productivity.svg"
        alt="Descriptive Alt Text"
        class="rotate-0 opacity-100"
        style="z-index: 10; margin-top: -3rem;"
      />
    </div>
  </div>
</template>

<script setup>
// No script needed for static content
</script>
