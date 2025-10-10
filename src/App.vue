<script setup lang="ts">
import { ref } from 'vue'
import Step1RawThreeJS from './components/Step1RawThreeJS.vue'
import Step2TresJS from './components/Step2TresJS.vue'
import Step3WithControls from './components/Step3WithControls.vue'
import Step4FileLoading from './components/Step4FileLoading.vue'

const currentStep = ref('step1')

const steps = [
  { id: 'step1', title: 'Raw Three.js + TypeScript', description: 'Basic spinning cube with manual Three.js setup' },
  { id: 'step2', title: 'Tres.js (Declarative)', 
    description: 'Same cube using Vue-style declarative components' },
  { 
    id: 'step3', 
    title: 'Enhanced Scene', 
    description: 'Lighting, shadows, orbit controls, and materials' 
  },
  { 
    id: 'step4', 
    title: 'Gltf File Loading', 
    description: 'Load and display external 3D models (gltf/glb)' 
  },
  
  
  // We'll add more here
]

const showStep = (stepId: string) => {
  currentStep.value = stepId
}

</script>

<template>
  <div id="app">
    <nav class="sidebar">
      <h2>Vue + Three.js</h2>
      
      <div class="steps-list">
        <button 
          v-for="step in steps" 
          :key="step.id"
          :class="{ active: currentStep === step.id }"
          @click="showStep(step.id)"
          class="step-button"
        >
          <h3>{{ step.title }}</h3>
          <p>{{ step.description }}</p>
        </button>
      </div>
    </nav>

    <main class="content">
      <Step1RawThreeJS v-if="currentStep === 'step1'" />
      <Step2TresJS v-if="currentStep === 'step2'" />
      <Step3WithControls v-if="currentStep === 'step3'" />
      <!-- Step4 uses async useGLTF, so it needs Suspense -->
      <Suspense v-if="currentStep === 'step4'">
        <Step4FileLoading />
        <template #fallback>
          <div style="padding: 20px;">Loading model...</div>
        </template>
      </Suspense>
     
      
    </main>


  </div>
</template>

<style scoped>
#app {
  display: flex;
  height: 100vh;
  margin: 0;
  font-family: Arial, sans-serif;
}

.sidebar {
  width: 350px;
  padding: 20px;
  overflow-y: auto;
}

.sidebar h2 {
  margin-top: 0;
}

.step-button {
  width: 100%;
 
  border: 1px solid #4a4a4a;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;

  cursor: pointer;
  text-align: left;
  transition: all 0.2s;
}

.step-button:hover {
  background: #f8f8f8;
}

.step-button.active {
  
  border-color: #63f19c;
}

.step-button h3 {
  margin: 0 0 8px 0;
  font-size: 14px;
}

.step-button p {
  margin: 0;
  font-size: 12px;
  opacity: 0.8;
}

.content {
  flex: 1;
  position: relative;
}
</style>
