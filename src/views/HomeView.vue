<script setup lang="ts">
  import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from "vue";
  import { RouterLink } from "vue-router";

  import AppFooter from "../components/AppFooter.vue";
  import CategorySection from "../components/CategorySection.vue";
  import SidebarMenu from "../components/SidebarMenu.vue";
  import { type Category, type SiteLink } from "../data/navigation";
  import { uiIcons } from "../icons";
  import { trackOutboundClick } from "../services/analytics";
  import { getInitialNavigationCategories, loadNavigationCategories } from "../services/navigation";
  import {
    createEmptySiteSubmissionInput,
    submitSiteSubmission,
    type SiteSubmissionInput,
  } from "../services/submissions";

  interface SearchEntry {
    categoryTitle: string;
    site: SiteLink;
    searchText: string;
  }

  const DEFAULT_ICON_URL = "/assets/images/logos/default.png";

  const categories = ref<Category[]>(getInitialNavigationCategories());
  const activeCategory = ref(categories.value[0]?.title ?? "");
  const isSidebarCollapsed = ref(false);
  const isMobileMenuVisible = ref(false);
  const isSubmissionSubmitting = ref(false);
  const isHomeMotionReady = ref(false);
  const submissionErrorMessage = ref("");
  const submissionSuccessMessage = ref("");
  const submissionForm = ref<SiteSubmissionInput>(createEmptySiteSubmissionInput());
  const submissionDialog = ref<HTMLDialogElement | null>(null);
  const submissionWebsiteInput = ref<HTMLInputElement | null>(null);

  const searchDialog = ref<HTMLDialogElement | null>(null);
  const searchInput = ref<HTMLInputElement | null>(null);
  const searchQuery = ref("");
  const activeSearchIndex = ref(0);

  const MenuIcon = uiIcons.menu;
  const CloseIcon = uiIcons.close;
  const SearchIcon = uiIcons.search;

  const totalSites = computed(() =>
    categories.value.reduce((count, category) => count + category.sites.length, 0),
  );
  const submissionDescriptionLength = computed(() => submissionForm.value.description.length);

  const allSearchEntries = computed<SearchEntry[]>(() =>
    categories.value.flatMap((category) =>
      category.sites.map((site) => ({
        categoryTitle: category.title,
        site,
        searchText: `${site.title} ${site.subTitle} ${site.displayLink} ${site.url} ${category.title}`.toLowerCase(),
      })),
    ),
  );

  const filteredSearchEntries = computed<SearchEntry[]>(() => {
    const tokens = searchQuery.value
      .trim()
      .toLowerCase()
      .split(/\s+/)
      .filter(Boolean);

    if (!tokens.length) {
      return allSearchEntries.value.slice(0, 12);
    }

    return allSearchEntries.value
      .filter((entry) => tokens.every((token) => entry.searchText.includes(token)))
      .slice(0, 30);
  });

  let resizeFrame = 0;
  let motionReadyFrame = 0;
  let revealObserver: IntersectionObserver | null = null;
  let scrollSpyObserver: IntersectionObserver | null = null;
  let visibleCategories = new Set<string>();
  const lightDismissCleanups: Array<() => void> = [];

  function isPointerOutsideDialog(event: PointerEvent, dialog: HTMLDialogElement): boolean {
    const rect = dialog.getBoundingClientRect();
    return (
      event.clientX < rect.left
      || event.clientX > rect.right
      || event.clientY < rect.top
      || event.clientY > rect.bottom
    );
  }

  function attachClosedByFallback(dialog: HTMLDialogElement, canClose: () => boolean): () => void {
    if (typeof HTMLDialogElement === "undefined" || "closedBy" in HTMLDialogElement.prototype) {
      return () => {};
    }

    let pressedOutside = false;

    const handlePointerDown = (event: PointerEvent) => {
      pressedOutside = isPointerOutsideDialog(event, dialog);
    };

    const handlePointerUp = (event: PointerEvent) => {
      if (pressedOutside && isPointerOutsideDialog(event, dialog) && canClose()) {
        dialog.close();
      }
      pressedOutside = false;
    };

    dialog.addEventListener("pointerdown", handlePointerDown);
    dialog.addEventListener("pointerup", handlePointerUp);

    return () => {
      dialog.removeEventListener("pointerdown", handlePointerDown);
      dialog.removeEventListener("pointerup", handlePointerUp);
    };
  }

  function scrollToCategory(title: string) {
    const target = document.getElementById(title);

    if (!target) {
      return;
    }

    target.scrollIntoView({ behavior: "smooth", block: "start" });
    activeCategory.value = title;
    window.history.replaceState(null, "", `/#${encodeURIComponent(title)}`);
    isMobileMenuVisible.value = false;
    document.body.classList.remove("menu-mobile-open");
  }

  function toggleSidebar() {
    isSidebarCollapsed.value = !isSidebarCollapsed.value;
  }

  function toggleMobileMenu() {
    isMobileMenuVisible.value = !isMobileMenuVisible.value;
    document.body.classList.toggle("menu-mobile-open", isMobileMenuVisible.value);
  }

  function closeMobileMenu() {
    isMobileMenuVisible.value = false;
    document.body.classList.remove("menu-mobile-open");
  }

  function resetSubmissionForm() {
    submissionForm.value = createEmptySiteSubmissionInput();
  }

  async function openSubmissionModal() {
    closeMobileMenu();
    submissionErrorMessage.value = "";
    submissionSuccessMessage.value = "";

    const dialog = submissionDialog.value;
    if (!dialog || dialog.open) {
      return;
    }

    dialog.showModal();
    await nextTick();
    submissionWebsiteInput.value?.focus();
  }

  function closeSubmissionModal() {
    if (isSubmissionSubmitting.value) {
      return;
    }

    submissionDialog.value?.close();
  }

  function handleSubmissionDialogCancel(event: Event) {
    if (isSubmissionSubmitting.value) {
      event.preventDefault();
    }
  }

  function handleSubmissionDialogClose() {
    submissionErrorMessage.value = "";
    if (submissionDialog.value) {
      submissionDialog.value.returnValue = "";
    }
  }

  async function openSearchModal() {
    closeMobileMenu();
    searchQuery.value = "";
    activeSearchIndex.value = 0;

    const dialog = searchDialog.value;
    if (!dialog || dialog.open) {
      return;
    }

    dialog.showModal();
    await nextTick();
    searchInput.value?.focus();
  }

  function closeSearchModal() {
    searchDialog.value?.close();
  }

  function handleSearchDialogClose() {
    searchQuery.value = "";
    activeSearchIndex.value = 0;
    if (searchDialog.value) {
      searchDialog.value.returnValue = "";
    }
  }

  function handleSearchKeydown(event: KeyboardEvent) {
    const count = filteredSearchEntries.value.length;

    if (!count) {
      return;
    }

    if (event.key === "ArrowDown") {
      event.preventDefault();
      activeSearchIndex.value = (activeSearchIndex.value + 1) % count;
      return;
    }

    if (event.key === "ArrowUp") {
      event.preventDefault();
      activeSearchIndex.value = (activeSearchIndex.value - 1 + count) % count;
      return;
    }

    if (event.key === "Enter") {
      const selected = filteredSearchEntries.value[activeSearchIndex.value];

      if (!selected) {
        return;
      }

      event.preventDefault();
      openSearchResult(selected);
    }
  }

  function openSearchResult(entry: SearchEntry) {
    trackOutboundClick({
      categoryTitle: entry.categoryTitle,
      destinationUrl: entry.site.url,
      displayLink: entry.site.displayLink,
      siteTitle: entry.site.title,
    });
    window.open(entry.site.url, "_blank", "noopener,noreferrer");
    closeSearchModal();
  }

  function handleSearchIconError(event: Event, site: SiteLink) {
    const img = event.target as HTMLImageElement | null;
    if (!img) {
      return;
    }

    const icon = site.icon.trim();
    const localUrl = icon && !icon.includes("/") && !icon.startsWith("http")
      ? `/assets/images/logos/${encodeURIComponent(icon)}`
      : DEFAULT_ICON_URL;
    const currentPath = new URL(img.src, window.location.origin).pathname;

    if (currentPath !== localUrl && img.dataset.fallbackStage !== "local") {
      img.dataset.fallbackStage = "local";
      img.src = localUrl;
      return;
    }

    if (currentPath !== DEFAULT_ICON_URL && img.dataset.fallbackStage !== "default") {
      img.dataset.fallbackStage = "default";
      img.src = DEFAULT_ICON_URL;
    }
  }

  async function submitSubmission() {
    submissionErrorMessage.value = "";
    submissionSuccessMessage.value = "";

    const website = submissionForm.value.website.trim();
    const description = submissionForm.value.description.trim();

    if (!website) {
      submissionErrorMessage.value = "请先填写站点地址。";
      await nextTick();
      submissionWebsiteInput.value?.focus();
      return;
    }

    if (!description) {
      submissionErrorMessage.value = "请补充站点简介，方便我判断是否收录。";
      return;
    }

    isSubmissionSubmitting.value = true;

    try {
      await submitSiteSubmission(submissionForm.value);
      resetSubmissionForm();
      submissionSuccessMessage.value = "投稿已收到，后续会尽快处理。";
    } catch (error) {
      submissionErrorMessage.value = error instanceof Error ? error.message : "投稿提交失败，请稍后再试。";
    } finally {
      isSubmissionSubmitting.value = false;
    }
  }

  function setupScrollSpyObserver() {
    if (typeof window === "undefined" || typeof IntersectionObserver === "undefined") {
      return;
    }

    scrollSpyObserver?.disconnect();
    visibleCategories = new Set();

    const sections = categories.value
      .map((category) => document.getElementById(category.title))
      .filter((element): element is HTMLElement => element !== null);

    if (!sections.length) {
      return;
    }

    scrollSpyObserver = new IntersectionObserver(
      (entries) => {
        for (const entry of entries) {
          const title = entry.target.id;
          if (entry.isIntersecting) {
            visibleCategories.add(title);
          } else {
            visibleCategories.delete(title);
          }
        }

        const topVisible = categories.value.find((category) => visibleCategories.has(category.title));
        if (topVisible && activeCategory.value !== topVisible.title) {
          activeCategory.value = topVisible.title;
        }
      },
      {
        rootMargin: "-10% 0px -65% 0px",
        threshold: 0,
      },
    );

    for (const section of sections) {
      scrollSpyObserver.observe(section);
    }
  }

  function handleResize() {
    closeMobileMenu();

    if (resizeFrame) {
      window.cancelAnimationFrame(resizeFrame);
    }

    resizeFrame = window.requestAnimationFrame(() => {
      resizeFrame = 0;
      setupScrollSpyObserver();
      setupRevealObserver();
    });
  }

  function setupRevealObserver() {
    if (typeof window === "undefined") {
      return;
    }

    revealObserver?.disconnect();
    revealObserver = null;

    const revealTargets = Array.from(document.querySelectorAll<HTMLElement>("[data-reveal]"));

    if (!revealTargets.length) {
      return;
    }

    const prefersReducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

    for (const target of revealTargets) {
      target.classList.remove("is-reveal-ready");

      if (prefersReducedMotion) {
        target.classList.add("is-visible");
      } else {
        target.classList.remove("is-visible");
      }
    }

    if (prefersReducedMotion || typeof IntersectionObserver === "undefined") {
      for (const target of revealTargets) {
        target.classList.add("is-visible");
      }

      return;
    }

    revealObserver = new IntersectionObserver(
      (entries) => {
        for (const entry of entries) {
          if (!entry.isIntersecting) {
            continue;
          }

          const target = entry.target as HTMLElement;
          target.classList.remove("is-reveal-ready");
          target.classList.add("is-visible");
          revealObserver?.unobserve(target);
        }
      },
      {
        rootMargin: "0px 0px -12% 0px",
        threshold: 0.16,
      },
    );

    const revealBoundary = window.innerHeight * 0.86;

    for (const target of revealTargets) {
      if (target.getBoundingClientRect().top <= revealBoundary) {
        target.classList.add("is-visible");
        continue;
      }

      target.classList.add("is-reveal-ready");
      revealObserver.observe(target);
    }
  }

  function handleInitialHash() {
    const hash = window.location.hash;

    if (!hash) {
      return;
    }

    const title = decodeURIComponent(hash.slice(1));

    if (title === "submit") {
      void openSubmissionModal();
      return;
    }

    const target = document.getElementById(title);

    if (target) {
      target.scrollIntoView({ behavior: "auto", block: "start" });
      activeCategory.value = title;
    }
  }

  function applyCategories(nextCategories: Category[]) {
    categories.value = nextCategories;

    if (!nextCategories.some((category) => category.title === activeCategory.value)) {
      activeCategory.value = nextCategories[0]?.title ?? "";
    }
  }

  function isEditableTarget(target: EventTarget | null): boolean {
    if (!(target instanceof HTMLElement)) {
      return false;
    }

    return (
      target.isContentEditable
      || target.tagName === "INPUT"
      || target.tagName === "TEXTAREA"
      || target.tagName === "SELECT"
    );
  }

  function handleWindowKeydown(event: KeyboardEvent) {
    if ((event.metaKey || event.ctrlKey) && event.key.toLowerCase() === "k") {
      event.preventDefault();

      if (searchDialog.value?.open) {
        closeSearchModal();
      } else if (!submissionDialog.value?.open) {
        void openSearchModal();
      }
      return;
    }

    if (
      event.key === "/"
      && !event.metaKey
      && !event.ctrlKey
      && !event.altKey
      && !isEditableTarget(event.target)
      && !searchDialog.value?.open
      && !submissionDialog.value?.open
    ) {
      event.preventDefault();
      void openSearchModal();
    }
  }

  watch(searchQuery, () => {
    activeSearchIndex.value = 0;
  });

  onMounted(async () => {
    window.addEventListener("resize", handleResize);
    window.addEventListener("keydown", handleWindowKeydown);
    window.addEventListener("hashchange", handleInitialHash);

    if (submissionDialog.value) {
      lightDismissCleanups.push(
        attachClosedByFallback(submissionDialog.value, () => !isSubmissionSubmitting.value),
      );
    }

    if (searchDialog.value) {
      lightDismissCleanups.push(
        attachClosedByFallback(searchDialog.value, () => true),
      );
    }

    applyCategories(await loadNavigationCategories());
    await nextTick();
    handleInitialHash();
    setupScrollSpyObserver();
    setupRevealObserver();

    motionReadyFrame = window.requestAnimationFrame(() => {
      isHomeMotionReady.value = true;
    });
  });

  onBeforeUnmount(() => {
    if (resizeFrame) {
      window.cancelAnimationFrame(resizeFrame);
    }

    if (motionReadyFrame) {
      window.cancelAnimationFrame(motionReadyFrame);
    }

    window.removeEventListener("resize", handleResize);
    window.removeEventListener("keydown", handleWindowKeydown);
    window.removeEventListener("hashchange", handleInitialHash);
    document.body.classList.remove("menu-mobile-open");
    revealObserver?.disconnect();
    revealObserver = null;
    scrollSpyObserver?.disconnect();
    scrollSpyObserver = null;

    for (const cleanup of lightDismissCleanups) {
      cleanup();
    }
    lightDismissCleanups.length = 0;
  });
