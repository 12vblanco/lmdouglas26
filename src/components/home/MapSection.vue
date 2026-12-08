<!-- src/components/home/MapSection.vue -->
<template>
  <section class="map-section" id="map">
    <div class="container">
      <!-- Semantic heading + description for search engines and screen readers.
           Visually hidden because the map artwork carries its own title. -->
      <div class="map-header sr-only">
        <h2 class="map-title">Explore the World of Gharantia</h2>
        <p class="map-subtitle">
          Journey across the realm of the Endless War — its duchies, cities,
          gods, and the untamed lands beyond. Hover the map to uncover the lore
          of each location.
        </p>
      </div>
      <div class="map-container" ref="mapContainer">
        <!-- Map Image -->
        <img
          :src="mapImageSrc"
          :srcset="mapImageSrcset"
          sizes="(max-width: 768px) 100vw, 1100px"
          alt="World Map of The Endless War"
          class="map-image"
        />
        
        <!-- Interactive Points -->
        <div class="map-interactive-layer">
          <div 
            v-for="point in mapPoints" 
            :key="point.id"
            class="map-point"
            :class="{ 
              'active': activePoint === point.id,
              'has-image': hasImage(point) 
            }"
            :style="{
              top: point.position.top,
              left: point.position.left,
              zIndex: activePoint === point.id ? 10000 : 10
            }"
            @mouseenter="activatePoint(point, $event)"
            @mouseleave="deactivatePoint"
            @click="activatePoint(point, $event)"
          >
            <div class="point-circle"></div>
            
            <!-- Tooltip -->
            <div 
              v-if="activePoint === point.id" 
              ref="tooltipEl"
              class="map-tooltip"
              :class="{ placed: tooltipStyle.visibility === 'visible' }"
              :style="tooltipStyle"
            >
              <div 
                class="tooltip-content"
                :class="{ 'no-type': !point.type || point.type.trim() === '' }"
              >
                <h3 class="tooltip-title">{{ point.title }}</h3>
                <p class="tooltip-description">{{ point.description }}</p>
                
                <!-- Full-width image (if exists) -->
                <div v-if="hasImage(point)" class="tooltip-image-container">
                  <img
                    :src="pointImage(point)"
                    :alt="point.title"
                    class="tooltip-image"
                    @load="positionTooltip"
                  />
                </div>
                
                <!-- Type badge – only show if type is not empty -->
                <span v-if="point.type && point.type.trim() !== ''" class="tooltip-type">
                  {{ point.type }}
                </span>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Map Overlay -->
        <div class="map-overlay">
          <h2 class="map-title">The Gharantia Realm</h2>
          <p class="map-description">
            Explore the realms, kingdoms, and battlefields of Gharantia.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, nextTick, onMounted, onBeforeUnmount } from 'vue';
import { mapPoints } from './heroData.js';
import { supportsWebp } from '../../utils/webp.js';
import mapBwJpg from '../../assets/images/map-bw.jpeg';
import mapBw600 from '../../assets/images/map-bw-600.webp';
import mapBw1100 from '../../assets/images/map-bw-1100.webp';

const activePoint = ref(null);
const mapContainer = ref(null);

// Original JPG as universal fallback; responsive .webp via srcset where supported.
const mapImageSrc = mapBwJpg;
const mapImageSrcset = supportsWebp()
  ? `${mapBw600} 600w, ${mapBw1100} 1100w`
  : undefined;
// Tooltip art is hidden on mobile, so a single .webp (no responsive set) is fine.
const pointImage = (point) =>
  supportsWebp() && point.imageWebp ? point.imageWebp : point.image;

const tooltipEl = ref(null);
const activePointEl = ref(null);
const HIDDEN = { top: '0px', left: '0px', visibility: 'hidden' };
const tooltipStyle = ref({ ...HIDDEN });

const activatePoint = (point, event) => {
  if (activePoint.value === point.id) return;
  activePoint.value = point.id;
  activePointEl.value = event?.currentTarget || null;
  tooltipStyle.value = { ...HIDDEN };
  nextTick(positionTooltip);
};

const deactivatePoint = () => {
  activePoint.value = null;
  activePointEl.value = null;
};

