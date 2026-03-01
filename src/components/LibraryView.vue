<template>
  <div class="library">
    <h3 style="margin-top:0">Library</h3>
    <ul class="tracks">
      <li v-for="(t, idx) in tracks" :key="t.id" @click="$emit('select-track', idx)">
        <div class="left">
          <img v-if="t.cover" :src="t.cover" alt="cover" class="cover-thumb" />
          <div class="title">{{ t.title }}</div>
          <div class="meta">{{ t.artist }} • {{ t.genre }}</div>
        </div>
        <div class="action">▶</div>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'LibraryView',
  props: { tracks: { type: Array, default: () => [] } },
  // No methods needed
}
</script>

<style scoped>
.tracks{list-style:none;padding:0;margin:0}
.tracks li{display:flex;align-items:center;justify-content:space-between;padding:10px;border-radius:10px;margin-bottom:8px;background:rgba(255,255,255,0.03);cursor:pointer}
.cover-thumb {
  width: 44px;
  height: 44px;
  object-fit: cover;
  border-radius: 8px;
  margin-right: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.12);
}
.title{font-weight:700}
.meta{font-size:12px;opacity:0.85}
.left{display:flex;flex-direction:row;align-items:center}
.action{opacity:0.9}
</style>
