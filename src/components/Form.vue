<script setup>
import { ref } from "vue";

const emit = defineEmits(["add-items"]);

const description = ref("");
const quantity = ref(1);

function handleSubmit(e) {
  e.preventDefault();

  if (!description.value || description.value === " ") return;

  const newItem = {
    description: description.value,
    quantity: quantity.value,
    packed: false,
    id: Date.now(),
  };

  emit("add-items", newItem);

  description.value = "";
  quantity.value = 1;
}
</script>

<template>
  <form class="add-form" @submit="handleSubmit">
    <h3>What do you need for Trip?</h3>

    <select v-model="quantity">
      <option v-for="num in 20" :key="num" :value="num">
        {{ num }}
      </option>
    </select>

    <input type="text" placeholder="item...." v-model="description" />

    <button>add</button>
  </form>
</template>