const hasImage = (point) => {
  return !!(point.image && point.image.trim && point.image.trim());
};

// Place the tooltip so it is fully inside the visible screen (below the fixed navbar).
// Tries below the dot, then above, then beside it; always clamped to the viewport.
const positionTooltip = () => {
  const el = Array.isArray(tooltipEl.value) ? tooltipEl.value[0] : tooltipEl.value;
  const pointEl = activePointEl.value;
  if (!el || !pointEl) return;

  const margin = 12;
  const gap = 14;
  const vw = document.documentElement.clientWidth;
  const vh = document.documentElement.clientHeight;
  const navBottom = document.querySelector('.navbar')?.getBoundingClientRect().bottom || 0;
  const minTop = Math.max(0, navBottom) + margin;
  const maxBottom = vh - margin;

  // offsetWidth/Height ignore the fade-in transform, so they give the real size.
  const tw = el.offsetWidth;
  const th = el.offsetHeight;
  const pr = pointEl.getBoundingClientRect();
  const cx = pr.left + pr.width / 2;
  const cy = pr.top + pr.height / 2;

  const clamp = (v, min, max) => Math.min(Math.max(v, min), Math.max(min, max));

  let top;
  let left;
  if (pr.bottom + gap + th <= maxBottom) {
    top = pr.bottom + gap;
    left = clamp(cx - tw / 2, margin, vw - margin - tw);
  } else if (pr.top - gap - th >= minTop) {
    top = pr.top - gap - th;
    left = clamp(cx - tw / 2, margin, vw - margin - tw);
  } else {
    top = clamp(cy - th / 2, minTop, maxBottom - th);
    const rightSpace = vw - margin - (pr.right + gap);
    left = rightSpace >= tw ? pr.right + gap : clamp(pr.left - gap - tw, margin, vw - margin - tw);
  }

  // The tooltip is absolutely positioned inside the dot element.
  tooltipStyle.value = {
    top: `${top - pr.top}px`,
    left: `${left - pr.left}px`,
    visibility: 'visible',
  };
};

const onViewportChange = () => {
  if (activePoint.value !== null) positionTooltip();
};

onMounted(() => {
  window.addEventListener('scroll', onViewportChange, { passive: true });
  window.addEventListener('resize', onViewportChange);
});

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onViewportChange);
  window.removeEventListener('resize', onViewportChange);
});
</script>

<style scoped>
.map-section {
  padding: 3rem 0;
  background: var(--white);
  color: var(--black);
  position: relative;
  z-index: 10;
  overflow: visible;
}

.map-header {
  text-align: center;
  max-width: 700px;
  margin: 0 auto 2.5rem;
}

.map-title {
  font-family: var(--font-heading);
  font-size: 2.2rem;
  line-height: 1.1;
  letter-spacing: -0.02em;
  color: var(--black);
  margin-bottom: 0.75rem;
}

.map-subtitle {
  font-family: var(--font-body);
  font-size: 1rem;
  line-height: 1.6;
  color: var(--black);
  opacity: 0.75;
}

@media (max-width: 768px) {
  .map-title {
    font-size: 1.75rem;
  }
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
  overflow: visible;
}

.map-container {
  position: relative;
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  border-radius: 12px;
  overflow: visible !important;
  z-index: 100;
  isolation: isolate;
}

.map-image {
  width: 100%;
  height: auto;
  display: block;
  object-fit: cover;
  border: var(--grey) 3px solid;
}

.map-interactive-layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
}

.map-point {
  position: absolute;
  transform: translate(-50%, -50%);
  cursor: pointer;
  transition: all 0.3s ease;
}

.map-point.active {
  z-index: 10000 !important;
}

/* Dot styles – default gold */
.map-point .point-circle {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid var(--black);
  background: var(--gold-dark);
  opacity: 0.7;
  position: relative;
}

/* Two‑tone red for points with images */
.map-point.has-image .point-circle {
  background: linear-gradient(135deg, #ffb3b3 0%, #ff6666 100%);
  border-color: #8b0000;
}
.map-point.has-image .point-circle::after {
  background: #cc0000;
  box-shadow: 0 0 4px rgba(204, 0, 0, 0.6);
}

.point-circle::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 15px;
  height: 15px;
  border-radius: 50%;
  background: var(--gold-light);
  opacity: 0.8;
  animation: pulse-scale 2s infinite ease-in-out;
}

