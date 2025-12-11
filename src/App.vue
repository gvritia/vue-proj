<template>
  <div id="app" :class="isDark ? 'dark' : 'light'">
    <header>
      <h1>Генератор цветовых палитр</h1>
      <button @click="toggleTheme" class="toggle-theme-btn">
        {{ isDark ? 'Светлая тема' : 'Тёмная тема' }}
      </button>
    </header>

    <main>
      <!-- Настройки -->
      <div class="controls">
        <label>Количество цветов:</label>
        <select v-model="colorCount">
          <option :value="3">3</option>
          <option :value="5">5</option>
          <option :value="7">7</option>
        </select>

        <label>Формат:</label>
        <select v-model="format">
          <option value="hex">HEX</option>
          <option value="rgb">RGB</option>
        </select>

        <button @click="generatePalette" class="generate-btn">Сгенерировать палитру</button>
      </div>

      <!-- Палитра -->
      <div v-if="colors.length > 0" class="palette">
        <ColorCard
          v-for="(color, index) in colors"
          :key="index"
          :color="color"
          :format="format"
          :locked="locked.includes(index)"
          @toggle-lock="toggleLock(index)"
          @copy="copyColor"
        />
      </div>
      <p v-else class="empty-state">Нажмите "Сгенерировать" для создания палитры.</p>

      <!-- Превью -->
      <div class="preview-section">
        <h3>Превью палитры</h3>
        <div class="preview" :class="background">
          <h2 :style="{ color: colors[0] || '#000' }">Заголовок</h2>
          <p :style="{ color: colors[1] || '#333' }">Текст в превью. Проверьте контраст.</p>
          <button :style="{ backgroundColor: colors[2] || '#ccc', color: colors[3] || '#fff' }">Кнопка</button>
          <div v-if="colors[4]" class="card" :style="{ backgroundColor: colors[4], color: colors[0] || '#000' }">
            Карточка
          </div>
        </div>
        <button @click="toggleBackground" class="toggle-bg-btn">
          {{ background === 'light' ? 'Тёмный фон' : 'Светлый фон' }}
        </button>
      </div>

      <!-- Тост для уведомлений -->
      <div v-if="toast" class="toast">{{ toast }}</div>
    </main>
  </div>
</template>

<script>
import { ref, watch, onMounted } from 'vue';
import ColorCard from './components/ColorCard.vue';

export default {
  name: 'App',
  components: { ColorCard },
  setup() {
    const colorCount = ref(5);
    const format = ref('hex');
    const colors = ref([]);
    const locked = ref([]);
    const background = ref('light');
    const isDark = ref(false);
    const toast = ref('');

    // Переключение темы приложения
    const toggleTheme = () => {
      isDark.value = !isDark.value;
      // Сохраняем в localStorage
      localStorage.setItem('theme', isDark.value ? 'dark' : 'light');
    };

    // Генерация гармоничной палитры
    const generatePalette = () => {
      const baseHue = Math.random() * 360;
      const newColors = [...colors.value];
      for (let i = 0; i < colorCount.value; i++) {
        if (!locked.value.includes(i)) {
          const hue = (baseHue + i * 30) % 360;
          const sat = 60 + Math.random() * 40;
          const light = 40 + Math.random() * 40;
          newColors[i] = hslToHex(hue, sat, light);
        }
      }
      colors.value = newColors.slice(0, colorCount.value);
    };

    const hslToHex = (h, s, l) => {
      l /= 100;
      const a = (s * Math.min(l, 1 - l)) / 100;
      const f = (n) => {
        const k = (n + h / 30) % 12;
        const color = l - a * Math.max(Math.min(k - 3, 9 - k, 1), -1);
        return Math.round(255 * color).toString(16).padStart(2, '0');
      };
      return `#${f(0)}${f(8)}${f(4)}`;
    };

    const toggleLock = (index) => {
      const idx = locked.value.indexOf(index);
      if (idx > -1) {
        locked.value.splice(idx, 1);
      } else {
        locked.value.push(index);
      }
    };

    const copyColor = (color) => {
      const value = format.value === 'hex' ? color : hexToRgb(color);
      navigator.clipboard.writeText(value);
      showToast(`Скопировано: ${value}`);
    };

    const hexToRgb = (hex) => {
      const r = parseInt(hex.slice(1, 3), 16);
      const g = parseInt(hex.slice(3, 5), 16);
      const b = parseInt(hex.slice(5, 7), 16);
      return `rgb(${r}, ${g}, ${b})`;
    };

    const showToast = (message) => {
      toast.value = message;
      setTimeout(() => { toast.value = ''; }, 2000);
    };

    const toggleBackground = () => {
      background.value = background.value === 'light' ? 'dark' : 'light';
    };

    // Загрузка темы из localStorage
    onMounted(() => {
      const savedTheme = localStorage.getItem('theme');
      if (savedTheme) {
        isDark.value = savedTheme === 'dark';
      }

      const saved = localStorage.getItem('palette');
      if (saved) colors.value = JSON.parse(saved);
      if (colors.value.length === 0) generatePalette();
    });

    watch(colors, (newVal) => {
      localStorage.setItem('palette', JSON.stringify(newVal));
    }, { deep: true });

    watch(colorCount, generatePalette);

    return {
      colorCount,
      format,
      colors,
      locked,
      background,
      isDark,
      toast,
      generatePalette,
      toggleLock,
      copyColor,
      toggleBackground,
      toggleTheme
    };
  },
};
</script>

<style>
#app {
  font-family: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Fira Sans', 'Droid Sans', 'Helvetica Neue', sans-serif;
  min-height: 100vh;
  transition: background-color 0.3s, color 0.3s;
}

#app.light {
  background-color: var(--vt-c-white);
  color: var(--vt-c-text-light-1);
}

#app.dark {
  background-color: var(--vt-c-black);
  color: var(--vt-c-text-dark-1);
}

header {
  text-align: center;
  padding: 2rem 1rem;
  background: linear-gradient(135deg, var(--color-primary) 0%, #764ba2 100%);
  color: white;
  margin-bottom: 2rem;
}

header h1 {
  margin-bottom: 1rem;
}

.toggle-theme-btn {
  padding: 0.75rem 1.5rem;
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.toggle-theme-btn:hover {
  background: rgba(255, 255, 255, 0.3);
}

main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem 2rem;
}
</style>