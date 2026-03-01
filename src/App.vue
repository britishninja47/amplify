<template>
  <div id="app" style="position:relative;">
    <canvas id="lights-bg" class="lights-bg"></canvas>
    <div class="safe-area">
      <LandingPage v-if="view === 'landing'" @open-app="openApp" />
      <div v-else>
        <header class="topbar">
          <div class="title">Amplify</div>
          <div class="subtitle">Your mobile music companion</div>
        </header>
        <main class="main">
          <aside class="sidebar">
            <div class="section">
              <h4>Genres</h4>
              <ul>
                <li :class="{active: selectedGenre===null}" @click="filterByGenre(null)">All</li>
                <li v-for="g in genres" :key="g" :class="{active: selectedGenre===g}" @click="filterByGenre(g)">{{ g }}</li>
              </ul>
            </div>
            <div class="section">
              <h4>Artists</h4>
              <ul>
                <li :class="{active: selectedArtist===null}" @click="filterByArtist(null)">All</li>
                <li v-for="a in artists" :key="a" :class="{active: selectedArtist===a}" @click="filterByArtist(a)">{{ a }}</li>
              </ul>
            </div>
          </aside>
          <section class="content">
            <LibraryView
              :tracks="filteredTracks"
              @select-track="playTrack"
            />
          </section>
        </main>
        <Player
          :current-track="currentTrack"
          :is-playing="isPlaying"
          @toggle-play="togglePlay"
          @next-track="nextTrack"
          @prev-track="prevTrack"
        />
      </div>
      <div v-if="!isMobile && view === 'landing'" class="desktop-note">
        Available on Android and iOS only — try from a mobile device.
      </div>
    </div>
  </div>
</template>

<script>
import LandingPage from './components/LandingPage.vue'
import LibraryView from './components/LibraryView.vue'
import Player from './components/Player.vue'

export default {
  name: 'App',
  components: { LandingPage, LibraryView, Player },
  data() {
    return {
      view: 'landing',
      isMobile: false,
      tracks: [],
      currentIndex: null,
      isPlaying: false,
      selectedGenre: null,
      selectedArtist: null,
    }
  },
  computed: {
    currentTrack() {
      return this.currentIndex === null ? null : this.tracks[this.currentIndex]
    },
    genres() {
      return Array.from(new Set(this.tracks.map(t => t.genre)))
    },
    artists() {
      return Array.from(new Set(this.tracks.map(t => t.artist)))
    },
    filteredTracks() {
      return this.tracks.filter(t => {
        return (this.selectedGenre ? t.genre === this.selectedGenre : true) &&
               (this.selectedArtist ? t.artist === this.selectedArtist : true)
      })
    }
  },
  mounted() {
    // Shower of lights background
    const canvas = document.getElementById('lights-bg');
    if (canvas) {
      const resizeCanvas = () => {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
      };
      resizeCanvas();
      window.addEventListener('resize', resizeCanvas);
      const ctx = canvas.getContext('2d');
      const colors = [
        '#fff', '#6a11cb', '#2575fc', '#ff6a00', '#ffb347', '#00ffea', '#ff00c8', '#ffd700', '#00ff00', '#ff3333'
      ];
      let lights = Array.from({length: 40}, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: 2 + Math.random() * 4,
        vy: (1 + Math.random() * 2) * 0.5, // 50% speed
        alpha: 0.5 + Math.random() * 0.5,
        color: colors[Math.floor(Math.random() * colors.length)]
      }));
      const hexToRgb = (hex) => {
        hex = hex.replace('#', '');
        if (hex.length === 3) hex = hex.split('').map(x => x + x).join('');
        const num = parseInt(hex, 16);
        return `${(num >> 16) & 255},${(num >> 8) & 255},${num & 255}`;
      };
      const animate = () => {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        for (let l of lights) {
          ctx.beginPath();
          ctx.arc(l.x, l.y, l.r, 0, 2 * Math.PI);
          ctx.fillStyle = `rgba(${hexToRgb(l.color)},${l.alpha})`;
          ctx.shadowColor = l.color;
          ctx.shadowBlur = 16;
          ctx.fill();
          l.y += l.vy;
          if (l.y - l.r > canvas.height) {
            l.x = Math.random() * canvas.width;
            l.y = -l.r;
            l.r = 2 + Math.random() * 4;
            l.vy = (1 + Math.random() * 2) * 0.5;
            l.alpha = 0.5 + Math.random() * 0.5;
            l.color = colors[Math.floor(Math.random() * colors.length)];
          }
        }
        requestAnimationFrame(animate);
      };
      animate();
    }
    try {
      const ua = navigator.userAgent || ''
      this.isMobile = /Android|iPhone|iPad|iPod/i.test(ua)
    } catch (e) {
      this.isMobile = false
    }
    // Dynamically load all audio files from public/audio
    const audioFiles = [
      {
        file: 'BERWYN - Bulletproof (Official Visualiser).mp3',
        cover: '/assets/covers/berwyn-bulletproof.jpg'
      },
      {
        file: "Y2Mate.is - I FALL APART BUT IT'S CINEMATIC (COMPOSED BY @shilohaudio)-g7ePYSaY-6E-160k-1655450319752.mp3",
        cover: '/assets/covers/i-fall-apart.jpg'
      },
      {
        file: 'My Way _ Xclusivepop.com.mp3',
        cover: '/assets/covers/my-way.jpg'
      },
      {
        file: 'sunrise-drive.mp3',
        cover: '/assets/covers/sunrise-drive.jpg'
      },
      {
        file: 'road-to-nowhere.mp3',
        cover: '/assets/covers/road-to-nowhere.jpg'
      },
      {
        file: 'city-lights.mp3',
        cover: '/assets/covers/city-lights.jpg'
      }
    ];
    this.tracks = audioFiles.map((item, idx) => {
      let title = item.file.replace(/\.mp3$/, '');
      let artist = 'Unknown';
      let genre = 'Unknown';
      const dashIdx = title.indexOf(' - ');
      if (dashIdx > 0) {
        artist = title.substring(0, dashIdx);
        title = title.substring(dashIdx + 3);
      }
      return {
        id: idx + 1,
        title,
        artist,
        genre,
        url: `/audio/${item.file}`,
        cover: item.cover
      };
    });
  },
  methods: {
    openApp() {
      this.view = 'app'
    },
    filterByGenre(g) {
      this.selectedGenre = g
    },
    filterByArtist(a) {
      this.selectedArtist = a
    },
    playTrack(index) {
      this.currentIndex = index;
      this.isPlaying = true;
      this.$nextTick(() => {
        const el = document.getElementById('global-audio');
        if (el && this.currentTrack) {
          // Always set src, even if same track
          el.src = this.currentTrack.url;
          // Load the new source
          el.load();
          // Try to play, handle autoplay restrictions
          const playPromise = el.play();
          if (playPromise !== undefined) {
            playPromise.catch(() => {
              // If autoplay is blocked, show a message or require user interaction
              // Optionally, you can display a UI message here
            });
          }
        }
      });
    },
    togglePlay() {
      const el = document.getElementById('global-audio')
      if (!el) return
      if (this.isPlaying) {
        el.pause()
        this.isPlaying = false
      } else {
        if (this.currentTrack === null) {
          this.playTrack(0)
        } else {
          el.play().catch(()=>{})
        }
        this.isPlaying = true
      }
    },
    nextTrack() {
      if (this.currentIndex === null) return
      this.currentIndex = (this.currentIndex + 1) % this.tracks.length
      this.playTrack(this.currentIndex)
    },
    prevTrack() {
      if (this.currentIndex === null) return
      this.currentIndex = (this.currentIndex - 1 + this.tracks.length) % this.tracks.length
      this.playTrack(this.currentIndex)
    },
    onEnded() {
      this.nextTrack()
    }
  }
}
</script>

