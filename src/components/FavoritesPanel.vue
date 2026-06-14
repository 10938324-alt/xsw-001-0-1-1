<script setup>
import StarRating from './StarRating.vue'

defineProps({
  items: {
    type: Array,
    required: true
  },
  getOwner: {
    type: Function,
    required: true
  },
  getRating: {
    type: Function,
    required: true
  }
})

defineEmits(['toggle-favorite', 'select'])
</script>

<template>
  <section class="favorites-panel">
    <div v-if="items.length === 0" class="empty-state">
      <strong>还没有收藏的物品</strong>
      <span>在列表或详情页点击 ♥ 即可收藏物品。</span>
    </div>
    <ul v-else>
      <li v-for="item in items" :key="item.id">
        <div class="fav-item-photo">
          <img v-if="item.photo" :src="item.photo" :alt="item.name" />
          <span v-else>{{ item.category }}</span>
        </div>
        <div class="fav-item-body" @click="$emit('select', item.id)">
          <div class="fav-item-title">
            <h3>{{ item.name }}</h3>
            <span class="status-pill" :class="{ traded: item.status === '已换出' }">{{ item.status }}</span>
          </div>
          <div class="meta-line">
            <span>{{ item.category }}</span>
            <span>{{ item.condition }}</span>
            <span>{{ item.village }}</span>
          </div>
          <div class="rating-line">
            <StarRating :value="getRating(item.id)" readonly />
            <small>{{ getRating(item.id) ? `${getRating(item.id)}分` : '暂无评价' }}</small>
          </div>
        </div>
        <button
          type="button"
          class="fav-btn active"
          aria-label="取消收藏"
          @click.stop="$emit('toggle-favorite', item.id)"
        >♥</button>
      </li>
    </ul>
  </section>
</template>