@keyframes pulse-scale {
  0% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.8;
  }
  50% {
    transform: translate(-50%, -50%) scale(1.5);
    opacity: 0.9;
  }
  100% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.8;
  }
}

.map-point:hover .point-circle,
.map-point.active .point-circle {
  transform: scale(1.2);
}
.map-point:hover .point-circle,
.map-point.active .point-circle {
  box-shadow: 0 0 20px rgba(223, 172, 41, 0.5);
}
.map-point.has-image:hover .point-circle,
.map-point.has-image.active .point-circle {
  box-shadow: 0 0 20px rgba(255, 102, 102, 0.6);
}
.map-point:hover .point-circle::after,
.map-point.active .point-circle::after {
  animation: none;
}

/* Tooltip */
.map-tooltip {
  position: absolute;
  width: 380px;
  background: var(--white);
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  border: 2px solid var(--gold-dark);
  z-index: 999999 !important;
}

.map-tooltip.placed {
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.tooltip-content {
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
}

/* When there's no type badge, remove bottom padding */
.tooltip-content.no-type {
  padding-bottom: 0;
}

/* When there's no type badge, also remove bottom margin from image container */
.tooltip-content.no-type .tooltip-image-container {
  margin-bottom: 0;
}

.tooltip-title {
  font-family: var(--font-heading);
  font-size: 1.4rem;
  line-height: 1.2;
  margin-bottom: 0.5rem;
  color: var(--black);
  text-align: left;
}

.tooltip-description {
  font-family: var(--font-body);
  font-size: 0.95rem;
  line-height: 1.4;
  font-weight: 500;
  color: rgba(0, 0, 0, 0.8);
  margin-bottom: 1rem;
  text-align: left;
}

.tooltip-image-container {
  width: calc(100% + 2.5rem);
  margin-left: -1.25rem;
  margin-right: -1.25rem;
  margin-bottom: 1rem;
  background: #f5f5f5;
  display: flex;
  justify-content: center;
  align-items: center;
}

.tooltip-image {
  width: 100%;
  height: auto;
  max-height: max(140px, calc(100vh - 380px));
  display: block;
  object-fit: contain;
}

.tooltip-type {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  background: var(--gold-dark);
  color: var(--black);
  border-radius: 20px;
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  align-self: flex-start;
}

/* Map overlay text */
.map-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  padding: 2rem;
  pointer-events: none;
  z-index: 1;
}
.map-title {
  position: absolute;
  top: 30%;
  right: 27%;
  font-family: var(--font-heading);
  font-size: 2.4rem;
  line-height: 1.1;
  margin-bottom: 0.5rem;
  color: var(--black);
}
.map-description {
  position: absolute;
  top: 33.5%;
  right: 25%;
  font-family: var(--font-body);
  font-size: 1.1rem;
  line-height: 1.6;
  opacity: 0.9;
  max-width: 600px;
}

/* Responsive: hide interactive dots on mobile */
@media (max-width: 768px) {
  .map-section { padding: 4rem 0; }
  .container { padding: 0 1rem; }
  .map-point, .map-interactive-layer { display: none; }
  .map-overlay {
    position: relative;
    padding: 1.5rem;
    height: auto;
  }
  .map-title, .map-description {
    position: relative;
    top: auto;
    right: auto;
  }
  .map-title { font-size: 1.75rem; margin-bottom: 0.5rem; }
  .map-description { font-size: 1rem; }
}
@media (max-width: 480px) {
  .map-section { padding: 0; }
  .map-overlay { padding: rem; }
  .map-title { font-size: 1.5rem; }
}

/* Decorative border */
.map-container::before {
  content: '';
  position: absolute;
  top: -1px;
  left: -1px;
  right: -1px;
  bottom: -1px;
  background: linear-gradient(135deg, var(--gold-dark) 0%, transparent 20%, transparent 80%, var(--gold-dark) 100%);
  border-radius: 13px;
  z-index: -1;
  opacity: 0.3;
  transition: opacity 0.3s ease;
  pointer-events: none;
}
.map-container:hover::before { opacity: 0.6; }
</style>