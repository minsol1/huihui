<template>
  <div class="phone-shell">
    <!-- Status Bar (empty spacer) -->
    <div class="status-bar"></div>

    <!-- Scrollable Content (header + timeline all scroll together) -->
    <div class="content-area" ref="contentRef">
      <!-- Header Section (scrolls with content) -->
      <div class="header-section">
        <div class="header">
          <div class="header-left">
            <p class="date-text">{{ formattedDate }}</p>
            <div class="greeting-row">
              <span class="greeting-text">안녕하세요,</span>
              <div class="name-row">
                <span class="greeting-text">{{ userName }}</span>
                <span class="greeting-text">님</span>
                <span class="wave-emoji">👋</span>
              </div>
            </div>
          </div>
          <button class="bell-btn" aria-label="알림">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <path
                d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"
                stroke="rgba(0,0,0,0.88)"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <path
                d="M13.73 21a2 2 0 0 1-3.46 0"
                stroke="rgba(0,0,0,0.88)"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
          </button>
        </div>

        <div class="vault-row">
          <div class="vault-info">
            <p class="vault-title">프라이빗 볼트모드</p>
            <p class="vault-subtitle">인증을 통해서만 볼 수 있어요</p>
          </div>
          <button
            class="toggle-btn"
            :class="{ active: vaultEnabled }"
            @click="vaultEnabled = !vaultEnabled"
            aria-label="프라이빗 볼트 토글"
          >
            <span class="toggle-thumb">
              <svg v-if="!vaultEnabled" width="15" height="16" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="11" width="18" height="11" rx="2" stroke="rgba(0,0,0,0.25)" stroke-width="2" />
                <path d="M7 11V7a5 5 0 0 1 9.9-1" stroke="rgba(0,0,0,0.25)" stroke-width="2" stroke-linecap="round" />
              </svg>
              <svg v-else width="15" height="16" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="11" width="18" height="11" rx="2" stroke="#0958D9" stroke-width="2" />
                <path d="M7 11V7a5 5 0 0 1 10 0v4" stroke="#0958D9" stroke-width="2" stroke-linecap="round" />
              </svg>
            </span>
          </button>
        </div>

        <!-- Search area — observed by IntersectionObserver -->
        <div class="search-area" ref="searchRef">
          <div class="search-bar">
            <div class="search-inner">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                <circle cx="11" cy="11" r="8" stroke="rgba(0,0,0,0.45)" stroke-width="2" />
                <line
                  x1="21"
                  y1="21"
                  x2="16.65"
                  y2="16.65"
                  stroke="rgba(0,0,0,0.45)"
                  stroke-width="2"
                  stroke-linecap="round"
                />
              </svg>
              <input v-model="searchQuery" type="text" placeholder="검색" class="search-input" />
            </div>
            <button v-if="searchQuery" class="clear-btn" @click="searchQuery = ''" aria-label="검색 지우기">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                <circle cx="12" cy="12" r="9" stroke="#52525C" stroke-width="2" />
                <line x1="9" y1="9" x2="15" y2="15" stroke="#52525C" stroke-width="2" stroke-linecap="round" />
                <line x1="15" y1="9" x2="9" y2="15" stroke="#52525C" stroke-width="2" stroke-linecap="round" />
              </svg>
            </button>
          </div>
          <button class="filter-btn" aria-label="필터">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none">
              <line x1="21" y1="4" x2="14" y2="4" stroke="#4096FF" stroke-width="2.5" stroke-linecap="round" />
              <line x1="10" y1="4" x2="3" y2="4" stroke="#4096FF" stroke-width="2.5" stroke-linecap="round" />
              <line x1="21" y1="12" x2="12" y2="12" stroke="#4096FF" stroke-width="2.5" stroke-linecap="round" />
              <line x1="8" y1="12" x2="3" y2="12" stroke="#4096FF" stroke-width="2.5" stroke-linecap="round" />
              <line x1="21" y1="20" x2="16" y2="20" stroke="#4096FF" stroke-width="2.5" stroke-linecap="round" />
              <line x1="12" y1="20" x2="3" y2="20" stroke="#4096FF" stroke-width="2.5" stroke-linecap="round" />
              <circle cx="12" cy="4" r="2" fill="white" stroke="#4096FF" stroke-width="2" />
              <circle cx="10" cy="12" r="2" fill="white" stroke="#4096FF" stroke-width="2" />
              <circle cx="14" cy="20" r="2" fill="white" stroke="#4096FF" stroke-width="2" />
            </svg>
          </button>
        </div>

        <!-- Category Tabs -->
        <div class="category-nav">
          <button
            v-for="tab in tabs"
            :key="tab.key"
            class="tab-chip"
            :class="{ active: activeTab === tab.key }"
            @click="activeTab = tab.key"
          >
            <!-- ── Active state ── -->
            <template v-if="activeTab === tab.key">
              <!-- 전체: list icon directly (no circle) -->
              <template v-if="tab.key === 'all'">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" class="tab-list-icon">
                  <line
                    x1="3"
                    y1="6"
                    x2="21"
                    y2="6"
                    stroke="rgba(0,0,0,0.88)"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                  <line
                    x1="3"
                    y1="12"
                    x2="21"
                    y2="12"
                    stroke="rgba(0,0,0,0.88)"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                  <line
                    x1="3"
                    y1="18"
                    x2="21"
                    y2="18"
                    stroke="rgba(0,0,0,0.88)"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                </svg>
              </template>
              <!-- Other: colored circle + icon -->
              <template v-else>
                <div class="tab-icon-circle" :style="{ background: tab.iconBg }">
                  <svg v-if="tab.key === 'clinic'" width="16" height="16" viewBox="0 0 24 24" fill="none">
                    <path
                      d="M22 12h-4l-3 9L9 3l-3 9H2"
                      :stroke="tab.iconColor"
                      stroke-width="2"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                  </svg>
                  <svg v-else-if="tab.key === 'prescription'" width="16" height="16" viewBox="0 0 24 24" fill="none">
                    <path
                      d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"
                      :stroke="tab.iconColor"
                      stroke-width="2"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                    <path
                      d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"
                      :stroke="tab.iconColor"
                      stroke-width="2"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                  </svg>
                  <svg v-else-if="tab.key === 'test'" width="14" height="16" viewBox="0 0 24 24" fill="none">
                    <path
                      d="M9 3H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V5a2 2 0 0 0-2-2h-3"
                      :stroke="tab.iconColor"
                      stroke-width="2"
                    />
                    <path
                      d="M14 2H10a1 1 0 0 0-1 1v2a1 1 0 0 0 1 1h4a1 1 0 0 0 1-1V3a1 1 0 0 0-1-1Z"
                      :stroke="tab.iconColor"
                      stroke-width="2"
                    />
                    <line
                      x1="8"
                      y1="13"
                      x2="16"
                      y2="13"
                      :stroke="tab.iconColor"
                      stroke-width="2"
                      stroke-linecap="round"
                    />
                    <line
                      x1="8"
                      y1="17"
                      x2="13"
                      y2="17"
                      :stroke="tab.iconColor"
                      stroke-width="2"
                      stroke-linecap="round"
                    />
                  </svg>
                  <svg v-else-if="tab.key === 'self'" width="16" height="14" viewBox="0 0 24 24" fill="none">
                    <path
                      d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78Z"
                      :stroke="tab.iconColor"
                      stroke-width="2"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                  </svg>
                  <svg v-else-if="tab.key === 'procedure'" width="16" height="16" viewBox="0 0 24 24" fill="none">
                    <circle cx="12" cy="12" r="9" :stroke="tab.iconColor" stroke-width="2" />
                    <path d="M9.5 9.5l5 5m0-5l-5 5" :stroke="tab.iconColor" stroke-width="2" stroke-linecap="round" />
                  </svg>
                </div>
              </template>
              <span class="tab-label tab-label-active">{{ tab.label }}</span>
            </template>

            <!-- ── Inactive state: text only ── -->
            <template v-else>
              <span class="tab-label tab-label-inactive">{{ tab.label }}</span>
            </template>
          </button>
        </div>
      </div>

      <!-- Empty State -->
      <template v-if="!hasRecords">
        <div class="empty-card">
          <div class="clipboard-icon">
            <svg width="77" height="81" viewBox="0 0 77 81" fill="none">
              <rect x="8" y="12" width="55" height="65" rx="6" fill="#BAE0FF" />
              <rect x="13" y="17" width="45" height="55" rx="4" fill="white" />
              <rect x="24" y="4" width="22" height="16" rx="4" fill="#4096FF" />
              <rect x="28" y="8" width="14" height="8" rx="2" fill="#1677FF" />
              <line x1="20" y1="30" x2="50" y2="30" stroke="#BAE0FF" stroke-width="3" stroke-linecap="round" />
              <line x1="20" y1="38" x2="50" y2="38" stroke="#BAE0FF" stroke-width="3" stroke-linecap="round" />
              <line x1="20" y1="46" x2="40" y2="46" stroke="#BAE0FF" stroke-width="3" stroke-linecap="round" />
              <circle cx="58" cy="62" r="14" fill="#FFD6E7" />
              <line x1="58" y1="56" x2="58" y2="68" stroke="#FF4D94" stroke-width="2.5" stroke-linecap="round" />
              <line x1="52" y1="62" x2="64" y2="62" stroke="#FF4D94" stroke-width="2.5" stroke-linecap="round" />
            </svg>
          </div>
          <h2 class="empty-title">첫 기록을 추가해 볼까요?</h2>
          <p class="empty-desc">진료기록, 처방전, 검사 결과 등<br />무엇이든 안전하게 저장할 수 있어요.</p>
          <button class="add-btn" @click="addFirstRecord">첫 기록 추가하기</button>
        </div>
      </template>

      <!-- Timeline -->
      <template v-else>
        <template v-for="group in filteredGroups" :key="group.date">
          <div class="date-section-header">
            <span class="date-section-label">{{ group.dateLabel }}</span>
            <span v-if="group.isToday" class="today-badge">오늘</span>
          </div>
          <div v-for="record in group.records" :key="record.id" class="record-card">
            <div class="card-body">
              <div class="record-icon-wrap" :style="{ background: getCategoryConfig(record.category).bg }">
                <svg v-if="record.category === 'clinic'" width="20" height="20" viewBox="0 0 24 24" fill="none">
                  <path
                    d="M22 12h-4l-3 9L9 3l-3 9H2"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
                <svg
                  v-else-if="record.category === 'prescription'"
                  width="20"
                  height="20"
                  viewBox="0 0 24 24"
                  fill="none"
                >
                  <path
                    d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                  <path
                    d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
                <svg v-else-if="record.category === 'test'" width="20" height="20" viewBox="0 0 24 24" fill="none">
                  <path
                    d="M9 3H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V5a2 2 0 0 0-2-2h-3"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                  />
                  <path
                    d="M14 2H10a1 1 0 0 0-1 1v2a1 1 0 0 0 1 1h4a1 1 0 0 0 1-1V3a1 1 0 0 0-1-1Z"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                  />
                  <line
                    x1="8"
                    y1="13"
                    x2="16"
                    y2="13"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                  <line
                    x1="8"
                    y1="17"
                    x2="13"
                    y2="17"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                </svg>
                <svg v-else-if="record.category === 'self'" width="20" height="20" viewBox="0 0 24 24" fill="none">
                  <path
                    d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78Z"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
                <svg v-else-if="record.category === 'procedure'" width="20" height="20" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="12" r="9" :stroke="getCategoryConfig(record.category).color" stroke-width="2" />
                  <path
                    d="M9.5 9.5l5 5m0-5l-5 5"
                    :stroke="getCategoryConfig(record.category).color"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                </svg>
              </div>
              <div class="card-info">
                <div class="card-title-row">
                  <span class="card-title">{{ record.title }}</span>
                  <span class="card-time">{{ record.time }}</span>
                </div>
                <p class="card-subtitle">{{ record.subtitle }}</p>
                <p class="card-main">{{ record.mainText }}</p>
                <p class="card-sub">{{ record.subText }}</p>
              </div>
            </div>
            <div class="card-footer">
              <span class="card-footer-text">{{ record.footerLeft }}</span>
              <span class="card-divider">|</span>
              <span class="card-cost">{{ record.cost }}</span>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" class="card-arrow">
                <path
                  d="M9 18l6-6-6-6"
                  stroke="rgba(0,0,0,0.25)"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
            </div>
          </div>
        </template>

        <div v-if="isLoading" class="loading-row">
          <div class="loading-dots">
            <span class="dot dot1"></span>
            <span class="dot dot2"></span>
          </div>
          <span class="loading-text">2025년 3월 기록 불러오는 중 ...</span>
        </div>
        <div class="timeline-bottom-spacer"></div>
      </template>
    </div>

    <!-- Bottom Time Filter: fixed above nav when search is out of view -->
    <transition name="slide-up">
      <div v-if="showBottomFilter" class="bottom-filter">
        <div class="bottom-filter-inner">
          <button
            v-for="f in timeFilters"
            :key="f.key"
            class="time-filter-btn"
            :class="{ active: activeTimeFilter === f.key }"
            @click="activeTimeFilter = f.key"
          >
            {{ f.label }}
          </button>
        </div>
      </div>
    </transition>

    <!-- Bottom Navigation -->
    <nav class="bottom-nav">
      <div class="nav-items">
        <button
          v-for="item in navItems"
          :key="item.key"
          class="nav-item"
          :class="{ 'nav-add': item.key === 'add' }"
          @click="activeNav = item.key"
          :aria-label="item.label"
        >
          <template v-if="item.key === 'add'">
            <div class="fab-ring">
              <div class="fab-circle">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <line x1="12" y1="5" x2="12" y2="19" stroke="white" stroke-width="3" stroke-linecap="round" />
                  <line x1="5" y1="12" x2="19" y2="12" stroke="white" stroke-width="3" stroke-linecap="round" />
                </svg>
              </div>
            </div>
          </template>
          <template v-else-if="item.key === 'home'">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <path
                d="M3 9.5L12 3L21 9.5V20a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V9.5Z"
                :stroke="activeNav === 'home' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <path
                d="M9 21V12h6v9"
                :stroke="activeNav === 'home' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <circle cx="12" cy="9" r="1.5" :fill="activeNav === 'home' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'" />
            </svg>
            <span class="nav-label" :class="{ 'label-active': activeNav === 'home' }">{{ item.label }}</span>
          </template>
          <template v-else-if="item.key === 'share'">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <circle
                cx="18"
                cy="5"
                r="3"
                :stroke="activeNav === 'share' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
              />
              <circle
                cx="6"
                cy="12"
                r="3"
                :stroke="activeNav === 'share' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
              />
              <circle
                cx="18"
                cy="19"
                r="3"
                :stroke="activeNav === 'share' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
              />
              <line
                x1="8.59"
                y1="13.51"
                x2="15.42"
                y2="17.49"
                :stroke="activeNav === 'share' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
              />
              <line
                x1="15.41"
                y1="6.51"
                x2="8.59"
                y2="10.49"
                :stroke="activeNav === 'share' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
              />
            </svg>
            <span class="nav-label">{{ item.label }}</span>
          </template>
          <template v-else-if="item.key === 'chat'">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <rect
                x="3"
                y="4"
                width="18"
                height="13"
                rx="3"
                :stroke="activeNav === 'chat' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
              />
              <circle cx="8" cy="10.5" r="1.5" :fill="activeNav === 'chat' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'" />
              <circle
                cx="12"
                cy="10.5"
                r="1.5"
                :fill="activeNav === 'chat' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
              />
              <circle
                cx="16"
                cy="10.5"
                r="1.5"
                :fill="activeNav === 'chat' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
              />
              <path
                d="M7 17v3l4-3"
                :stroke="activeNav === 'chat' ? 'rgba(0,0,0,0.88)' : 'rgba(0,0,0,0.25)'"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
            <span class="nav-label">{{ item.label }}</span>
          </template>
          <template v-else-if="item.key === 'my'">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" style="opacity: 0.5">
              <circle cx="12" cy="8" r="4" stroke="rgba(0,0,0,0.25)" stroke-width="2" />
              <path d="M4 20c0-4 3.6-7 8-7s8 3 8 7" stroke="rgba(0,0,0,0.25)" stroke-width="2" stroke-linecap="round" />
            </svg>
            <span class="nav-label">{{ item.label }}</span>
          </template>
        </button>
      </div>
    </nav>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from "vue";

