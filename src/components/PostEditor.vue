<template>
  <div class="max-w-2xl mx-auto">
    <form @submit.prevent="onSubmit" class="space-y-4">
      <div>
        <label class="block text-sm font-medium mb-1">Title</label>
        <input v-model="title" class="w-full p-2 border rounded bg-white dark:bg-gray-800 border-gray-200 dark:border-gray-700" />
      </div>
      <div>
        <label class="block text-sm font-medium mb-1">Body</label>
        <textarea v-model="body" rows="10" class="w-full p-2 border rounded bg-white dark:bg-gray-800 border-gray-200 dark:border-gray-700"></textarea>
      </div>
      <div class="flex gap-2">
        <button type="submit" class="px-4 py-2 bg-blue-600 text-white rounded">Save</button>
        <router-link to="/" class="px-4 py-2 border rounded">Cancel</router-link>
        <button v-if="isEdit" type="button" @click="onDelete" class="px-4 py-2 border text-red-600 rounded">Delete</button>
      </div>
    </form>
  </div>
</template>

<script lang="ts">
import { ref, onMounted, computed } from 'vue'
import { usePostsStore } from '../stores/posts'
import { useRouter, useRoute } from 'vue-router'

export default {
  props: { id: { type: String, required: false } },
  setup(props: { id?: string }) {
    const store = usePostsStore()
    const router = useRouter()
    const route = useRoute()

    const title = ref('')
    const body = ref('')
    const postId = ref<string | null>(null)

    onMounted(() => {
      const paramId = (props.id ?? (route.params.id as string | undefined)) ?? null
      if (paramId) {
        const p = store.getPost(String(paramId))
        if (p) {
          postId.value = p.id
          title.value = p.title
          body.value = p.body
        }
      }
    })

    const isEdit = computed(() => !!postId.value)

    function onSubmit() {
      if (postId.value) {
        store.updatePost(postId.value, { title: title.value, body: body.value })
      } else {
        store.createPost({ title: title.value, body: body.value })
      }
      router.push('/')
    }

    function onDelete() {
      if (postId.value && confirm('Delete this post?')) {
        store.deletePost(postId.value)
        router.push('/')
      }
    }

    return { title, body, onSubmit, onDelete, isEdit }
  }
}
</script>
