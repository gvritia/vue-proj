<template>
  <div class="color-card" :style="{ backgroundColor: color }" @click="handleCopy">
    <p class="value">{{ formattedValue }}</p>
    <button class="lock-btn" @click.stop="toggleLock">
      {{ locked ? '🔓' : '🔒' }}
    </button>
  </div>
</template>

<script>
import { computed } from 'vue';

export default {
  name: 'ColorCard',
  props: {
    color: { type: String, required: true },
    format: { type: String, default: 'hex' },
    locked: { type: Boolean, default: false },
  },
  emits: ['toggle-lock', 'copy'],
  setup(props, { emit }) {
    const formattedValue = computed(() => {
      if (props.format === 'hex') return props.color.toUpperCase();
      const r = parseInt(props.color.slice(1, 3), 16);
      const g = parseInt(props.color.slice(3, 5), 16);
      const b = parseInt(props.color.slice(5, 7), 16);
      return `rgb(${r}, ${g}, ${b})`;
    });

    const toggleLock = () => emit('toggle-lock');
    const handleCopy = () => emit('copy', props.color);

    return { formattedValue, toggleLock, handleCopy };
  },
};
</script>

<style scoped>
.color-card {
  width: 160px;
  height: 200px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-radius: 12px;
  cursor: pointer;
  color: white;
  position: relative;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  user-select: none;
}

.color-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    135deg,
    rgba(255, 255, 255, 0.1) 0%,
    rgba(255, 255, 255, 0.05) 50%,
    rgba(0, 0, 0, 0.05) 100%
  );
  border-radius: 12px;
  z-index: 1;
}

.color-card:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.2);
}

.color-card:active {
  transform: translateY(-4px) scale(1.01);
}

.value {
  font-weight: 700;
  font-size: 1.2rem;
  text-align: center;
  margin: 0;
  position: relative;
  z-index: 2;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
  font-family: 'Monaco', 'Consolas', monospace;
  letter-spacing: 0.5px;
}

.lock-btn {
  position: relative;
  z-index: 2;
  background: rgba(255, 255, 255, 0.25);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  padding: 0.75rem 1.5rem;
  border-radius: 24px;
  cursor: pointer;
  color: inherit;
  font-size: 1.1rem;
  font-weight: 600;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 120px;
}

.lock-btn:hover {
  background: rgba(255, 255, 255, 0.4);
  border-color: rgba(255, 255, 255, 0.5);
  transform: scale(1.05);
}

.lock-btn:active {
  transform: scale(0.95);
}

@media (max-width: 768px) {
  .color-card {
    width: 140px;
    height: 180px;
    padding: 1.25rem;
  }

  .value {
    font-size: 1rem;
  }

  .lock-btn {
    padding: 0.5rem 1rem;
    font-size: 1rem;
    min-width: 100px;
  }
}

@media (max-width: 480px) {
  .color-card {
    width: 120px;
    height: 160px;
    padding: 1rem;
  }

  .value {
    font-size: 0.9rem;
  }

  .lock-btn {
    padding: 0.4rem 0.8rem;
    font-size: 0.9rem;
    min-width: 90px;
  }
}
</style>