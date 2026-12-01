<template>
  <div class="book-page page-right">
    <!-- Khung viền ngoài màu đỏ đô đồng bộ 100% kích thước với bìa trái -->
    <div class="page-outer-red-frame">
      <div class="page-inner-cream-card">
        <div class="inner-gold-hairline"></div>
        <div class="card-watermark" aria-hidden="true">囍</div>

        <!-- Hồi văn triện góc truyền thống màu vàng gold -->
        <div class="fret-corner tl">
          <svg viewBox="0 0 45 45" fill="none" stroke="#c8a55c">
            <path d="M 0,45 L 0,0 L 45,0" stroke-width="2" />
            <path d="M 5,38 L 5,5 L 38,5 L 38,18 L 18,18 L 18,11 L 11,11 L 11,26 L 26,26 L 26,38 L 5,38" stroke-width="1.2" />
          </svg>
        </div>
        <div class="fret-corner tr">
          <svg viewBox="0 0 45 45" fill="none" stroke="#c8a55c">
            <path d="M 0,45 L 0,0 L 45,0" stroke-width="2" />
            <path d="M 5,38 L 5,5 L 38,5 L 38,18 L 18,18 L 18,11 L 11,11 L 11,26 L 26,26 L 26,38 L 5,38" stroke-width="1.2" />
          </svg>
        </div>
        <div class="fret-corner bl">
          <svg viewBox="0 0 45 45" fill="none" stroke="#c8a55c">
            <path d="M 0,45 L 0,0 L 45,0" stroke-width="2" />
            <path d="M 5,38 L 5,5 L 38,5 L 38,18 L 18,18 L 18,11 L 11,11 L 11,26 L 26,26 L 26,38 L 5,38" stroke-width="1.2" />
          </svg>
        </div>
        <div class="fret-corner br">
          <svg viewBox="0 0 45 45" fill="none" stroke="#c8a55c">
            <path d="M 0,45 L 0,0 L 45,0" stroke-width="2" />
            <path d="M 5,38 L 5,5 L 38,5 L 38,18 L 18,18 L 18,11 L 11,11 L 11,26 L 26,26 L 26,38 L 5,38" stroke-width="1.2" />
          </svg>
        </div>

        <!-- Hoa đào trang trí góc dưới bên phải -->
        <img
          src="/images/cherry-blossom-cluster.png"
          alt="Hoa đào"
          class="cherry-cluster-deco br"
        />

        <!-- Nội dung tiệc cưới tại nhà hàng -->
        <div class="right-banquet-content">
          <div class="symbol-double-happiness-red">
            <div class="symbol-medallion-light">
              <span class="symbol-char">囍</span>
            </div>
          </div>

          <div class="invitation-header-tag">
            <span class="txt-invite-badge">TRÂN TRỌNG KÍNH MỜI</span>
          </div>

          <div class="invitation-core-message">
            <p class="invite-msg-lead">
              ĐẾN DỰ BỮA TIỆC THÂN MẬT CHUNG VUI CÙNG GIA ĐÌNH CHÚNG TÔI
            </p>
            <div class="venue-pill-divider">
              <span class="v-line"></span>
              <span class="invite-msg-venue-intro">TẠI</span>
              <span class="v-line"></span>
            </div>
            <h2 class="venue-grand-name">Nhà Hàng Tiệc Cưới</h2>
            <p class="venue-detailed-address">
              <span class="pin-icon">📍</span>
              Lạc Nghiệp, Đơn Dương, Lâm Đồng
            </p>
          </div>

          <!-- Khung thời gian khai tiệc hoàng gia -->
          <div class="wedding-datetime-box">
            <div class="datetime-lead-badge">TIỆC MỪNG KHAI TIỆC VÀO LÚC</div>
            <div class="datetime-grid-display">
              <div class="time-col">
                <span class="time-main">11 GIỜ 30</span>
                <span class="weekday-sub">THỨ BẢY</span>
              </div>
              <div class="sep-line"></div>
              <div class="day-col">
                <span class="day-number">02</span>
                <span class="year-label">NĂM 2027</span>
              </div>
              <div class="sep-line"></div>
              <div class="month-col">
                <span class="month-main">THÁNG 01</span>
                <span class="weekday-sub">DƯƠNG LỊCH</span>
              </div>
            </div>
            <div class="lunar-date-sub">
              (Nhằm ngày 25 tháng 11 năm Bính Ngọ)
            </div>
          </div>

          <!-- Nút chỉ đường đến nhà hàng -->
          <div class="banquet-direction-wrap">
            <a
              href="https://maps.app.goo.gl/zBoH1bQ1mVQpnUQ37"
              target="_blank"
              rel="noopener noreferrer"
              class="btn-mini-direction"
              title="Chỉ dẫn đường đi đến nhà hàng trên Google Maps"
              @click.stop
            >
              <span class="direction-compass">🧭</span>
              <span class="direction-text">Chỉ Đường Nhà Hàng</span>
              <span class="direction-arrow">↗</span>
            </a>
          </div>

          <!-- Lời cảm ơn -->
          <div class="invitation-footer-courtesy">
            <p class="courtesy-p1">Sự hiện diện của Quý vị là niềm vinh hạnh cho gia đình chúng tôi.</p>
            <p class="courtesy-p2">Rất hân hạnh được đón tiếp!</p>
            <p class="courtesy-sign">✦ Kính mời ✦</p>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.book-page.page-right {
  flex: 1;
  position: relative;
  background: #7a1219;
  padding: 10px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.page-outer-red-frame {
  width: 100%;
  height: 100%;
  background: #7a1219;
  padding: 8px;
  box-sizing: border-box;
  border-radius: 6px;
  display: flex;
}

.page-inner-cream-card {
  width: 100%;
  height: 100%;
  background: radial-gradient(circle at 50% 30%, #ffffff 0%, #fdf8ef 58%, #f6ebd9 100%);
  border: 1.5px solid rgba(208, 170, 94, 0.85);
  box-sizing: border-box;
  position: relative;
  overflow: hidden;
  padding: 18px 22px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow:
    inset 0 0 42px rgba(200, 165, 92, 0.14),
    0 2px 10px rgba(45, 8, 14, 0.2);
  border-radius: 7px;
}

.inner-gold-hairline {
  position: absolute;
  inset: 5px;
  border: 1px solid rgba(208, 170, 94, 0.35);
  border-radius: 5px;
  pointer-events: none;
  z-index: 3;
}

.card-watermark {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-family: var(--font-serif);
  font-size: 210px;
  font-weight: 700;
  color: rgba(143, 46, 54, 0.038);
  pointer-events: none;
  user-select: none;
  z-index: 1;
  line-height: 1;
}

/* Fret Corners */
.fret-corner {
  position: absolute;
  width: 32px;
  height: 32px;
  pointer-events: none;
  z-index: 4;
}

.fret-corner.tl { top: 8px; left: 8px; }
.fret-corner.tr { top: 8px; right: 8px; transform: scaleX(-1); }
.fret-corner.bl { bottom: 8px; left: 8px; transform: scaleY(-1); }
.fret-corner.br { bottom: 8px; right: 8px; transform: scale(-1); }

/* Cherry Blossom Watercolor Sprigs */
.cherry-cluster-deco {
  position: absolute;
  pointer-events: none;
  z-index: 3;
  width: 112px;
  height: 112px;
  object-fit: contain;
  mix-blend-mode: multiply;
  opacity: 0.85;
}

.cherry-cluster-deco.br {
  bottom: -15px;
  right: -15px;
  transform: scaleX(-1);
}

/* Content Layout */
.right-banquet-content {
  position: relative;
  z-index: 5;
  text-align: center;
  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
  height: 100%;
  padding: 4px 6px;
}

/* Red Double Happiness Medallion */
.symbol-double-happiness-red {
  display: flex;
  justify-content: center;
  align-items: center;
}

.symbol-medallion-light {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 30%, #ffffff 0%, #fbf0da 100%);
  border: 1.5px solid #d4af37;
  box-shadow:
    0 4px 12px rgba(140, 24, 34, 0.12),
    inset 0 0 0 3px rgba(255, 255, 255, 0.85);
  display: flex;
  align-items: center;
  justify-content: center;
}

.symbol-char {
  font-family: var(--font-serif);
  font-size: 28px;
  font-weight: 700;
  line-height: 1;
  color: #8c1822;
  text-shadow: 0 1px 2px rgba(140, 24, 34, 0.15);
}

.invitation-header-tag {
  margin: 2px 0;
}

.txt-invite-badge {
  font-family: var(--font-serif);
  font-size: 13.5px;
  letter-spacing: 3px;
  font-weight: 700;
  color: #7a1219;
  text-transform: uppercase;
  border-bottom: 1.5px solid #d4af37;
  padding-bottom: 3px;
  display: inline-block;
}

/* Core Message */
.invitation-core-message {
  margin: 2px 0;
}

.invite-msg-lead {
  font-family: var(--font-serif);
  font-size: 11px;
  letter-spacing: 1px;
  font-weight: 600;
  color: #554433;
  margin: 0 0 4px;
  text-transform: uppercase;
  line-height: 1.4;
}

.venue-pill-divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-bottom: 2px;
}

.v-line {
  width: 28px;
  height: 1px;
  background: linear-gradient(90deg, transparent, #c8a55c, transparent);
}

.invite-msg-venue-intro {
  font-size: 10.5px;
  letter-spacing: 2.2px;
  color: #8c765c;
  font-weight: 600;
}

.venue-grand-name {
  font-family: var(--font-script);
  font-size: 38px;
  line-height: 1.15;
  background: linear-gradient(135deg, #6e0f17 0%, #9b1d28 50%, #7a1219 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  font-weight: normal;
  margin: 1px 0 3px;
  filter: drop-shadow(0 1px 2px rgba(140, 24, 34, 0.15));
}

.venue-detailed-address {
  font-size: 12px;
  color: #4e3f32;
  line-height: 1.4;
  margin: 0 auto;
  max-width: 92%;
  font-weight: 500;
}

.pin-icon {
  color: #a23946;
}

/* Luxury Royal Date and Time Card */
.wedding-datetime-box {
  background: linear-gradient(180deg, #ffffff 0%, #fdf8ee 100%);
  border: 1.5px solid rgba(208, 170, 94, 0.72);
  border-radius: 12px;
  padding: 10px 12px 9px;
  margin: 4px 0;
  box-shadow:
    0 8px 22px rgba(74, 59, 47, 0.09),
    inset 0 1px 0 rgba(255, 255, 255, 0.9);
}

.datetime-lead-badge {
  display: inline-block;
  font-family: var(--font-serif);
  font-size: 10px;
  letter-spacing: 1.4px;
  font-weight: 700;
  color: #fff7e2;
  background: linear-gradient(135deg, #8c1822 0%, #a52431 100%);
  border: 1px solid rgba(240, 210, 138, 0.65);
  padding: 2.5px 14px;
  border-radius: 999px;
  margin-bottom: 7px;
  box-shadow: 0 3px 8px rgba(140, 24, 34, 0.2);
}

.datetime-grid-display {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.time-col, .month-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.time-main, .month-main {
  font-family: var(--font-serif);
  font-size: 13.5px;
  font-weight: 700;
  color: #4b3928;
  letter-spacing: 0.8px;
}

.weekday-sub {
  font-family: var(--font-serif);
  font-size: 9.5px;
  letter-spacing: 1.2px;
  color: #8c765c;
  font-weight: 600;
  margin-top: 2px;
}

.sep-line {
  width: 1px;
  height: 38px;
  background: linear-gradient(to bottom, transparent, #c8a55c, transparent);
}

.day-col {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 62px;
}

.day-number {
  font-family: var(--font-serif);
  font-size: 36px;
  font-weight: 700;
  line-height: 1;
  color: #8c1822;
  letter-spacing: 1px;
  text-shadow: 0 2px 6px rgba(140, 24, 34, 0.14);
}

.year-label {
  font-family: var(--font-serif);
  font-size: 9.5px;
  letter-spacing: 1.6px;
  color: #8c765c;
  font-weight: 600;
  margin-top: 2px;
}

.lunar-date-sub {
  font-size: 11px;
  font-style: italic;
  color: #7a6a58;
  margin-top: 5px;
}

/* Direction Button */
.banquet-direction-wrap {
  display: flex;
  justify-content: center;
  margin: 2px 0;
}

.btn-mini-direction {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 16px;
  background: linear-gradient(135deg, #ffffff 0%, #faf0dc 100%);
  border: 1.5px solid #c8a55c;
  border-radius: 50px;
  color: #8f2e36;
  text-decoration: none;
  box-shadow: 0 4px 14px rgba(200, 165, 92, 0.25);
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  cursor: pointer;
  white-space: nowrap;
}

.btn-mini-direction:hover {
  background: linear-gradient(135deg, #8f2e36 0%, #a52431 100%);
  border-color: #8f2e36;
  color: #ffffff;
  transform: translateY(-2px);
  box-shadow: 0 6px 18px rgba(143, 46, 54, 0.38);
}

.direction-compass {
  font-size: 13px;
  line-height: 1;
  transition: transform 0.4s ease;
}

.btn-mini-direction:hover .direction-compass {
  transform: rotate(45deg) scale(1.15);
}

.direction-text {
  font-family: var(--font-serif);
  font-size: 11.5px;
  font-weight: 700;
  letter-spacing: 0.5px;
  line-height: 1;
}

.direction-arrow {
  font-size: 10px;
  font-weight: bold;
  color: #c8a55c;
  transition: all 0.3s ease;
}

.btn-mini-direction:hover .direction-arrow {
  color: #ffd778;
  transform: translate(2px, -2px);
}

/* Courtesy Footer */
.invitation-footer-courtesy {
  margin-top: 2px;
}

.courtesy-p1 {
  font-size: 11px;
  color: #635343;
  line-height: 1.4;
  margin: 0 0 2px;
}

.courtesy-p2 {
  font-size: 10.5px;
  font-style: italic;
  color: #8c765c;
  margin: 0 0 2px;
}

.courtesy-sign {
  font-family: var(--font-serif);
  font-size: 12.5px;
  font-weight: 700;
  letter-spacing: 1.5px;
  color: #8c1822;
  margin: 0;
}

/* Responsive: Mobile & Tablet */
@media (max-width: 992px) {
  .book-page.page-right {
    padding: 6px;
    height: 100%;
  }

  .page-outer-red-frame {
    padding: 4px;
    border-radius: 4px;
  }

  .page-inner-cream-card {
    padding: 12px 14px;
    height: 100%;
    border-radius: 7px;
  }
}

@media (max-width: 576px) {
  .book-page.page-right {
    padding: 4px;
    height: 100%;
  }

  .page-outer-red-frame {
    padding: 4px;
  }

  .page-inner-cream-card {
    padding: 10px 10px;
    height: 100%;
    border-radius: 7px;
  }

  .fret-corner {
    width: 24px;
    height: 24px;
  }

  .fret-corner.tl { top: 5px; left: 5px; }
  .fret-corner.tr { top: 5px; right: 5px; }
  .fret-corner.bl { bottom: 5px; left: 5px; }
  .fret-corner.br { bottom: 5px; right: 5px; }

  .cherry-cluster-deco {
    width: 78px;
    height: 78px;
  }

  .symbol-medallion-light {
    width: 40px;
    height: 40px;
  }

  .symbol-char {
    font-size: 22px;
  }

  .txt-invite-badge {
    font-size: 12px;
    letter-spacing: 2px;
  }

  .invite-msg-lead {
    font-size: 10px;
  }

  .venue-grand-name {
    font-size: 30px;
  }

  .venue-detailed-address {
    font-size: 11px;
  }

  .day-number {
    font-size: 30px;
  }

  .time-main, .month-main {
    font-size: 12px;
  }

  .courtesy-p1 {
    font-size: 10.5px;
  }
}
</style>