const userName = ref("김유진");
const vaultEnabled = ref(false);
const searchQuery = ref("");
const activeTab = ref("all");
const activeNav = ref("home");
const hasRecords = ref(false);
const isLoading = ref(false);
const activeTimeFilter = ref("all");

const contentRef = ref(null);
const searchRef = ref(null);
const searchScrolledOut = ref(false);
let intersectionObserver = null;

const showBottomFilter = computed(() => hasRecords.value && searchScrolledOut.value);

const tabs = [
  { key: "all", label: "전체", iconBg: null, iconColor: "rgba(0,0,0,0.88)" },
  { key: "clinic", label: "진료", iconBg: "#B5F5EC", iconColor: "#002329" },
  { key: "prescription", label: "처방", iconBg: "#D6E4FF", iconColor: "#030852" },
  { key: "test", label: "검사", iconBg: "#FFF1B8", iconColor: "#613400" },
  { key: "self", label: "셀프", iconBg: "#D9F7BE", iconColor: "#092B00" },
  { key: "procedure", label: "시술", iconBg: "#FFD6E7", iconColor: "#520339" },
];

const navItems = [
  { key: "home", label: "홈" },
  { key: "share", label: "공유" },
  { key: "add", label: "+" },
  { key: "chat", label: "챗봇" },
  { key: "my", label: "아이" },
];

