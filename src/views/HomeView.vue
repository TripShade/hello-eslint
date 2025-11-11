<script setup lang="ts">
import TheWelcome from '../components/TheWelcome.vue'
import type { Foo } from '../main'

const foo: Foo = {
  name: 'Vue User',
  age: 30,
}

const listFoos: Foo[] = [
  { name: 'Alice', age: 25 },
  { name: 'Bob', age: 28 },
]
</script>

<template>
  <main>
    <template v-if="listFoos.length > 0" v-for="(item, index) in listFoos" :key="index">
      <div>{{ listFoos[index].name }} is {{ listFoos[index].age }} years old.</div>
    </template>
    <TheWelcome v-model:foo="foo" />
  </main>
</template>