<style>
 :root{--accent:#6a11cb;--accent2:#2575fc}
*{box-sizing:border-box}
html,body,#app {
  height:100%;
  margin:0;
  background:linear-gradient(135deg, #181c2f 0%, #232a45 100%);
}
.lights-bg {
  position:fixed;
  left:0;top:0;width:100vw;height:100vh;z-index:0;pointer-events:none;
}
.safe-area{
  min-height:100vh;
  display:flex;
  flex-direction:column;
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  color:#fff;
  font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial;
  position:relative;
  z-index:1;
  backdrop-filter: blur(16px) brightness(1.1);
  background: linear-gradient(135deg,rgba(106,17,203,0.55),rgba(37,117,252,0.45));
  box-shadow: 0 4px 32px 0 rgba(0,0,0,0.12);
}
.topbar{padding:18px 16px;background:linear-gradient(180deg,rgba(0,0,0,0.12),transparent);}
.title{font-size:20px;font-weight:700}
.subtitle{font-size:12px;opacity:0.9}
.main{display:flex;flex:1;gap:16px;padding:16px;flex-wrap:wrap}
.sidebar{width:120px;background:rgba(255,255,255,0.04);padding:12px;border-radius:12px;min-width:100px}
.sidebar h4{margin:0 0 8px;font-size:12px}
.sidebar ul{list-style:none;padding:0;margin:0}
.sidebar li{padding:6px 8px;border-radius:8px;margin-bottom:6px;cursor:pointer;font-size:13px}
.sidebar li.active{background:rgba(255,255,255,0.12)}
.content{flex:1;min-width:220px}
.desktop-note{
  position:fixed;
  left:50%;
  transform:translateX(-50%);
  bottom:12px;
  background:linear-gradient(90deg,#232a45 60%,#181c2f 100%);
  color:#fff;
  padding:8px 12px;
  border-radius:16px;
  box-shadow:0 2px 12px rgba(0,0,0,0.18);
}

/* Landing */
.landing{display:flex;align-items:center;justify-content:center;min-height:70vh}
.card{background:linear-gradient(180deg,rgba(255,255,255,0.06),rgba(255,255,255,0.03));backdrop-filter:blur(6px);padding:28px;border-radius:18px;text-align:center;max-width:420px}
.app-name{font-size:44px;font-weight:800;letter-spacing:1px;margin:0}
.app-sub{opacity:0.95;margin:8px 0 18px}
.btn{display:inline-block;padding:12px 18px;border-radius:12px;background:#fff;color:#111;font-weight:700;margin:6px 8px;cursor:pointer}
.btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.18);color:#fff}

/* Player */
.player{position:fixed;left:16px;right:16px;bottom:16px;background:rgba(0,0,0,0.3);padding:12px;border-radius:14px;display:flex;align-items:center;gap:12px}
.player .meta{flex:1}
.player .controls{display:flex;gap:8px}

@media(max-width:700px){
  .main{flex-direction:column;gap:8px;padding:8px}
  .sidebar{width:100%;margin-bottom:12px;min-width:0}
  .content{min-width:0}
  .player{left:4px;right:4px;bottom:4px;padding:6px;flex-direction:column;align-items:flex-start;gap:8px}
  .player-cover{width:36px;height:36px}
  .visualizer{height:28px}
}
@media(min-width:900px){
  .safe-area{max-width:900px;margin:24px auto;border-radius:18px}
}

</style>
