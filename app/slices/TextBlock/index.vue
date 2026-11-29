<script setup lang="ts">
import type { Content } from "@prismicio/client"

defineProps(getSliceComponentProps<Content.TextBlockSlice>())
</script>

<template>
  <section>
    <PrismicRichText :field="slice.primary.text" />
  </section>
</template>