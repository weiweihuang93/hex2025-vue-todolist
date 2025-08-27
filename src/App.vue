<script setup>
import { computed, ref } from 'vue'

const todos = ref([])

const newTodo = ref('')

// 新增代辦
const addTodo = () => {
  if (!newTodo.value.trim()) return
  todos.value.push({
    id: new Date().getTime(),
    content: newTodo.value.trim(),
    status: false,
  })
  newTodo.value = ''
}

// 移除代辦
const removeTodo = (todo_id) => {
  todos.value = todos.value.filter((todo) => todo.id !== todo_id)
}

// 狀態頁籤切換功能
const currentFilter = ref('all') // 'all' | 'undone' | 'done'

const filteredTodos = computed(() => {
  if (currentFilter.value === 'all') return todos.value
  if (currentFilter.value === 'undone') return todos.value.filter((todo) => !todo.status)
  if (currentFilter.value === 'done') return todos.value.filter((todo) => todo.status)
})

// 確認待完成項目總數
const totalUndone = computed(() => {
  return todos.value.filter((todo) => todo.status === false).length
})

// 切換代辦狀態 v-model
// 需顯示文字「目前尚無待辦事項」v-if v-else
</script>

<template>
  <div id="todoListPage" class="bg-half">
    <nav>
      <h1><a href="#">ONLINE TODO LIST</a></h1>
      <ul>
        <li class="todo_sm">
          <a href="#"><span>王小明的代辦</span></a>
        </li>
        <li><a href="#loginPage">登出</a></li>
      </ul>
    </nav>
    <div class="conatiner todoListPage vhContainer">
      <div class="todoList_Content">
        <div class="inputBox">
          <input
            v-model="newTodo"
            @keyup.enter="addTodo"
            type="text"
            placeholder="請輸入待辦事項"
          />
          <a @click.prevent="addTodo">
            <i class="fa fa-plus"></i>
          </a>
        </div>
        <div v-if="todos.length > 0" class="todoList_list">
          <ul class="todoList_tab">
            <li>
              <a @click.prevent="currentFilter = 'all'" :class="{ active: currentFilter === 'all' }"
                >全部</a
              >
            </li>
            <li>
              <a
                @click.prevent="currentFilter = 'undone'"
                :class="{ active: currentFilter === 'undone' }"
                >待完成</a
              >
            </li>
            <li>
              <a
                @click.prevent="currentFilter = 'done'"
                :class="{ active: currentFilter === 'done' }"
                >已完成</a
              >
            </li>
          </ul>
          <div class="todoList_items">
            <ul class="todoList_item">
              <li v-for="todo in filteredTodos" :key="todo.id">
                <label class="todoList_label">
                  <input v-model="todo.status" class="todoList_input" type="checkbox" />
                  <span>{{ todo.content }}</span>
                </label>
                <a @click.prevent="removeTodo(todo.id)">
                  <i class="fa fa-times"></i>
                </a>
              </li>
            </ul>
            <div class="todoList_statistics">
              <p>{{ totalUndone }} 個待完成項目</p>
            </div>
          </div>
        </div>
        <div v-else class="empty">
          <p>目前尚無待辦事項</p>
          <img
            class="emptyImg"
            src="https://github.com/hexschool/2022-web-layout-training/blob/main/todolist/empty%201.png?raw=true"
            alt="emptyImg"
          />
        </div>
      </div>
    </div>
  </div>
</template>
