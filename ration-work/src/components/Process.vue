<template>
  <div id="faq" class="faq section panel scrollSpysection">
    <div class="section-outer panel py-8 xl:py-12">
      <div class="container max-w-7xl mx-auto px-4">
        <div
          class="section-inner panel"
          data-anime="onview: -100; targets: >*; translateY: [48, 0]; opacity: [0, 1]; easing: easeOutCubic; duration: 500; delay: anime.stagger(100, {start: 200});"
        >
          <div class="faq-inner panel row child-cols-12 lg:child-cols justify-between g-4">
            <!-- LEFT COLUMN -->
            <div class="lg:col-5 sticky-element">
              <div
                class="uc-sticky-placeholder"
                style="height: 0; width: 0; margin: 0"
                hidden
              />
              <div class="panel vstack items-start gap-2 uc-sticky">
                <div class="cstack gap-1 py-1 px-3">
                  <span class="d-inline-block w-4px h-4px" />
                  <span class="fs-8 fw-bold text-uppercase">Why choose Ration</span>
                </div>
                <h2
                  class="h3 lg:h2 m-0"
                  style="font-family: 'PolySans Bold', sans-serif; color: #00141f"
                >
                  Easily extendable. Thoughtful UI/UX. Flexible Pricing.
                </h2>
                <p class="fs-6 lg:fs-5">
                  At the heart of all modules are APIs that make adding features
                  simple. Or designing a well thought-out user interface a bliss.
                  And we embrace open source tools, keeping cost low.
                </p>
                <RouterLink
                  to="/page-contact"
                  class="btn btn-sm lg:btn-md px-3 mt-2"
                  style="background-color: #006699; color: #ffffff"
                >
                  <span>Get Started</span>
                  <i
                    class="icon icon-narrow unicon-arrow-right fw-bold rtl:rotate-180"
                  />
                </RouterLink>
              </div>
            </div>

            <!-- RIGHT COLUMN -->
            <div class="lg:col-6">
              <div class="panel">
                <div class="section-outer panel">
                  <div class="container lg:max-w-lg">
                    <div class="section-inner panel">
                      <div
                        class="row child-cols-6 g-2 col-match"
                        data-anime="targets: >*; translateY: [48, 0]; opacity: [0, 1]; easing: easeOutCubic; duration: 500; delay: anime.stagger(100, {start: 500});"
                      >
                        <div
                          v-for="(card, index) in cards"
                          :key="index"
                          class="justify-content-center"
                        >
                          <div
                            class="vstack items-start gap-2 lg:gap-2 p-3 xl:p-4 text-dark dark:text-dark dark:bg-gradient-45 rounded-1-5 mb-5 w-auto border border-gray-200"
                            style="background-color: #ffffffff; font-family: 'Graphik Regular', sans-serif; font-weight: 600"
                          >
                            <span
                              class="icon w-48px h-48px cstack bg-blue-100 rounded-default"
                            >
                              <img
                                class="w-24px text-dark dark:text-dark"
                                :alt="card.alt"
                                :src="card.src"
                                width="24"
                                height="24"
                                data-uc-svg=""
                              />
                            </span>
                            <span
                              class="fs-6 fw-bold mb-narrow text-inherit text-left"
                            >
                              <h5 class="m-0">{{ card.title }}</h5>
                              <p
                                class="mt-1 small"
                                style="font-family: 'Graphik Regular', sans-serif; font-weight: 400"
                              >
                                {{ card.subtitle }}
                              </p>
                            </span>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <!-- END RIGHT -->
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { cards } from "../../data/process"; // same as Next.js but plain JS export
</script>
