<script setup>
import StarRating from './StarRating.vue'

defineProps({
  item: {
    type: Object,
    required: true
  },
  owner: {
    type: Object,
    default: null
  },
  rating: {
    type: Number,
    default: 0
  },
  selected: {
    type: Boolean,
    default: false
  },
  favorited: {
    type: Boolean,
    default: false
  }
})

defineEmits(['select', 'toggle-favorite'])
</script>

<template>
  <article class="item-card" :class="{ selected }" tabindex="0">
    <div class="photo-frame">
      <img v-if="item.photo" :src="item.photo" :alt="item.name" />
      <span v-else>{{ item.category }}</span>
    </div>
    <div class="item-card-body">
      <div class="card-title-row">
        <h2>{{ item.name }}</h2>
        <div class="card-actions">
          <button
            type="button"
            class="fav-btn"
            :class="{ active: favorited }"
            :aria-label="favorited ? '取消收藏' : '收藏'"
            @click.stop="$emit('toggle-favorite', item.id)"
          >♥</button>
          <span class="status-pill" :class="{ traded: item.status === '已换出' }">{{ item.status }}</span>
        </div>
      </div>
      <p>{{ item.description }}</p>
      <div class="meta-line">
        <span>{{ item.category }}</span>
        <span>{{ item.condition }}</span>
        <span>{{ owner?.village ?? item.village }}</span>
      </div>
      <div class="trade-line">
        <strong>{{ item.exchangeType }}</strong>
        <span>{{ item.expected }}</span>
      </div>
      <div class="rating-line">
        <StarRating :value="rating" readonly />
        <small>{{ rating ? `${rating}分` : '暂无评价' }}</small>
      </div>
    </div>
  </article>
</template>