const timeFilters = [
  { key: "year", label: "년" },
  { key: "month", label: "월" },
  { key: "day", label: "일" },
  { key: "all", label: "전체" },
];

const allRecords = ref([
  {
    id: 1,
    date: "2025-05-01",
    time: "오전 10:30",
    category: "clinic",
    title: "내과 외래 진료",
    subtitle: "서울중앙병원(내과)",
    mainText: "급성 위염 및 역류성 식도염",
    subText: "주요 증상: 상복부 통증 및 속쓰림",
    footerLeft: "김민철 과장",
    cost: "12,500원",
  },
  {
    id: 2,
    date: "2025-05-01",
    time: "오전 9:30",
    category: "prescription",
    title: "급성 위염약 처방",
    subtitle: "메디칼약국",
    mainText: "위염/식도염 약 (3일분)",
    subText: "아스피린 정 100mg 외 3건",
    footerLeft: "식후 30분, 하루 3회",
    cost: "5,800원",
  },
  {
    id: 3,
    date: "2025-04-29",
    time: "오후 7:30",
    category: "test",
    title: "혈액 검사",
    subtitle: "연세세브란스병원 종합검진센터",
    mainText: "정밀 혈액 검사 결과",
    subText: "간 수치 일부 정상 범위 초과",
    footerLeft: "-",
    cost: "210,000원",
  },
  {
    id: 4,
    date: "2025-04-29",
    time: "오후 3:30",
    category: "clinic",
    title: "내과 외래 진료",
    subtitle: "서울중앙병원(내과)",
    mainText: "급성 위염 및 역류성 식도염",
    subText: "주요 증상: 상복부 통증 및 속쓰림",
    footerLeft: "김민철 과장",
    cost: "12,500원",
  },
  {
    id: 5,
    date: "2025-04-10",
    time: "오전 11:30",
    category: "procedure",
    title: "피부과 시술",
    subtitle: "아름다운피부과",
    mainText: "레이저 리프팅 시술 (울쎄라)",
    subText: "얼굴 전체, 시술 후 홍조 발생 가능, 재생 크림 도포 필요",
    footerLeft: "-",
    cost: "340,000원",
  },
  {
    id: 6,
    date: "2025-04-10",
    time: "오전 10:30",
    category: "self",
    title: "혈압 셀프 검사",
    subtitle: "내 집",
    mainText: "혈압 120/80mmHg",
    subText: "정상 범위 유지",
    footerLeft: "Watch 연동 완료",
    cost: "-",
  },
]);

