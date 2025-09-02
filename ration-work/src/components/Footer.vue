<template>
  <footer
    id="uc-footer"
    class="uc-footer panel overflow-hidden dark:text-dark"
  >
    <div class="footer-outer py-4 lg:py-6 xl:py-10 dark:text-dark">
      <div class="uc-footer-content">
        <div class="container">
          <div class="uc-footer-inner vstack gap-4 lg:gap-6 xl:gap-8 mt-md-40">
            <div class="uc-footer-widgets panel">
              <div class="row child-cols-6 md:child-cols col-match g-4">
                <!-- Left Section -->
                <div class="col-12 md:col-6">
                  <div class="panel vstack items-start gap-3 xl:gap-4 md:max-w-1/2">
                    <div>
                      <RouterLink to="/" style="width: 140px;">
                        <img
                          alt="Lexend"
                          src="/assets/images/common/Stack bold.svg"
                          width="150"
                          height="34"
                        />
                      </RouterLink>
                      <p
                        class="lg:fs-5 mt-2 fw-medium"
                        style="font-family: 'Graphik Regular', sans-serif; font-weight: light;"
                      >
                        Choose the deployment edition that best aligns with
                        your organization's requirements, resources, and
                        strategic objectives.
                      </p>
                    </div>
                  </div>
                </div>

                <!-- Dynamic Footer Links -->
                <div
                  v-for="(section, index) in footerLinks5"
                  :key="index"
                  :class="section.className || ''"
                >
                  <ul class="nav-y gap-2">
                    <li
                      class="fs-7 text-uppercase mb-2 dark:text-dark"
                      style="font-family: 'inter', sans-serif; font-weight: 800; letter-spacing: 2px;"
                    >
                      {{ section.title }}
                    </li>
                    <li
                      v-for="(link, linkIndex) in section.links"
                      :key="linkIndex"
                      style="font-family: 'Graphik Regular', sans-serif; font-weight: light;"
                    >
                      <RouterLink v-if="link.href.startsWith('/')" :to="link.href">
                        {{ link.text }}
                      </RouterLink>
                      <a v-else :href="link.href">{{ link.text }}</a>
                    </li>
                  </ul>
                </div>
              </div>
            </div>

            <!-- Footer Bottom -->
            <div class="uc-footer-bottom panel vstack md:hstack gap-2 justify-between items-center text-center pt-4 lg:pt-6 border-top dark:text-dark">
              <p>Ration © {{ currentYear }}, All rights reserved.</p>
              <ul class="nav-x gap-1">
                <li>
                  <RouterLink to="/page-privacy">Privacy policy</RouterLink>
                </li>
                <li class="mx-2 lg:mx-3">
                  <RouterLink to="/page-terms">Terms of use</RouterLink>
                </li>
                <li>
                  <a href="#" class="btn btn-sm p-0 w-32px h-32px rounded-circle">
                    <i class="icon icon-1 unicon-logo-facebook"></i>
                  </a>
                </li>
                <li>
                  <a href="#" class="btn btn-sm p-0 w-32px h-32px rounded-circle">
                    <i class="icon icon-1 unicon-logo-x-filled"></i>
                  </a>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
// import { RouterLink } from "vue-router";
import { footerLinks5 } from "../../data/footer";

const currentYear = new Date().getFullYear();
</script>
