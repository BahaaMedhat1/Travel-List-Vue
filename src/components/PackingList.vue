<script setup>
import { ref, computed } from "vue";
import Item from "./Item.vue";

const props = defineProps({
  items: Array,
});

const emit = defineEmits(["delete-item", "toggle-item", "clear-items"]);

const sortBy = ref("input");

const sortedItems = computed(() => {
  if (sortBy.value === "input") return props.items;

  if (sortBy.value === "description") {
    return [...props.items].sort((a, b) =>
      a.description.localeCompare(b.description),
    );
  }

  if (sortBy.value === "packed") {
    return [...props.items].sort((a, b) => Number(b.packed) - Number(a.packed));
  }
});
</script>

<template>
  <div class="list">
    <ul>
      <Item
        v-for="item in sortedItems"
        :key="item.id"
        :itemObj="item"
        @delete-item="emit('delete-item', $event)"
        @toggle-item="emit('toggle-item', $event)"
      />
    </ul>

    <div class="actions">
      <select v-model="sortBy">
        <option value="input">Sort by input order</option>
        <option value="description">Sort by Description</option>
        <option value="packed">Sort by Packed Items</option>
      </select>

      <button @click="emit('clear-items')">Clear List</button>
    </div>
  </div>
</template>
