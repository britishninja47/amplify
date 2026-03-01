<template>
  <div class="landing">
    <div class="card">
      <h1 class="app-name">AMPLIFY</h1>
      <p class="app-sub">Stream your saved tracks — curated by artist or genre.</p>
      <div>
        <button class="btn" @click="$emit('open-app')">Open App</button>
        <button class="btn ghost" @click="$emit('open-app')">Explore</button>
      </div>
      <p style="margin-top:12px;font-size:12px;opacity:0.85">Available on Android and iOS</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LandingPage'
}
</script>

<style scoped>
.landing{width:100%;display:flex;align-items:center;justify-content:center;padding:48px 16px}
.card{width:100%;max-width:420px;background:linear-gradient(180deg,rgba(255,255,255,0.04),rgba(255,255,255,0.02));padding:28px;border-radius:16px;color:#fff}
.app-name{
  font-size:56px;
  margin:0;
  font-family:'Montserrat', 'Inter', Arial, sans-serif;
  font-weight:900;
  letter-spacing:2px;
  color:#fff;
}
.app-sub{margin:8px 0 18px;opacity:0.95}
.btn{display:inline-block;padding:12px 18px;border-radius:12px;background:#fff;color:#111;font-weight:700;margin:6px 8px;cursor:pointer}
.ghost{background:transparent;border:1px solid rgba(255,255,255,0.18);color:#fff}
</style>
