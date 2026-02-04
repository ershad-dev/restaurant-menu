<template>
  <header class="header">
    <!-- پس‌زمینه شیشه‌ای -->
    <div class="header-bg"></div>

    <div class="header-content">
      <!-- برند -->
      <div
        class="brand"
        @mouseover="brandHover = true"
        @mouseleave="brandHover = false"
      >
        <h1 :class="{ hovered: brandHover }">Ershad Food</h1>
      </div>

      <!-- تصویر غذا (دسکتاپ) -->
      <div class="food-banner">
        <img :src="foodImage" alt="Food" />
      </div>

      <!-- ناوبری دسکتاپ -->
      <nav class="nav-desktop">
        <ul>
          <li v-for="link in links" :key="link.name">
            <a
              :href="link.href"
              :class="{ active: currentRoute === link.href }"
              @click.prevent="navigate(link.href)"
            >
              {{ link.name }}
            </a>
          </li>
        </ul>
      </nav>

      <!-- جستجوی دسکتاپ -->
      <div class="search-desktop">
        <input
          type="text"
          placeholder="جستجو..."
          v-model="searchText"
          @input="emitSearch"
        />
        <button @click="emitSearch">🔍</button>
      </div>

      <!-- منوی موبایل -->
      <div class="mobile-menu">
        <button class="burger" @click="toggleMobile">
          ☰
        </button>

        <!-- overlay برای بستن -->
        <div
          v-if="mobileOpen"
          class="mobile-overlay"
          @click="closeMobile"
        ></div>

        <transition name="slide-fade">
          <div v-if="mobileOpen" class="mobile-nav">
            <ul>
              <li v-for="link in links" :key="link.name">
                <a
                  :href="link.href"
                  :class="{ active: currentRoute === link.href }"
                  @click.prevent="navigate(link.href); closeMobile()"
                >
                  {{ link.name }}
                </a>
              </li>
            </ul>

            <!-- جستجوی موبایل -->
            <div class="search-mobile">
              <button @click="showMobileSearch = !showMobileSearch">
                🔍
              </button>
              <transition name="fade">
                <input
                  v-if="showMobileSearch"
                  type="text"
                  placeholder="جستجو..."
                  v-model="searchText"
                  @input="emitSearch"
                />
              </transition>
            </div>
          </div>
        </transition>
      </div>
    </div>
  </header>
</template>

<script>
import foodImage from "@/assets/images/header.webp";

export default {
  name: "Header",
data() {
  return {
    foodImage, // ✅ این خیلی مهمه
      
      links: [
        { name: "خانه", href: "/" },
        { name: "منو", href: "/menu" },
        { name: "تماس با ما", href: "/contact" },
      ],
      currentRoute: "/",
      brandHover: false,
      mobileOpen: false,
      showMobileSearch: false,
      searchText: "",
    };
  },
  methods: {
    navigate(href) {
      this.currentRoute = href;
    },
    emitSearch() {
      this.$emit("search", this.searchText);
    },
    toggleMobile() {
      this.mobileOpen = !this.mobileOpen;
      if (!this.mobileOpen) {
        this.showMobileSearch = false;
      }
    },
    closeMobile() {
      this.mobileOpen = false;
      this.showMobileSearch = false;
    },
  },
};
</script>

<style scoped>
/* ================= HEADER ================= */
.header {
  position: relative;
  width: 100%;
  font-family: "Lalezar", cursive;
  z-index: 1500; /* ✅ بالاتر از CategoryNav (1200) */
}

/* پس‌زمینه شیشه‌ای */
.header-bg {
  position: absolute;
  inset: 0;
  backdrop-filter: blur(12px);
  background-color: rgba(15, 15, 15, 0.85);
  z-index: 1;
}

.header-content {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 30px;
  z-index: 2;
  color: #fff;
}

/* ================= BRAND ================= */
.brand h1 {
  font-size: 2rem;
  color: #ffcc00;
  transition: transform 0.3s ease, text-shadow 0.3s ease;
}
.brand h1.hovered {
  transform: scale(1.1);
  text-shadow: 0 0 15px #ffcc00;
}

/* ================= FOOD IMAGE ================= */
.food-banner img {
  width: 50px;
  height: 50px;
  object-fit: cover;
  border-radius: 100%;
}

/* ================= DESKTOP NAV ================= */
.nav-desktop ul {
  display: flex;
  gap: 25px;
  list-style: none;
}
.nav-desktop a {
  color: #fff;
  text-decoration: none;
  transition: color 0.3s ease;
}
.nav-desktop a.active,
.nav-desktop a:hover {
  color: #22c55e;
}

/* ================= DESKTOP SEARCH ================= */
.search-desktop {
  display: flex;
  gap: 5px;
}
.search-desktop input {
  padding: 5px 10px;
  border-radius: 8px;
  border: none;
  background: rgba(255, 255, 255, 0.15);
  color: #fff;
}
.search-desktop button {
  background: #ffcc00;
  border: none;
  border-radius: 8px;
  padding: 5px 10px;
}

/* ================= MOBILE ================= */
.mobile-menu {
  display: none;
}

.burger {
  background: transparent;
  border: none;
  font-size: 1.6rem;
  color: #fff;
  cursor: pointer;
}

/* overlay */
.mobile-overlay {
  position: fixed;
  inset: 0;
  z-index: 1800;
  background: transparent;
}

/* mobile nav panel */
.mobile-nav {
  position: fixed;
  top: 70px;
  right: 16px;
  left: 16px;

  background: rgba(15, 15, 15, 0.97);
  border-radius: 16px;
  padding: 18px;

  display: flex;
  flex-direction: column;
  gap: 12px;

  z-index: 2000;
  max-height: calc(100vh - 90px);
  overflow-y: auto;
}

.mobile-nav a {
  color: #ffffff;
  text-decoration: none;
}
.mobile-nav a.active,
.mobile-nav a:hover {
  color: #22c55e;
}

/* ================= MOBILE SEARCH ================= */
.search-mobile {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.search-mobile input {
  padding: 6px 10px;
  border-radius: 8px;
  border: none;
  background: rgba(255, 255, 255, 0.15);
  color: #fff;
}

/* ================= ANIMATIONS ================= */
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.3s ease;
}
.slide-fade-enter-from,
.slide-fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* ================= RESPONSIVE ================= */
@media (max-width: 768px) {
  .nav-desktop,
  .search-desktop,
  .food-banner {
    display: none;
  }
  .mobile-menu {
    display: block;
  }
}
</style>
