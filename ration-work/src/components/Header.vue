<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";
// import { useRouter } from "vue-router";

// state
const prevScrollPos = ref(0);
const scrollingUp = ref(false);

// const router = useRouter();

const openMobileMenu = () => {
  // replicate your "@/utils/toggleMobileMenu"
  // implement how you handle mobile menu open/close here
  console.log("open mobile menu");
};

onMounted(() => {
  prevScrollPos.value = window.pageYOffset;

  const handleScroll = () => {
    const currentScrollPos = window.pageYOffset;
    const isScrollingUp = currentScrollPos < prevScrollPos.value;

    scrollingUp.value = currentScrollPos <= 80 ? false : isScrollingUp;
    prevScrollPos.value = currentScrollPos;
  };

  window.addEventListener("scroll", handleScroll);

  const header = document.querySelector(".header-nine .uc-navbar-container");
  const menuItems = document.querySelectorAll(".header-nine .has-dd-menu");

  if (header && menuItems.length > 0) {
    const handleMouseEnter = () =>
      header.classList.remove("uc-navbar-transparent");
    const handleMouseLeave = () =>
      header.classList.add("uc-navbar-transparent");

    menuItems.forEach((item) => {
      item.addEventListener("mouseenter", handleMouseEnter);
      item.addEventListener("mouseleave", handleMouseLeave);
    });

    onBeforeUnmount(() => {
      window.removeEventListener("scroll", handleScroll);
      menuItems.forEach((item) => {
        item.removeEventListener("mouseenter", handleMouseEnter);
        item.removeEventListener("mouseleave", handleMouseLeave);
      });
    });
  }
});
</script>

<template>
  <header
    class="uc-header header-nine uc-navbar-sticky-wrap z-999 uc-sticky"
    :class="{
      'uc-sticky-below uc-sticky-fixed headerFixed':
        scrollingUp || prevScrollPos > 80,
    }"
    data-uc-sticky="start: 100vh; show-on-up: true; animation: uc-animation-slide-top; sel-target: .uc-navbar-container; cls-active: uc-navbar-sticky; cls-inactive: uc-navbar-transparent; end: !*;"
    style="z-index: 3000"
  >
    <nav
      class="uc-navbar-container uc-navbar-float z-1"
      :class="prevScrollPos > 80 ? 'uc-navbar-sticky' : 'uc-navbar-transparent'"
      data-anime="translateY: [-40, 0]; opacity: [0, 1]; easing: easeOutExpo; duration: 750; delay: 0;"
      :style="{
        backgroundColor: prevScrollPos > 80 ? '#005B77FF' : 'transparent',
        transition: 'background-color 0.3s ease, backdrop-filter 0.3s ease',
        transform: 'translateY(0px)',
        opacity: 1,
        zIndex: 3000,
      }"
    >
      <div class="uc-navbar-main" style="--uc-nav-height: 80px">
        <div class="container">
          <div
            class="uc-navbar min-h-64px lg:min-h-50px text-white "
            data-uc-navbar="animation: uc-animation-slide-top-small; duration: 150;"
          >
            <!-- Left Logo -->
            <div class="uc-navbar-left">
              <div class="uc-logo ltr:ms-1 rtl:me-1">
                <RouterLink
                  class="panel text-none"
                  to="/home-9"
                  style="width: 140px"
                >
                  <img
                    class="dark:d-none"
                    alt="Lexend"
                    src="/assets/images/common/ration_logo.png"
                    width="148"
                    height="39"
                  />
                  <img
                    class="d-none dark:d-block"
                    alt="Lexend"
                    src="/assets/images/common/ration_logo.png"
                    width="120"
                    height="33.79"
                  />
                </RouterLink>
              </div>
            </div>

            <!-- Center Navigation -->
            <div
              class="uc-navbar-center"
              style="font-family: 'Inter', sans-serif"
            >
              <ul
                class="uc-navbar-nav fs-5 fw-bold gap-3 lg:gap-4 d-none lg:d-flex"
              >
                <li><a href="/#home">Home</a></li>
                <li><a href="/#features">Features</a></li>
                <li><a href="/#plans">Pricing</a></li>
                <li><a href="/#contact">Docs</a></li>
                <li><a href="/#contact">Contact</a></li>
              </ul>
            </div>

            <!-- Right Actions -->
            <div class="uc-navbar-right">
              <a
                href="#"
                class="btn btn-md xl:btn-lg border border-dark dark:border-white dark:border-opacity-15 w-auto"
                style="
                  background-color: #fbfcfdff;
                  color: #006699;
                  width: 122px;
                  height: 40px;
                  border-radius: 4px;
                  padding: 8px 16px;
                  gap: 10px;
                  font-family: 'Inter', sans-serif;
                "
              >
                <span>Get Started</span>
              </a>
              <a
                class="btn btn-md w-48px h-48px d-inline-flex lg:d-none"
                @click="openMobileMenu"
              >
                <i class="icon icon-2 unicon-menu"></i>
              </a>
            </div>
          </div>
        </div>
      </div>
    </nav>
  </header>
</template>
