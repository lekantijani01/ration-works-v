<template>
  <div class="section-inner panel" style="background-color: #F8FBFC">
    <!-- Title and Intro -->
    <div
      class="vstack items-center gap-3 lg:gap-4 mt-6 sm:mb-6 max-w-750px mx-auto text-center"
      data-anime="targets: >*; translateY: [48, 0]; opacity: [0, 1]; easing: spring(1, 80, 10, 0); duration: 450; delay: anime.stagger(100, {start: 200});"
    >
      <h1
        class="h2 sm:h1 lg:display-6 xl:display-5 mt-7 text-dark dark:text-dark"
        style="font-family: 'PolySans Bold', sans-serif"
      >
        Messaging . Meetings . Collaboration
      </h1>
      <p
        class="fs-6 xl:fs-5 text-dark dark:text-dark mt-6"
        style="font-family: 'Graphik Trial', sans-serif; font-weight: light"
      >
        Aside providing the whole gamut for email messaging - SMTP, IMAP, POP3
        and friends - we are focussed on extending your collaboration needs with
        more productive apps.
      </p>
    </div>

    <!-- Slideshow Container -->
    <div
      style="position: relative; display: flex; align-items: center; justify-content: center; margin-top: 2rem"
    >
      <!-- Left Navigation -->
      <button
        @click="goToPrevious"
        style="position: absolute; left: 120px; top: 50%; transform: translateY(-50%); z-index: 10; padding: 12px; border-radius: 50%; background-color: #f8f8f8; border: 1px solid #e0e0e0; cursor: pointer"
        class="hover:bg-gray-50 transition-colors"
      >
        <img
          src="/assets/images/common/icons/ArrowRight.svg"
          alt="Previous"
          style="width: 24px; height: 24px"
        />
      </button>

      <!-- Right Navigation -->
      <button
        @click="goToNext"
        style="position: absolute; right: 120px; top: 50%; transform: translateY(-50%); z-index: 10; padding: 12px; border-radius: 50%; background-color: #f8f8f8; border: 1px solid #e0e0e0; cursor: pointer"
        class="hover:bg-gray-50 transition-colors"
      >
        <img
          src="/assets/images/common/icons/ArrowLeft.svg"
          alt="Next"
          style="width: 24px; height: 24px"
        />
      </button>

      <!-- Slideshow Frame -->
      <div
        style="width: 1117px; height: 710px; border-radius: 17.39px; display: flex; transition: all 0.5s ease-in-out"
      >
        <!-- Left Side -->
        <div
          style="width: 289px; height: 710px; padding: 36px 32px; border-top-left-radius: 17.39px; border-bottom-left-radius: 17.39px; background-color: #ffffff; display: flex; flex-direction: column; transition: all 0.6s ease"
        >
          <div
            v-for="(section, index) in currentSlideData.leftSide.sections"
            :key="index"
            style="margin-bottom: 32px"
          >
            <h3
              style="font-family: 'PolySans Bold', sans-serif; font-size: 24px; font-weight: bold; color: #006699; margin-bottom: 8px"
            >
              {{ section.heading }}
            </h3>
            <p
              style="font-family: 'Graphik Trial', sans-serif; font-size: 14px; color: #666666; line-height: 1.5"
            >
              {{ section.description }}
            </p>
          </div>

          <!-- Tags -->
          <div style="margin-top: auto">
            <div
              v-for="(tag, index) in currentSlideData.leftSide.tags"
              :key="index"
              style="display: inline-block; padding: 8px 16px; background-color: #ffffff; border: 1px solid #e0e0e0; border-radius: 10px; font-size: 12px; font-family: 'Graphik Trial', sans-serif; color: #666666; margin-right: 8px; margin-bottom: 8px"
            >
              {{ tag }}
            </div>
          </div>
        </div>

        <!-- Right Side -->
        <div
          :style="{
            width: '828px',
            height: '710px',
            borderTopRightRadius: '17.39px',
            borderBottomRightRadius: '17.39px',
            backgroundImage: `url(${currentSlideData.backgroundImage})`,
            backgroundSize: 'cover',
            backgroundPosition: 'center',
            display: 'flex',
            alignItems: 'flex-end',
            justifyContent: 'flex-start',
            position: 'relative',
            transition: 'all 0.6s ease'
          }"
        >
          <!-- Overlay -->
          <div
            style="position: absolute; bottom: 0; left: 0; right: 0; background: linear-gradient(to top, rgba(0,0,0,0.7), rgba(0,0,0,0.3), transparent); padding: 40px 32px 32px; border-bottom-right-radius: 17.39px"
          >
            <h3
              style="font-family: 'PolySans Bold', sans-serif; font-size: 32px; font-weight: bold; color: #ffffff; margin-bottom: 24px; line-height: 1.2; max-width: 400px"
            >
              {{ currentSlideData.rightSide.overlayTitle }}
            </h3>
            <button
              @click="currentSlideData.rightSide.buttonAction"
              style="background-color: #ffffff; color: #000000; padding: 12px 24px; border-radius: 6px; border: none; font-family: 'Graphik Trial', sans-serif; font-size: 16px; font-weight: 500; cursor: pointer"
              class="hover:bg-gray-100 transition-colors"
            >
              {{ currentSlideData.rightSide.buttonText }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";

const currentSlide = ref(0);

const slides = [
  {
    id: 1,
    backgroundImage: "/assets/images/common/women.png",
    leftSide: {
      title: "Professional Communication",
      sections: [
        {
          heading: "Mail",
          description: "Fast, secure, and intuitive messaging for teams.",
        },
        {
          heading: "Chat",
          description:
            "Instant, reliable, and organized conversations that keep your team connected.",
        },
        {
          heading: "Contact",
          description:
            "A smarter way to manage and access all your professional connections in one place.",
        },
      ],
      tags: ["Smart mail", "Instant Conversation", "Smart Connections"],
    },
    rightSide: {
      overlayTitle:
        "Ration makes team conversations effortless, fast, secure, and always in sync.",
      buttonText: "Get Started",
      buttonAction: () => console.log("Get Started clicked"),
    },
  },
  {
    id: 2,
    backgroundImage: "assets/images/common/businessman.png",
    leftSide: {
      title: "Business Solutions",
      sections: [
        {
          heading: "Calendar",
          description:
            "Simplified scheduling that keeps everyone on the same page, every day.",
        },
        {
          heading: "Scheduling",
          description:
            "Hassle-free planning with flexibility for meetings, events, and recurring tasks.",
        },
      ],
      tags: ["Stay On Schedule", "Plan With ease"],
    },
    rightSide: {
      overlayTitle: "Plan, meet, and decide—all in one place, without the chaos.",
      buttonText: "Learn More",
      buttonAction: () => console.log("Learn More clicked"),
    },
  },
  {
    id: 3,
    backgroundImage: "assets/images/common/group.png",
    leftSide: {
      title: "Team Collaboration",
      sections: [
        {
          heading: "Task",
          description:
            "Clear, collaborative task management that drives projects forward with ease.",
        },
        {
          heading: "File",
          description:
            "Secure file storage and sharing designed for speed, safety, and accessibility.",
        },
        {
          heading: "Workflow",
          description:
            "Streamlined processes that adapt to your team and keep work moving effortlessly.",
        },
      ],
      tags: ["Get Things Done", "Secure Sharing", "Work Simplified"],
    },
    rightSide: {
      overlayTitle:
        "Bring your team together with collaborative tools that boost productivity and creativity.",
      buttonText: "Start Free Trial",
      buttonAction: () => console.log("Start Free Trial clicked"),
    },
  },
];

const goToPrevious = () => {
  currentSlide.value = (currentSlide.value - 1 + slides.length) % slides.length;
};

const goToNext = () => {
  currentSlide.value = (currentSlide.value + 1) % slides.length;
};

const currentSlideData = computed(() => slides[currentSlide.value]);

// Auto-advance every 5s
let timer;
onMounted(() => {
  timer = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % slides.length;
  }, 5000);
});
onUnmounted(() => {
  clearInterval(timer);
});
</script>
