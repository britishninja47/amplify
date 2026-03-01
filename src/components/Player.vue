<template>
  <div class="player">
    <audio id="global-audio" @ended="$emit('next-track')"></audio>
    <div class="meta">
      <div v-if="currentTrack" style="display:flex;align-items:center;gap:12px;">
        <img v-if="currentTrack.cover" :src="currentTrack.cover" alt="cover" class="player-cover" />
        <div>
          <div style="font-weight:700">{{ currentTrack.title }}</div>
          <div style="font-size:12px;opacity:0.9">{{ currentTrack.artist }}</div>
        </div>
      </div>
      <div v-else style="opacity:0.85">No track selected</div>
    </div>
    <div class="controls">
      <button @click="$emit('prev-track')" aria-label="Rewind">⏪</button>
      <button @click="$emit('toggle-play')" aria-label="Play/Pause">{{ isPlaying ? '❚❚' : '▶' }}</button>
      <button @click="$emit('next-track')" aria-label="Forward">⏩</button>
    </div>
    <canvas id="audio-visualizer" class="visualizer"></canvas>
  </div>
</template>

<script>
export default {
  name: 'AmplifyPlayer',
  props: {
    currentTrack: { type: Object, default: null },
    isPlaying: { type: Boolean, default: false }
  },
  mounted() {
    this.setupVisualizer();
  },
  methods: {
    setupVisualizer() {
      const audio = document.getElementById('global-audio');
      const canvas = document.getElementById('audio-visualizer');
      if (!audio || !canvas) return;
      const ctx = canvas.getContext('2d');
      canvas.width = canvas.offsetWidth;
      canvas.height = 40;
      let audioCtx, analyser, source, dataArray;
      function draw() {
        if (!analyser) return;
        analyser.getByteFrequencyData(dataArray);
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        const barWidth = canvas.width / dataArray.length;
        for (let i = 0; i < dataArray.length; i++) {
          const barHeight = dataArray[i] / 2;
          ctx.fillStyle = `rgba(106,17,203,${barHeight/80})`;
          ctx.fillRect(i * barWidth, canvas.height - barHeight, barWidth - 1, barHeight);
        }
        requestAnimationFrame(draw);
      }
      audio.addEventListener('play', () => {
        if (!audioCtx) {
          audioCtx = new (window.AudioContext || window.webkitAudioContext)();
          analyser = audioCtx.createAnalyser();
          source = audioCtx.createMediaElementSource(audio);
          source.connect(analyser);
          analyser.connect(audioCtx.destination);
          analyser.fftSize = 64;
          dataArray = new Uint8Array(analyser.frequencyBinCount);
        }
        draw();
      });
      audio.addEventListener('pause', () => {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
      });
    }
  }
}
</script>

<style scoped>
.player{position:fixed;left:12px;right:12px;bottom:12px;background:rgba(255,255,255,0.06);padding:10px;border-radius:12px;display:flex;align-items:center;gap:12px;color:#fff}
.controls button{background:transparent;border:0;color:#fff;font-size:16px;padding:8px;border-radius:8px;cursor:pointer}
.meta{flex:1}
.player-cover {
  width: 48px;
  height: 48px;
  object-fit: cover;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.14);
}
.player{position:fixed;left:12px;right:12px;bottom:12px;background:rgba(255,255,255,0.06);padding:10px;border-radius:12px;display:flex;align-items:center;gap:12px;color:#fff;flex-wrap:wrap}
.controls button{background:transparent;border:0;color:#fff;font-size:20px;padding:10px 14px;border-radius:8px;cursor:pointer;transition:background 0.2s}
.controls button:active{background:rgba(255,255,255,0.12)}
.meta{flex:1;min-width:180px}
.visualizer {
  width: 100%;
  height: 40px;
  background: transparent;
  display: block;
  border-radius: 8px;
  margin-top: 8px;
}
</style>