</script>

<template>
  <div class="site-shell home-page" :class="{
    'is-collapsed': isSidebarCollapsed,
    'is-mobile-menu-open': isMobileMenuVisible,
    'home-page--motion-ready': isHomeMotionReady,
  }">
    <SidebarMenu :categories="categories" :active-category="activeCategory" :is-collapsed="isSidebarCollapsed"
      :is-mobile-visible="isMobileMenuVisible" @toggle-sidebar="toggleSidebar" @toggle-mobile-menu="toggleMobileMenu"
      @select-category="scrollToCategory" @open-submission-modal="openSubmissionModal"
      @open-search-modal="openSearchModal" />

    <div class="site-shell__backdrop" :class="{ visible: isMobileMenuVisible }" @click="closeMobileMenu"></div>

    <main class="site-main">
      <header class="site-mobilebar">
        <button type="button" class="site-mobilebar__toggle" @click="toggleMobileMenu" aria-label="打开导航菜单">
          <MenuIcon :size="18" :stroke-width="2.1" />
        </button>
        <RouterLink to="/" class="site-mobilebar__brand">OIO</RouterLink>
        <button type="button" class="site-mobilebar__toggle" @click="openSearchModal" aria-label="搜索站点">
          <SearchIcon :size="18" :stroke-width="2.1" />
        </button>
      </header>

      <section class="hero-panel">
        <div class="hero-panel__content">
          <h1 class="hero-panel__title">少翻收藏夹，多写代码。</h1>
          <p class="hero-panel__description">
            把散落在浏览器角落的开发工具、文档与灵感站点，按使用场景整理成一份随时可查的索引。
          </p>
        </div>
        <div class="hero-panel__stats">
          <div class="hero-stat">
            <span class="hero-stat__value">{{ categories.length }}</span>
            <span class="hero-stat__label">分类</span>
          </div>
          <div class="hero-stat">
            <span class="hero-stat__value">
              {{ totalSites }}
            </span>
            <span class="hero-stat__label">站点</span>
          </div>
        </div>
      </section>

      <div class="category-list">
        <CategorySection
          v-for="(category, index) in categories"
          :key="category.title"
          :category="category"
          :is-first="index === 0"
        />
      </div>

      <AppFooter />
    </main>

    <dialog
      ref="searchDialog"
      class="oio-dialog search-modal"
      :closedby="'any'"
      aria-label="搜索站点"
      @close="handleSearchDialogClose"
    >
      <div class="search-modal__header">
        <SearchIcon :size="18" :stroke-width="2.1" class="search-modal__icon" aria-hidden="true" />
        <input
          ref="searchInput"
          v-model="searchQuery"
          type="text"
          inputmode="search"
          class="search-modal__input"
          placeholder="搜索站点名称、简介、域名或分类..."
          autocomplete="off"
          autofocus
          @keydown="handleSearchKeydown"
        />
        <button type="button" class="submission-modal__close" aria-label="关闭搜索弹窗" @click="closeSearchModal">
          <CloseIcon :size="18" :stroke-width="2.1" />
        </button>
      </div>

      <div class="search-modal__body">
        <p v-if="!filteredSearchEntries.length" class="search-modal__empty">
          没有找到匹配「{{ searchQuery.trim() }}」的站点。
        </p>

        <ul v-else class="search-modal__list" role="listbox" aria-label="搜索结果">
          <li
            v-for="(entry, index) in filteredSearchEntries"
            :key="`${entry.categoryTitle}-${entry.site.url}`"
            role="option"
            :aria-selected="index === activeSearchIndex"
          >
            <a
              class="search-result"
              :class="{ 'is-active': index === activeSearchIndex }"
              :href="entry.site.url"
              target="_blank"
              rel="noreferrer"
              @mouseenter="activeSearchIndex = index"
              @click.prevent="openSearchResult(entry)"
            >
              <img
                :src="entry.site.iconUrl ?? `/assets/images/logos/${entry.site.icon}`"
                class="search-result__icon"
                width="32"
                height="32"
                alt=""
                loading="lazy"
                decoding="async"
                @error="handleSearchIconError($event, entry.site)"
              />
              <span class="search-result__body">
                <span class="search-result__head">
                  <strong class="search-result__title">{{ entry.site.title }}</strong>
                  <span class="search-result__category">{{ entry.categoryTitle }}</span>
                </span>
                <span class="search-result__desc">{{ entry.site.subTitle }}</span>
              </span>
            </a>
          </li>
        </ul>
      </div>

      <footer class="search-modal__footer">
        <span><kbd>↑</kbd><kbd>↓</kbd> 选择</span>
        <span><kbd>↵</kbd> 打开</span>
        <span><kbd>Esc</kbd> 关闭</span>
      </footer>
    </dialog>

    <dialog
      ref="submissionDialog"
      class="oio-dialog submission-modal"
      :closedby="isSubmissionSubmitting ? 'none' : 'any'"
      aria-labelledby="submission-modal-title"
      @cancel="handleSubmissionDialogCancel"
      @close="handleSubmissionDialogClose"
    >
      <header class="submission-modal__header">
        <div>
          <p class="site-sidebar__kicker">Share A Site</p>
          <h1 id="submission-modal-title">推荐一个值得收录的站点</h1>
          <p>
            填写站点地址、简介和联系方式后，就可以直接提交投稿。
          </p>
        </div>

        <button
          type="button"
          class="submission-modal__close"
          aria-label="关闭投稿弹窗"
          :disabled="isSubmissionSubmitting"
          @click="closeSubmissionModal"
        >
          <CloseIcon :size="18" :stroke-width="2.1" />
        </button>
      </header>

      <form class="submission-form" @submit.prevent="submitSubmission">
        <label class="submission-field">
          <span class="submission-field__label">网站</span>
          <input
            ref="submissionWebsiteInput"
            v-model="submissionForm.website"
            type="url"
            name="website"
            placeholder="https://example.com"
            autocomplete="url"
            autofocus
            :disabled="isSubmissionSubmitting"
          />
        </label>

        <label class="submission-field">
          <span class="submission-field__label">简介</span>
          <textarea
            v-model="submissionForm.description"
            name="description"
            rows="5"
            maxlength="1200"
            placeholder="这个网站解决什么问题，为什么值得长期收藏。"
            :disabled="isSubmissionSubmitting"
          ></textarea>
          <span class="submission-field__hint">{{ submissionDescriptionLength }}/1200</span>
        </label>

        <label class="submission-field">
          <span class="submission-field__label">联系方式 <em>可选</em></span>
          <input
            v-model="submissionForm.contact"
            type="text"
            name="contact"
            maxlength="200"
            placeholder="Telegram / 微信 / 邮箱"
            autocomplete="off"
            :disabled="isSubmissionSubmitting"
          />
        </label>

        <label class="submission-field submission-field--honeypot" aria-hidden="true">
          <span class="submission-field__label">Company</span>
          <input
            v-model="submissionForm.company"
            type="text"
            name="company"
            tabindex="-1"
            autocomplete="organization"
            :disabled="isSubmissionSubmitting"
          />
        </label>

        <p v-if="submissionErrorMessage" class="submission-feedback submission-feedback--error" role="alert">
          {{ submissionErrorMessage }}
        </p>
        <p v-else-if="submissionSuccessMessage" class="submission-feedback submission-feedback--success" role="status">
          {{ submissionSuccessMessage }}
        </p>

        <div class="submission-modal__actions">
          <button type="button" class="submission-button submission-button--ghost" :disabled="isSubmissionSubmitting"
            @click="closeSubmissionModal">
            取消
          </button>
          <button type="submit" class="submission-button submission-button--primary" :disabled="isSubmissionSubmitting">
            {{ isSubmissionSubmitting ? "提交中..." : "发送投稿" }}
          </button>
        </div>
      </form>
    </dialog>
  </div>
</template>
