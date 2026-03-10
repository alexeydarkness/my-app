<template>
  <div class="container mt-5 mb-5">
    <h1 class="text-center mb-4">Моя коллекция</h1>

    <!-- Форма добавления -->
    <div class="row mb-4">
      <div class="col-md-8 offset-md-2">
        <div class="card">
          <div class="card-body">
            <h5 class="card-title mb-3">Добавить новый элемент</h5>
            <form @submit.prevent="addItem">
              <div class="mb-3">
                <input
                    v-model="form.title"
                    type="text"
                    class="form-control"
                    placeholder="Название"
                    required
                />
              </div>
              <div class="mb-3">
                <textarea
                    v-model="form.description"
                    class="form-control"
                    placeholder="Описание"
                    rows="2"
                ></textarea>
              </div>
              <div class="mb-3">
                <input
                    v-model="form.image"
                    type="text"
                    class="form-control"
                    placeholder="Ссылка на фото (URL)"
                />
              </div>
              <button type="submit" class="btn btn-primary w-100">
                Добавить
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>

    <!-- Сортировка -->
    <div class="row mb-3">
      <div class="col-md-8 offset-md-2 d-flex gap-2 align-items-center">
        <span class="fw-bold">Сортировка:</span>
        <button
            @click="sortBy = 'newest'"
            :class="['btn btn-sm', sortBy === 'newest' ? 'btn-primary' : 'btn-outline-primary']"
        >
          Сначала новые
        </button>
        <button
            @click="sortBy = 'oldest'"
            :class="['btn btn-sm', sortBy === 'oldest' ? 'btn-primary' : 'btn-outline-primary']"
        >
          Сначала старые
        </button>
        <button
            @click="sortBy = 'alpha'"
            :class="['btn btn-sm', sortBy === 'alpha' ? 'btn-primary' : 'btn-outline-primary']"
        >
          По алфавиту
        </button>
      </div>
    </div>

    <!-- Пустое состояние -->
    <div v-if="sortedItems.length === 0" class="text-center text-muted mt-5">
      <h4>Коллекция пуста</h4>
      <p>Добавьте первый элемент!</p>
    </div>

    <!-- Карточки -->
    <div class="row">
      <div
          v-for="item in sortedItems"
          :key="item.id"
          class="col-md-4 mb-3"
      >
        <div class="card h-100">
          <img
              v-if="item.image"
              :src="item.image"
              class="card-img-top"
              :alt="item.title"
              style="height: 200px; object-fit: cover;"
              @error="item.image = ''"
          />
          <div
              v-else
              class="card-img-top bg-secondary bg-opacity-10 d-flex align-items-center justify-content-center"
              style="height: 200px;"
          >
            <span class="text-muted">Нет фото</span>
          </div>
          <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ item.title }}</h5>
            <p v-if="item.description" class="card-text text-muted flex-grow-1">
              {{ item.description }}
            </p>
            <p v-else class="card-text text-muted fst-italic flex-grow-1">
              Без описания
            </p>
            <button
                @click="removeItem(item.id)"
                class="btn btn-sm btn-danger mt-2"
            >
              Удалить
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

// Загрузка из localStorage
const items = ref([])
const saved = localStorage.getItem('collection')
if (saved) {
  items.value = JSON.parse(saved)
}

// Сохранение
watch(items, (val) => {
  localStorage.setItem('collection', JSON.stringify(val))
}, { deep: true })

// Форма
const form = ref({
  title: '',
  description: '',
  image: ''
})

// Сортировка
const sortBy = ref('newest')

const addItem = () => {
  items.value.push({
    id: Date.now(),
    title: form.value.title,
    description: form.value.description,
    image: form.value.image
  })
  form.value.title = ''
  form.value.description = ''
  form.value.image = ''
}

const removeItem = (id) => {
  items.value = items.value.filter(item => item.id !== id)
}

const sortedItems = computed(() => {
  const copy = [...items.value]
  if (sortBy.value === 'newest') {
    return copy.sort((a, b) => b.id - a.id)
  }
  if (sortBy.value === 'oldest') {
    return copy.sort((a, b) => a.id - b.id)
  }
  if (sortBy.value === 'alpha') {
    return copy.sort((a, b) => a.title.localeCompare(b.title))
  }
  return copy
})
</script>