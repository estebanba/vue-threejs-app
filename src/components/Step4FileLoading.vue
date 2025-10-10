<script setup lang="ts">
import { TresCanvas } from '@tresjs/core'
import { OrbitControls, GLTFModel } from '@tresjs/cientos'

// Models from Poimandres Market https://market.pmnd.rs/models/categories/architecture
// const modelsUrl = [
//   'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-3/model.gltf',
//   'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-18/model.gltf',
//   'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-4/model.gltf',
//   'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-5/model.gltf',
//   'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-6/model.gltf',
//   'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-7/model.gltf',
//   'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house1/model.gltf'
// ]

const models = [
  { url: 'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-3/model.gltf', position: [0, 0, 0] },
  { url: 'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-18/model.gltf', position: [2, 0, 0] },
  { url: 'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-4/model.gltf', position: [0, 0, 0] },
  { url: 'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-5/model.gltf', position: [0, 0, 0] },
  { url: 'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-6/model.gltf', position: [0, 0, 0] },
  { url: 'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house-7/model.gltf', position: [0, 0, 0] },
  { url: 'https://vazxmixjsiawhamofees.supabase.co/storage/v1/object/public/models/house1/model.gltf', position: [0, 0, 0] }
];

console.log('Step 4: GLTF file loading')
</script>

<template>
  <div class="step-container">
    <div class="controls-panel">
      <h3>GLTF Model Loader</h3>
      <p class="status">House model from web URL</p>
    </div>

    <TresCanvas class="scene-container" :shadows="true">
      <TresPerspectiveCamera :position="[8, 6, 8]" :look-at="[0, 0, 0]" />
      
      <TresAmbientLight :intensity="0.5" />
      <TresDirectionalLight 
        :position="[10, 10, 5]" 
        :intensity="1"
        :cast-shadow="true"
      />
      
      <OrbitControls :enable-damping="true" />
      
      <!-- Use GLTFModel component with scaling and positioning -->
       
        <GLTFModel
          v-for="({url, position}, index) in models"
          :path="url" 
          :scale="1"
          :position="position"
          :draco="true"
        />
       
      
      
      <!-- Ground plane -->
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
  position: relative;
}

.controls-panel {
  position: absolute;
  top: 20px;
  left: 20px;
  z-index: 100;
  background: rgba(0, 0, 0, 0.8);
  padding: 20px;
  border-radius: 8px;
  color: white;
}

.controls-panel h3 {
  margin: 0 0 12px 0;
  font-size: 16px;
}


.status {
  margin: 12px 0 0 0;
  font-size: 12px;
  color: #10b981;
}

.scene-container {
  width: 100%;
  height: 100%;
}
</style>