const categoryConfig = {
  clinic: { bg: "#E6FFFB", color: "#08979C" },
  prescription: { bg: "#E6F4FF", color: "#0958D9" },
  test: { bg: "#FFF7E6", color: "#D46B08" },
  self: { bg: "#F6FFED", color: "#389E0D" },
  procedure: { bg: "#FFF0F6", color: "#C41D7F" },
};

function getCategoryConfig(category) {
  return categoryConfig[category] || categoryConfig.clinic;
}

const filteredGroups = computed(() => {
  const filtered =
    activeTab.value === "all" ? allRecords.value : allRecords.value.filter((r) => r.category === activeTab.value);

  const groups = {};
  filtered.forEach((r) => {
    if (!groups[r.date]) groups[r.date] = [];
    groups[r.date].push(r);
  });

  return Object.entries(groups)
    .sort(([a], [b]) => b.localeCompare(a))
    .map(([date, records]) => {
      const [y, m, d] = date.split("-").map(Number);
      return {
        date,
        dateLabel: `${y}년 ${m}월 ${d}일`,
        isToday: date === "2025-05-01",
        records,
      };
    });
});

const formattedDate = computed(() => {
  const now = new Date();
  const days = ["일요일", "월요일", "화요일", "수요일", "목요일", "금요일", "토요일"];
  return `${now.getFullYear()}년 ${now.getMonth() + 1}월 ${now.getDate()}일 ${days[now.getDay()]}`;
});

