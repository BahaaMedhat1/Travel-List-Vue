<script setup id="lq7y3r">
import { ref } from "vue";

import Form from "./Form.vue";
import Logo from "./Logo.vue";
import PackingList from "./PackingList.vue";
import Stats from "./Stats.vue";

const items = ref([]);

function handleAddItems(item) {
  items.value = [...items.value, item];
}

function handleDeleteItem(id) {
  items.value = items.value.filter((item) => item.id !== id);
}

function handleToggleItem(id) {
  items.value = items.value.map((item) =>
    item.id === id ? { ...item, packed: !item.packed } : item,
  );
}

function handleClearItems() {
  const confirmed = window.confirm(
    "Are you sure you want to delete all items?",
  );
  if (confirmed) items.value = [];
}
</script>

<template id="z3c0tt">
  <div class="app">
    <Logo />

    <Form @add-items="handleAddItems" />

    <PackingList
      :items="items"
      @delete-item="handleDeleteItem"
      @toggle-item="handleToggleItem"
      @clear-items="handleClearItems"
    />

    <Stats :items="items" />
  </div>
</template>
