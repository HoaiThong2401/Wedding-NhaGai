<template>
  <div class="card-book" :class="{ 'is-opened': isOpened }">
    <!-- 3D central spine fold shadow (desktop only) -->
    <div class="book-spine-shadow"></div>

    <!-- Mobile page switcher (chỉ hiển thị trên mobile/tablet <= 992px) -->
    <div class="mobile-page-tabs" @click.stop>
      <button
        type="button"
        class="mobile-tab-btn"
        :class="{ active: activeMobilePage === 'left' }"
        @click="activeMobilePage = 'left'"
      >
        💍 Lễ Vu Quy (Tư Gia)
      </button>
      <button
        type="button"
        class="mobile-tab-btn"
        :class="{ active: activeMobilePage === 'right' }"
        @click="activeMobilePage = 'right'"
      >
        🥂 Tiệc Nhà Hàng
      </button>
    </div>

    <div class="book-pages-wrapper">
      <CardPageLeft
        class="book-page-left-fold"
        :class="{ 'mobile-hidden': activeMobilePage !== 'left' }"
      />
      <CardPageRight
        class="book-page-right-fold"
        :class="{ 'mobile-hidden': activeMobilePage !== 'right' }"
      />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CardPageLeft from './CardPageLeft.vue'
import CardPageRight from './CardPageRight.vue'

defineProps({
  isOpened: {
    type: Boolean,
    default: false
  }
})

const activeMobilePage = ref('left')
</script>

<style scoped>
.card-book {
  position: absolute;
  inset: 0;
  border-radius: 16px;
  overflow: hidden;
  background: #781018;
  box-shadow: 0 35px 80px rgba(50, 10, 18, 0.35);
  opacity: 0;
  transform: scale(0.96);
  pointer-events: none;
  transition: opacity 1.1s cubic-bezier(0.16, 1, 0.3, 1) 0.2s,
              transform 1.1s cubic-bezier(0.16, 1, 0.3, 1) 0.2s;
  display: flex;
  flex-direction: column;
}

.card-book.is-opened {
  opacity: 1;
  transform: scale(1);
  pointer-events: auto;
}

.mobile-page-tabs {
  display: none;
}

.book-pages-wrapper {
  display: flex;
  width: 100%;
  flex: 1;
  min-height: 0;
}

.book-page-left-fold {
  flex: 1;
  height: 100%;
}

.book-page-right-fold {
  flex: 1;
  height: 100%;
}

/* 3D central spine fold shadow */
.book-spine-shadow {
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 28px;
  transform: translateX(-50%);
  background: linear-gradient(
    to right,
    rgba(35, 5, 10, 0.28) 0%,
    rgba(255, 235, 180, 0.45) 48%,
    rgba(255, 255, 255, 0.6) 50%,
    rgba(255, 235, 180, 0.45) 52%,
    rgba(35, 5, 10, 0.28) 100%
  );
  z-index: 15;
  pointer-events: none;
}

/* Responsive: Mobile & Tablet */
@media (max-width: 992px) {
  .card-book {
    overflow: hidden;
  }

  .book-spine-shadow {
    display: none !important;
  }

  .mobile-page-tabs {
    display: flex;
    gap: 6px;
    padding: 6px 8px 2px;
    background: #7a1219;
    z-index: 20;
    flex-shrink: 0;
  }

  .mobile-tab-btn {
    flex: 1;
    border: 1px solid rgba(223, 186, 115, 0.55);
    background: rgba(255, 255, 255, 0.08);
    color: #f7e0a3;
    font-family: var(--font-serif);
    font-size: 11.5px;
    font-weight: 700;
    padding: 6px 8px;
    border-radius: 6px;
    cursor: pointer;
    transition: all 0.25s ease;
    white-space: nowrap;
  }

  .mobile-tab-btn.active {
    background: linear-gradient(135deg, #fdf5e6 0%, #f5e2ba 100%);
    color: #7a1219;
    border-color: #dfba73;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
  }

  .book-pages-wrapper {
    display: flex;
    width: 100%;
    flex: 1;
    min-height: 0;
  }

  .book-page-left-fold,
  .book-page-right-fold {
    width: 100%;
    height: 100%;
    flex: 1;
  }

  .mobile-hidden {
    display: none !important;
  }
}
</style>