onMounted(async () => {
  await nextTick();
  intersectionObserver = new IntersectionObserver(
    ([entry]) => {
      searchScrolledOut.value = !entry.isIntersecting;
    },
    {
      root: contentRef.value,
      threshold: 0,
    },
  );
  if (searchRef.value) {
    intersectionObserver.observe(searchRef.value);
  }
});

onUnmounted(() => {
  intersectionObserver?.disconnect();
});

function addFirstRecord() {
  hasRecords.value = true;
  isLoading.value = true;
  if (contentRef.value) contentRef.value.scrollTop = 0;
  setTimeout(() => {
    isLoading.value = false;
  }, 2500);
}
</script>

<style scoped>
/* ── Phone shell ── */
.phone-shell {
  position: relative;
  width: 375px;
  height: 812px;
  background: #ffffff;
  border-radius: 36px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 24px 64px rgba(0, 0, 0, 0.18);
  flex-shrink: 0;
}

/* ── Status Bar ── */
.status-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 17px 16px 0;
  height: 47px;
  flex-shrink: 0;
  background: #e6f4ff;
}
.status-time {
  font-family: "SF Pro", "Pretendard", sans-serif;
  font-weight: 590;
  font-size: 17px;
  line-height: 22px;
  color: rgba(0, 0, 0, 0.88);
}
.status-icons {
  display: flex;
  align-items: center;
  gap: 7px;
}

