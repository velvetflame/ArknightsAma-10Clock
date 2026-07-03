<script setup>
import CalciteClockScene from './components/CalciteClockScene.vue';
</script>

<template>
  <main class="experience" aria-label="Arknights Ama-10 clock">
    <CalciteClockScene />

    <section class="hud hud-left" aria-hidden="true">
      <div class="hud-kicker">RHODES / CRITICAL PHASE</div>
      <div class="hud-title">KAL'TSIT</div>
      <div class="hud-row">
        <span>QUADRANT III</span>
        <span>LOCKED</span>
      </div>
    </section>

    <section class="hud hud-right" aria-hidden="true">
      <div class="status-grid">
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
      </div>
      <div class="hud-row">
        <span>PHASE</span>
        <span>+2</span>
      </div>
    </section>
  </main>
</template>
