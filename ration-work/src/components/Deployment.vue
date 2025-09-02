<template>
  <div
    id="hero_header"
    class="hero-header section panel overflow-hidden bg-white"
  >

    <div class="section-outer panel pt-9 lg:pt-10 pb-6 sm:pb-8 lg:pb-9">
      <div class="container">
        <div class="section-inner panel mt-2 sm:mt-4 lg:mt-0">
          <!-- Title & Subtitle -->
          <div
            class="flex flex-col items-center gap-3 lg:gap-4 mb-4 sm:mb-6 lg:mb-8 mx-auto text-center"
          >
            <h1
              class="h2 sm:h1 lg:text-6xl xl:text-7xl m-0 text-dark"
              style="font-family: 'PolySans Bold', sans-serif"
            >
              Deployment Plans
            </h1>
            <p
              class="text-base xl:text-lg text-dark"
              style="font-family: 'Graphik Trial', sans-serif; font-weight: 300"
            >
              Choose the deployment edition that best aligns with your organization's
              requirements, resources, and strategic objectives.
            </p>
          </div>

          <!-- Pricing Tiers -->
          <div class="mt-4">
            <div class="active">
              <div
                class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-3 justify-center"
              >
                <div
                  v-for="(tier, index) in tiers2"
                  :key="index"
                  class="tier-wrapper h-full w-full"
                >
                  <div
                    class="tier panel flex flex-col h-full gap-2 xl:gap-4 px-3 py-4 sm:p-4 lg:p-6 rounded lg:rounded-2xl shadow"
                    style="background-color: #ffffff"
                  >
                    <!-- Title & Description -->
                    <div>
                      <h3
                        class="text-xl sm:text-2xl text-dark text-center font-bold"
                        style="font-family: 'Graphik Trial', sans-serif"
                      >
                        {{ tier.title }}
                      </h3>
                      <p
                        class="text-dark text-center"
                        style="font-family: 'Inter', sans-serif; font-weight: 300"
                      >
                        {{ tier.description }}
                      </p>
                    </div>

                    <!-- Price -->
                    <div>
                      <div class="flex flex-col items-center">
                        <h5
                          class="text-3xl sm:text-4xl font-bold text-dark"
                          style="font-family: 'Graphik Trial', sans-serif"
                        >
                          {{ isYearly ? tier.yearlyPrice : tier.price }}
                          <span
                            class="text-lg text-dark font-light"
                            style="font-family: 'Graphik Trial', sans-serif"
                          >
                            {{ tier.duration }}
                          </span>
                        </h5>
                        <span
                          class="text-sm text-dark"
                          style="font-family: 'Inter', sans-serif; font-weight: 300"
                        >
                          {{ tier.priceDetails }}
                        </span>
                      </div>
                    </div>

                    <!-- Features + CTA (fills remaining height, CTA sticks to bottom) -->
                    <div class="flex-1 flex flex-col">
                      <div class="flex flex-col gap-2">
                        <div
                          v-for="(feature, idx) in tier.features"
                          :key="idx"
                          class="flex items-center gap-2 text-dark"
                          style="font-family: 'Graphik Trial', sans-serif; font-weight: 300"
                        >
                          <i
                            class="flex items-center justify-center w-5 h-4 text-white rounded-full"
                            style="background-color: #006699"
                          >
                            ✓
                          </i>
                          <span>{{ feature }}</span>
                        </div>
                      </div>

                      <div
                        class="flex flex-col items-center justify-center text-center mt-3 rounded"
                        style="background-color: #006699; margin-top: auto"
                      >
                        <router-link
                          :to="'/sign-up'"
                          class="btn btn-md sm:btn-sm lg:btn-sm text-white"
                        >
                          {{ tier.linkText }}
                        </router-link>
                      </div>
                    </div>
                    <!-- /Features + CTA -->
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Note -->
          <p class="text-center text-gray-900 opacity-70 mt-4 sm:mt-6 xl:mt-8">
            Prices exclude any applicable taxes.
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"
import { tiers2 } from "../../data/pricing"

const isYearly = ref(false)
</script>
