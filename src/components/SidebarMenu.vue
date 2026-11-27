<script setup lang="ts">
  import { RouterLink } from "vue-router";

  import { categoryIcons, uiIcons } from "../icons";
  import type { Category } from "../data/navigation";

  const props = defineProps<{
    categories: Category[];
    activeCategory: string;
    isCollapsed: boolean;
    isMobileVisible: boolean;
  }>();

  const emit = defineEmits<{
    (event: "toggleSidebar"): void;
    (event: "toggleMobileMenu"): void;
    (event: "selectCategory", title: string): void;
    (event: "openSubmissionModal"): void;
    (event: "openSearchModal"): void;
  }>();

  const MenuIcon = uiIcons.menu;
  const CloseIcon = uiIcons.close;
  const MailIcon = uiIcons.mail;
  const GithubIcon = uiIcons.github;
  const SearchIcon = uiIcons.search;

  function getCategoryIcon(icon: string) {
    return categoryIcons[icon] ?? categoryIcons.featured;
  }
</script>

<template>
  <aside class="site-sidebar" :class="{
    'site-sidebar--collapsed': isCollapsed,
    'site-sidebar--open': isMobileVisible,
  }">
    <header class="site-sidebar__header">
      <RouterLink to="/" class="site-brand" :title="isCollapsed ? 'OIO 开发者网址导航' : undefined">
        <span class="site-brand__badge" aria-hidden="true">
          <img src="/assets/images/logo-mark.svg" class="site-brand__mark" alt="" />
        </span>
        <span class="site-brand__copy">
          <span class="site-brand__domain">OIO</span>
          <span class="site-brand__text">开发者网址导航</span>
        </span>
      </RouterLink>

      <div class="site-sidebar__actions">
        <button type="button" class="site-sidebar__toggle site-sidebar__toggle--desktop" @click="emit('toggleSidebar')"
          :aria-label="isCollapsed ? '展开侧边栏' : '收起侧边栏'" :title="isCollapsed ? '展开侧边栏' : '收起侧边栏'">
          <MenuIcon :size="18" :stroke-width="2.1" />
        </button>
        <button type="button" class="site-sidebar__toggle site-sidebar__toggle--mobile"
          @click="emit('toggleMobileMenu')" aria-label="关闭菜单">
          <CloseIcon :size="18" :stroke-width="2.1" />
        </button>
      </div>
    </header>

    <button
      type="button"
      class="site-sidebar__search"
      aria-label="搜索站点 (⌘K)"
      :title="isCollapsed ? '搜索站点 (⌘K)' : undefined"
      @click="emit('openSearchModal')"
    >
      <SearchIcon :size="17" :stroke-width="2" />
      <span class="site-sidebar__label">搜索站点</span>
      <kbd class="site-sidebar__kbd">⌘K</kbd>
    </button>

    <nav class="site-sidebar__nav" aria-label="分类导航">
      <button v-for="category in categories" :key="category.title" type="button" class="site-sidebar__link"
        :class="{ 'is-active': activeCategory === category.title }"
        :aria-current="activeCategory === category.title ? 'true' : undefined"
        :title="isCollapsed ? category.title : undefined"
        @click="emit('selectCategory', category.title)">
        <component :is="getCategoryIcon(category.icon)" :size="18" :stroke-width="2" />
        <span class="site-sidebar__label">{{ category.title }}</span>
      </button>
    </nav>

    <div class="site-sidebar__footer">
      <button
        type="button"
        class="site-sidebar__secondary-link"
        :title="isCollapsed ? '我要投稿' : undefined"
        @click="emit('openSubmissionModal')"
      >
        <MailIcon :size="18" :stroke-width="2" />
        <span class="site-sidebar__label">我要投稿</span>
      </button>
      <a
        class="site-sidebar__secondary-link"
        href="https://github.com/maxhis/oio"
        target="_blank"
        rel="noreferrer"
        :title="isCollapsed ? 'GitHub' : undefined"
      >
        <GithubIcon :size="18" :stroke-width="2" />
        <span class="site-sidebar__label">GitHub</span>
      </a>
    </div>
  </aside>
</template>
