<template>
  <div id="cta" class="cta section panel overflow-hidden relative">
    <div
      class="section-outer panel py-8 sm:py-12 xl:py-20 mt-8 relative"
      style="background-color: #00141F"
    >
      <!-- Background Shapes -->
      <div class="hidden lg:block">
        <!-- Left Shape -->
        <div class="absolute left-0 bottom-0 mt-4">
          <img
            class="w-[200px] xl:w-[250px] block dark:hidden"
            alt="talking"
            src="/assets/images/template/1.svg"
            width="195"
            height="254"
          />
          <img
            class="w-[200px] xl:w-[250px] hidden dark:block"
            alt="talking-dark"
            src="/assets/images/template/1.svg"
            width="195"
            height="254"
          />
        </div>

        <!-- Right Shape -->
        <div class="absolute top-0 right-0">
          <img
            class="w-[200px] xl:w-[250px] block dark:hidden"
            alt="chatting"
            src="/assets/images/template/Shape.svg"
            width="255"
            height="283"
          />
          <img
            class="w-[200px] xl:w-[250px] hidden dark:block"
            alt="chatting-dark"
            src="/assets/images/template/Shape.svg"
            width="255"
            height="283"
          />
        </div>
      </div>

      <!-- CTA Content -->
      <div class="container max-w-3xl relative z-10">
        <div class="section-inner panel">
          <div class="flex flex-col items-center gap-4 text-center">
            <h2
              class="text-2xl sm:text-4xl xl:text-5xl font-bold text-white"
              style="font-family: 'PolySans trial', sans-serif"
            >
              Join our Limited Testing Today
            </h2>
            <p
              class="text-base sm:text-lg text-white/70"
              style="font-family: 'Graphik', sans-serif"
            >
              Reach out to join our limited trial of Ration Messaging and
              Collaboration Platform.
            </p>
            <div class="flex justify-center mt-4">
              <button
                @click="openContactModal"
                class="btn btn-md lg:btn-sm bg-white text-[#006699] hover:bg-gray-100 rounded-md border border-white/20 hover:border-white/40 transition"
                style="font-family: 'Inter', sans-serif"
              >
                Contact Us for beta testing
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { openContactModal } from "../../utlis/toggleContactModal";
</script>
