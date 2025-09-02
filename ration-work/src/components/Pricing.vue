<script setup>
import { ref } from "vue";
import { tiers3 } from "../../data/pricing"; // ✅ import same as in Next.js

// toggle between monthly/yearly
const isYearly = ref(false);
</script>

<template>
  <div
    id="hero_header"
    class="hero-header section panel overflow-hidden"
    style="background-color: #FFFFFFFF;"
  >
    <div
      class="position-absolute top-0 start-0 end-0 min-h-screen overflow-hidden hidden lg:block"
      data-anime="targets: >*; scale: [0, 1]; opacity: [0, 1]; easing: spring(1, 80, 10, 0); duration: 450; delay: anime.stagger(100, {start: 750});"
    >
      <div class="position-absolute rotate-45" style="top: 30%; left: 18%;"></div>
      <div class="position-absolute rotate-45" style="top: 15%; right: 18%;"></div>
    </div>

    <div class="section-outer panel pt-9 lg:pt-10 pb-6 sm:pb-8 lg:pb-9">
      <div class="container max-w-xl">
        <div class="section-inner panel mt-2 sm:mt-4 lg:mt-0">
          <!-- Heading -->
          <div
            class="vstack items-center gap-3 lg:gap-4 mb-4 sm:mb-6 lg:mb-8 max-w-750px mx-auto text-center"
            data-anime="targets: >*; translateY: [48, 0]; opacity: [0, 1]; easing: spring(1, 80, 10, 0); duration: 450; delay: anime.stagger(100, {start: 200});"
          >
            <h1
              class="h2 sm:h1 lg:display-6 xl:display-5 m-0 text-dark dark:text-dark"
              style="font-family: 'PolySans Bold', sans-serif;"
            >
              Pricing Plans
            </h1>
            <p
              class="fs-6 xl:fs-5 text-dark dark:text-dark"
              style="font-family: 'Graphik Trial', sans-serif; font-weight: light;"
            >
              Choose the deployment edition that best aligns with your
              organization's requirements, resources, and strategic objectives.
            </p>
          </div>

          <!-- Pricing Cards -->
          <div class="uc-switcher pricing-switcher mt-4">
            <div class="uc-active">
              <div
                class="row child-cols-12 sm:child-cols-6 xl:child-cols-4 col-match justify-center g-2 lg:g-4"
                data-anime="onview: -100; targets: >*; translateY: [48, 0]; opacity: [0, 1]; easing: spring(1, 80, 10, 0); duration: 450; delay: anime.stagger(100, {start: 400});"
              >
                <div
                  v-for="(tier, index) in tiers3"
                  :key="index"
                  class="tier-wrapper"
                >
                  <div
                    class="tier panel vstack gap-2 xl:gap-4 px-3 py-4 sm:p-4 lg:p-6 rounded lg:rounded-2"
                    :style="{ backgroundColor: index % 2 === 0 ? '#F4FCFF' : '#F8F4F1' }"
                  >
                    <!-- Title & Description -->
                    <div class="panel">
                      <h3
                        class="title h5 sm:h4 text-dark dark:text-dark"
                        style="font-family: 'Graphik Trial', sans-serif; font-weight: bold;"
                      >
                        {{ tier.title }}
                      </h3>
                      <p
                        class="desc text-dark dark:text-dark"
                        style="font-family: 'inter', sans-serif; font-weight: light;"
                      >
                        {{ tier.description }}
                      </p>
                    </div>

                    <!-- Price -->
                    <div class="panel">
                      <div class="panel vstack gap-narrow">
                        <h5
                          class="title h3 sm:h2 m-0 dark:text-dark"
                          style="font-family: 'Graphik Trial', sans-serif; font-weight: bold;"
                        >
                          {{ isYearly ? tier.yearlyPrice : tier.price }}
                          <span
                            class="fs-2 text-dark dark:text-dark"
                            style="font-family: 'Graphik Trial', sans-serif; font-weight: 200;"
                          >
                            {{ tier.duration }}
                          </span>
                        </h5>

                        <span
                          class="fs-7 text-dark dark:text-dark"
                          style="font-family: 'inter', sans-serif; font-weight: light;"
                        >
                          {{ tier.priceDetails }}
                        </span>

                        <!-- Button -->
                        <div class="vstack gap-1 justify-center text-center mt-3 text-dark dark:text-dark">
                          <div
                            class="vstack gap-1 justify-center text-center mt-3 text-dark dark:text-dark rounded"
                            style="background-color: #006699;"
                          >
                            <RouterLink
                              :to="'/sign-up'"
                              class="btn btn-md sm:btn-sm lg:btn-sm text-white"
                              :style="{ backgroundColor: tier.title === 'Enterprise' ? '#002233' : '#006699' }"
                            >
                              {{ tier.linkText }}
                            </RouterLink>
                          </div>

                          <span class="fs-7 opacity-70 min-h-24px">
                            {{ tier.linkSubtext }}
                          </span>
                        </div>
                      </div>
                    </div>

                    <!-- Features -->
                    <div class="panel">
                      <div class="panel vstack gap-2">
                        <span class="fs-6 fw-bold dark:text-dark">
                          {{
                            tier.title === "Essentials"
                              ? "Key features:"
                              : `Everything in ${
                                  tier.title === "Business" ? "Essentials" : "Business"
                                }, plus:`
                          }}
                        </span>
                        <div
                          v-for="(feature, idx) in tier.features"
                          :key="idx"
                          class="hstack gap-1 fs-8 text-dark dark:text-dark"
                          style="font-family: 'Graphik trial', sans-serif; font-weight: light;"
                        >
                          <i
                            class="cstack w-16px h-16px text-white rounded-circle unicon-checkmark fw-bold"
                            style="background-color: #006699;"
                          />
                          <span>{{ feature }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Footer Note -->
          <p
            class="text-center text-gray-900 dark:text-white text-opacity-70 mt-4 sm:mt-6 xl:mt-8"
            data-anime="onview: -100; translateY: [48, 0]; opacity: [0, 1]; easing: spring(1, 80, 10, 0); duration: 450; delay: 0;"
          >
            Prices exclude any applicable taxes.
          </p>
        </div>
      </div>
    </div>
  </div>
</template>
