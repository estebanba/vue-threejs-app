<script setup lang="ts">
import { TresCanvas } from '@tresjs/core'
import { OrbitControls } from '@tresjs/cientos'
import { ref, computed } from 'vue'


console.log('Step 3: Static scene with controls')
</script>

<template>
  <div class="step-container">
    <TresCanvas class="scene-container">
      <TresPerspectiveCamera :position="[0, 0, 5]" />

       <!-- Three-point lighting setup -->
      <TresAmbientLight :intensity="0.2" />
      <TresDirectionalLight 
        :position="[5, 8, 5]" 
        :intensity="1.2"
        :cast-shadow="true"
      />
      <TresDirectionalLight :position="[-5, 3, -5]" :intensity="0.3" />
      <TresPointLight :position="[0, 5, 0]" :intensity="0.4" />

      <!-- Add orbit controls -->
      <OrbitControls 
        :enable-damping="true" 
        :damping-factor="0.05"
       
      />
      
      <!-- Main object -->
      <TresMesh :cast-shadow="true">
        <TresBoxGeometry />
        <TresMeshStandardMaterial :color="0x4f46e5" :metalness="0.3" :roughness="0.4" />
      </TresMesh>


      <!-- Ground plane for shadows -->
      <TresMesh 
        :rotation="[-Math.PI / 2, 0, 0]" 
        :position="[0, 0, 0]"
        :receive-shadow="true"
      >
        <TresPlaneGeometry :args="[20, 20]" />
        <TresMeshStandardMaterial :color="0x404040" />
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