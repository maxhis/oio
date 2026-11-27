<script setup lang="ts">
import { computed, ref, watch } from "vue";

import type { SiteLink } from "../data/navigation";
import { trackOutboundClick } from "../services/analytics";

const props = withDefaults(
  defineProps<{
    categoryTitle: string;
    site: SiteLink;
    eager?: boolean;
  }>(),
  {
    eager: false,
  },
);

const DEFAULT_ICON_URL = "/assets/images/logos/default.png";
const fallbackStep = ref(0);

const localBundledIconSrc = computed(() => {
  const icon = props.site.icon.trim();
  if (!icon || icon.includes("/") || icon.startsWith("http")) {
    return DEFAULT_ICON_URL;
  }
  return `/assets/images/logos/${encodeURIComponent(icon)}`;
});

const iconCandidates = computed(() => {
  const primary = props.site.iconUrl ?? localBundledIconSrc.value;
  return Array.from(new Set([primary, localBundledIconSrc.value, DEFAULT_ICON_URL]));
});

const iconSrc = computed(() => iconCandidates.value[fallbackStep.value] ?? DEFAULT_ICON_URL);

watch(
  () => [props.site.iconUrl, props.site.icon],
  () => {
    fallbackStep.value = 0;
  },
);

function handleIconError() {
  if (fallbackStep.value < iconCandidates.value.length - 1) {
    fallbackStep.value += 1;
  }
}

function handleClick() {
  trackOutboundClick({
    categoryTitle: props.categoryTitle,
    destinationUrl: props.site.url,
    displayLink: props.site.displayLink,
    siteTitle: props.site.title,
  });
}
</script>

<template>
  <article class="site-card">
    <a
      @click="handleClick"
      class="site-card__link"
      :href="site.url"
      target="_blank"
      rel="noreferrer"
      :aria-label="`${site.title} (${site.displayLink})`"
    >
      <div class="site-card__icon-wrap">
        <img
          :src="iconSrc"
          class="site-card__icon"
          width="44"
          height="44"
          :alt="site.title"
          :loading="eager ? undefined : 'lazy'"
          decoding="async"
          @error="handleIconError"
        />
      </div>
      <div class="site-card__body">
        <div class="site-card__title">{{ site.title }}</div>
        <p class="site-card__desc">{{ site.subTitle }}</p>
      </div>
    </a>
  </article>
</template>
