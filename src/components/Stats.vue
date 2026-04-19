<script setup>
import { computed } from "vue";

const props = defineProps({
  items: Array,
});

const numItems = computed(() => props.items.length);

const numPackedItems = computed(
  () => props.items.filter((item) => item.packed).length,
);

const percentage = computed(() =>
  numItems.value
    ? Math.round((numPackedItems.value / numItems.value) * 100)
    : 0,
);
</script>

<template>
  <footer class="stats">
    <em v-if="!numItems"> Start Adding some items to your packing list </em>

    <em v-else>
      {{
        percentage === 100
          ? "You got everything! Ready to go"
          : ` 💼 You have ${numItems} items on your list, and you already packed ${numPackedItems} (${percentage}%)`
      }}
    </em>
  </footer>
</template>
