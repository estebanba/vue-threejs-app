<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'
import * as THREE from 'three'

// Template ref for the container
const sceneContainer = ref<HTMLElement>()

let animationId: number

onMounted(() => {
  if (!sceneContainer.value) return
  
  // Basic Three.js setup
  const scene = new THREE.Scene()
  const camera = new THREE.PerspectiveCamera(75, 1, 0.1, 1000)
  const renderer = new THREE.WebGLRenderer()
  
  // Set size to container
  const container = sceneContainer.value
  renderer.setSize(container.clientWidth, container.clientHeight)
  container.appendChild(renderer.domElement)
  
  // Geometry, Material, Mesh
  const geometry = new THREE.BoxGeometry()
  const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 })
  const cube = new THREE.Mesh(geometry, material)
  scene.add(cube)
  
  camera.position.z = 5
  
  // Render once
  // renderer.render(scene, camera)
  
  // Animation loop
  const animate = () => {
    animationId = requestAnimationFrame(animate)
    
    // Rotate the cube
    cube.rotation.x += 0.01
    cube.rotation.y += 0.01
    
    renderer.render(scene, camera)
  }
  
  animate() // Start the loop
  console.log('Animated 3D scene running!')

})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})

</script>

<template>
  <div class="step-container">

    <div ref="sceneContainer" class="scene-container">
      <!-- Three.js renders here -->
    </div>
  </div>
</template>

<style scoped>
.step-container {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.step-header {
  padding: 20px;
  background: #f8f9fa;
  border-bottom: 1px solid #e9ecef;
}

.step-header h1 {
  margin: 0 0 8px 0;
  color: #2d3748;
}

.step-header p {
  margin: 0;
  color: #64748b;
}

.scene-container {
  flex: 1;
  background: #1a1a1a;
}
</style>