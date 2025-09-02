<template>
  <div
    id="hero_header"
    class="hero-header section relative"
    style="background-color: #002233"
  >
    <div class="mb-[150px]">
      <div class="relative py-6 lg:py-8 xl:py-10 min-h-[700px]">
        <!-- Decorative Circles -->
        <div
          class="w-[750px] h-[750px] absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 rounded-full border border-dashed border-gray-300 dark:border-gray-600"
        />
        <div
          class="w-[1000px] h-[1000px] absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 rounded-full border border-dashed border-gray-300 dark:border-gray-600"
        />
        <div
          class="w-[1280px] h-[1280px] absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 rounded-full border border-dashed border-gray-300 dark:border-gray-600"
        />

        <!-- Gradient overlay
        <div
          class="absolute inset-0 bg-gradient-to-b from-white dark:from-gray-700 via-transparent to-white dark:to-gray-800"
        /> -->

        <!-- Blurred Circle -->
        <div
          class="absolute top-0 left-1/2 -translate-x-1/2 w-[1000px] h-[500px] bg-gray-300 dark:bg-white rounded-full blur-[10px] mix-blend-overlay"
        />

        <!-- Content -->
        <div class="container mx-auto relative z-10">
          <div class="flex flex-col items-center text-center px-4 lg:px-0">
            <!-- Heading with Typed.js -->
            <h2
              class="text-3xl xl:text-5xl font-bold text-white"
              style="font-family: 'PolySans Trial', sans-serif"
            >
              Communicate and Collaborate
              <span style="color: #006699">
                <vue-typed-js
                  :strings="['Seamlessly.', 'Swiftly.', 'Securely.']"
                  :type-speed="80"
                  :back-speed="50"
                  :back-delay="1500"
                  :loop="true"
                >
                  <span></span>
                </vue-typed-js>
              </span>
            </h2>

            <!-- Description -->
            <p
              class="text-lg lg:text-xl mt-6 mb-6 text-white"
              style="font-family: 'Graphik', sans-serif"
            >
              Ration is your All-In-One hub for communication, collaboration and
              productivity.
            </p>

            <!-- Buttons -->
            <div
              class="flex justify-center gap-4 mt-4 mb-10 flex-wrap"
            >
              <a
                href="#"
                class="btn px-6 py-2 rounded-md border border-dark dark:border-white"
                style="
                  background-color: #006699;
                  width: 159px;
                  height: 40px;
                  font-family: 'Inter', sans-serif;
                  color: white;
                "
              >
                Join Waitlist
              </a>
              <a
                href="#"
                class="btn px-6 py-2 rounded-md"
                style="
                  width: 159px;
                  height: 40px;
                  font-family: 'Inter', sans-serif;
                  color: #ffffff;
                "
              >
                Learn More
              </a>
            </div>

            <!-- Big Screenshot -->
            <div
              class="absolute left-1/2 transform -translate-x-1/2"
              style="width: 986px; height: 745px; top: 390px; z-index: 100"
            >
              <img
                src="/assets/images/common/big_screenshot.png"
                alt="Descriptive Alt Text"
                class="rotate-0 opacity-100"
              />
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import VueTypedJs from "vue-typed-js";
</script>