/* ── Scrollable Content ── */
.content-area {
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden;
  scrollbar-width: none;
}
.content-area::-webkit-scrollbar {
  display: none;
}

/* ── Header Section (scrolls with content) ── */
.header-section {
  background: linear-gradient(180deg, #e6f4ff 0%, #ffffff 100%);
}

.header {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px 8px;
}
.header-left {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.date-text {
  font-size: 14px;
  font-weight: 400;
  line-height: 145%;
  color: rgba(0, 0, 0, 0.65);
}
.greeting-row {
  display: flex;
  flex-direction: row;
  align-items: center;
  flex-wrap: wrap;
}
.greeting-text {
  font-size: 18px;
  font-weight: 600;
  line-height: 145%;
  color: rgba(0, 0, 0, 0.88);
}
.name-row {
  display: flex;
  align-items: center;
  gap: 2px;
  margin-left: 4px;
}
.wave-emoji {
  font-size: 18px;
  line-height: 1;
  margin-left: 2px;
}
.bell-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  flex-shrink: 0;
}

/* ── Vault ── */
.vault-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 7px 24px;
}
.vault-info {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.vault-title {
  font-size: 16px;
  font-weight: 700;
  line-height: 130%;
  color: rgba(0, 0, 0, 0.88);
}
.vault-subtitle {
  font-size: 14px;
  font-weight: 400;
  line-height: 145%;
  color: rgba(0, 0, 0, 0.88);
}
.toggle-btn {
  width: 86px;
  height: 43px;
  background: #e5e5e5;
  border: 1px solid #d9d9d9;
  border-radius: 333px;
  padding: 4px;
  display: flex;
  align-items: center;
  transition:
    background 0.25s,
    border-color 0.25s;
  cursor: pointer;
}
.toggle-btn.active {
  background: #bae0ff;
  border-color: #91caff;
  justify-content: flex-end;
}
.toggle-thumb {
  width: 35px;
  height: 35px;
  background: #ffffff;
  border: 1px solid #f0f0f0;
  border-radius: 333px;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* ── Search ── */
.search-area {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10px 24px;
  gap: 8px;
}
.search-bar {
  flex: 1;
  height: 56px;
  background: #ffffff;
  border-radius: 14px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  gap: 8px;
}
.search-inner {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
}
.search-input {
  font-size: 16px;
  font-weight: 400;
  color: rgba(0, 0, 0, 0.45);
  width: 100%;
  background: transparent;
  border: none;
  outline: none;
  font-family: "Pretendard", sans-serif;
}
.search-input::placeholder {
  color: rgba(0, 0, 0, 0.45);
}
.clear-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  background: none;
  border: none;
  cursor: pointer;
}
.filter-btn {
  width: 50.5px;
  height: 50.5px;
  background: #bae0ff;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  border: none;
  cursor: pointer;
}

/* ── Category Tabs ── */
.category-nav {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
  padding: 10px 0;
  gap: 0;
  overflow-x: auto;
  scrollbar-width: none;
}
.category-nav::-webkit-scrollbar {
  display: none;
}

.tab-chip {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  justify-content: flex-start;
  padding: 10px;
  gap: 3px;
  border-radius: 14px;
  background: transparent;
  border: none;
  cursor: pointer;
  white-space: nowrap;
  transition:
    background 0.2s,
    width 0.2s;
  min-width: 48px;
  height: 43px;
}
.tab-chip.active {
  align-items: center;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 16px;
  box-shadow: 0 8px 4px 0 rgba(207, 211, 254, 0.2);
  gap: 8px;
  height: 52px;
}

.tab-icon-circle {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.tab-list-icon {
  flex-shrink: 0;
}

.tab-label {
  font-size: 16px;
  font-weight: 600;
  line-height: 145%;
  font-family: "Pretendard", sans-serif;
}
.tab-label-active {
  color: rgba(0, 0, 0, 0.878);
}
.tab-label-inactive {
  color: rgba(0, 0, 0, 0.451);
}

/* ── Empty State ── */
.empty-card {
  margin: 16px 20px;
  background: #ffffff;
  border-radius: 24px;
  padding: 28px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
}
.clipboard-icon {
  display: flex;
  align-items: center;
  justify-content: center;
}
.empty-title {
  font-size: 20px;
  font-weight: 700;
  line-height: 130%;
  color: rgba(0, 0, 0, 0.88);
  text-align: center;
  font-family: "Pretendard", sans-serif;
}
.empty-desc {
  font-size: 16px;
  font-weight: 400;
  line-height: 145%;
  color: rgba(0, 0, 0, 0.65);
  text-align: center;
  font-family: "Pretendard", sans-serif;
}
.add-btn {
  width: 100%;
  height: 54px;
  background: #1677ff;
  border-radius: 14px;
  font-size: 16px;
  font-weight: 500;
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
  cursor: pointer;
  border: none;
  font-family: "Pretendard", sans-serif;
}
.add-btn:hover {
  background: #0958d9;
}

/* ── Timeline ── */
.date-section-header {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 16px 20px 8px;
}
.date-section-label {
  font-size: 14px;
  font-weight: 600;
  color: rgba(0, 0, 0, 0.65);
  line-height: 145%;
  font-family: "Pretendard", sans-serif;
}
.today-badge {
  font-size: 12px;
  font-weight: 600;
  color: #1677ff;
  background: #e6f4ff;
  border-radius: 100px;
  padding: 2px 10px;
  line-height: 18px;
  font-family: "Pretendard", sans-serif;
}

/* ── Record Card ── */
.record-card {
  margin: 0 20px 10px;
  background: #ffffff;
  border-radius: 16px;
  overflow: hidden;
}
.card-body {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  padding: 14px 16px 10px;
  gap: 12px;
}
.record-icon-wrap {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-top: 2px;
}
.card-info {
  flex: 1;
  min-width: 0;
}
.card-title-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2px;
}
.card-title {
  font-size: 15px;
  font-weight: 600;
  color: rgba(0, 0, 0, 0.88);
  line-height: 145%;
  font-family: "Pretendard", sans-serif;
}
.card-time {
  font-size: 12px;
  font-weight: 400;
  color: rgba(0, 0, 0, 0.45);
  flex-shrink: 0;
  margin-left: 8px;
  font-family: "Pretendard", sans-serif;
}
.card-subtitle {
  font-size: 13px;
  font-weight: 400;
  color: rgba(0, 0, 0, 0.45);
  line-height: 145%;
  margin-bottom: 6px;
  font-family: "Pretendard", sans-serif;
}
.card-main {
  font-size: 15px;
  font-weight: 700;
  color: rgba(0, 0, 0, 0.88);
  line-height: 145%;
  margin-bottom: 2px;
  font-family: "Pretendard", sans-serif;
}
.card-sub {
  font-size: 13px;
  font-weight: 400;
  color: rgba(0, 0, 0, 0.65);
  line-height: 145%;
  font-family: "Pretendard", sans-serif;
}
.card-footer {
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 10px 16px;
  gap: 6px;
  border-top: 1px solid rgba(0, 0, 0, 0.06);
}
.card-footer-text {
  font-size: 13px;
  font-weight: 400;
  color: rgba(0, 0, 0, 0.45);
  font-family: "Pretendard", sans-serif;
}
.card-divider {
  font-size: 13px;
  color: rgba(0, 0, 0, 0.2);
}
.card-cost {
  font-size: 13px;
  font-weight: 600;
  color: rgba(0, 0, 0, 0.65);
  flex: 1;
  font-family: "Pretendard", sans-serif;
}
.card-arrow {
  flex-shrink: 0;
}

/* ── Loading ── */
.loading-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 20px 16px;
}
.loading-dots {
  display: flex;
  gap: 6px;
}
.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #91caff;
  animation: pulse 1.2s ease-in-out infinite;
}
.dot2 {
  animation-delay: 0.4s;
}
@keyframes pulse {
  0%,
  100% {
    opacity: 0.3;
    transform: scale(0.8);
  }
  50% {
    opacity: 1;
    transform: scale(1.1);
  }
}
.loading-text {
  font-size: 13px;
  font-weight: 400;
  color: rgba(0, 0, 0, 0.45);
  font-family: "Pretendard", sans-serif;
}
.timeline-bottom-spacer {
  height: 8px;
}

