<script setup lang="ts">
import { TresCanvas } from '@tresjs/core'
import { ref, computed } from 'vue'

// We can control rotation with Vue reactivity
// Option 1: Type the ref explicitly as a tuple
// const cubeRotation = ref<[number, number, number]>([0, 0, 0])

// Option 2: Alternative - use as const
// Separate rotation values
const rotationX = ref(0)
const rotationY = ref(0)

// Computed property for the rotation tuple
const cubeRotation = computed((): [number, number, number] => [
  rotationX.value,
  rotationY.value, 
  0
])

// Animate using Vue's reactivity (Option 1)
// const animate = () => {
//   cubeRotation.value = [
//     cubeRotation.value[0] + 0.01,
//     cubeRotation.value[1] + 0.01,
//     cubeRotation.value[2]
//   ]
//   requestAnimationFrame(animate)
// }

// Animate (Option 2)
const animate = () => {
  rotationX.value += 0.01
  rotationY.value += 0.01
  requestAnimationFrame(animate)
}

animate()

console.log('Tres.js scene running!')
</script>

<template>
  <div class="step-container">
    <TresCanvas class="scene-container">
      <!-- Camera -->
      <TresPerspectiveCamera :position="[0, 0, 5]" />
      
      <!-- The same cube, but declarative -->
      <TresMesh :rotation="cubeRotation">
        <TresBoxGeometry />
        <TresMeshBasicMaterial color="green" />
      </TresMesh>
    </TresCanvas>
  </div>
</template>

<style scoped>
.step-container {
  height: 100%;
  width: 100%;
}

.scene-container {
  width: 100%;
  height: 100%;
}
</style>