/* ── Bottom Filter Bar (floating overlay above nav) ── */
.bottom-filter {
  position: absolute;
  bottom: 104px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: center;
  z-index: 20;
  pointer-events: none;
}
.bottom-filter-inner {
  pointer-events: auto;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
  padding: 6px 8px;
  gap: 2px;
  background: rgba(0, 0, 0, 0.65);
  border-radius: 100px;
}
.time-filter-btn {
  padding: 7px 18px;
  border-radius: 100px;
  font-size: 14px;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.65);
  background: transparent;
  border: none;
  transition:
    background 0.15s,
    color 0.15s;
  cursor: pointer;
  font-family: "Pretendard", sans-serif;
}
.time-filter-btn.active {
  background: #ffffff;
  color: rgba(0, 0, 0, 0.88);
  font-weight: 600;
}

.slide-up-enter-active,
.slide-up-leave-active {
  transition:
    opacity 0.25s ease,
    transform 0.25s ease;
}
.slide-up-enter-from,
.slide-up-leave-to {
  opacity: 0;
  transform: translateY(8px);
}

/* ── Bottom Nav ── */
.bottom-nav {
  height: 94px;
  background: #ffffff;
  box-shadow: 0 -1px 20px #e6f4ff;
  border-radius: 24px 24px 0 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 0 10px 26px;
  flex-shrink: 0;
}
.nav-items {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 35px;
  width: 309px;
  height: 68px;
}
.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
}
.nav-add {
  position: relative;
  width: 68px;
  height: 68px;
}
.fab-ring {
  position: absolute;
  width: 68px;
  height: 68px;
  border: 9px solid #ffffff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
.fab-circle {
  width: 50px;
  height: 50px;
  background: #4096ff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
}
.fab-circle:hover {
  background: #1677ff;
}
.nav-label {
  font-size: 14px;
  font-weight: 400;
  color: rgba(0, 0, 0, 0.45);
  text-align: center;
  font-family: "Pretendard", sans-serif;
}
.label-active {
  font-weight: 600;
  color: rgba(0, 0, 0, 0.88);
}
</style>
