<template>
  <section class="h-screen w-screen bg-amber-100 flex flex-col justify-center items-center p-4">
    <h1 class="text-3xl font-bold mb-4 text-center">Random Password Generator</h1>
    
    <!-- Password Display -->
    <div 
      class="min-h-20  min-w-[250px] bg-white border border-black rounded-2xl flex items-center justify-center p-4 mb-4 text-sm lg:text-xl font-mono text-center"
    >
      {{ password || "Click 'Generate Password' to start" }}
    </div>
    
    <!-- Copy Button -->
    <button
      v-if="password"
      @click="copyPassword"
      class="mb-4 px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-lg font-medium transition"
    >
      {{ copySuccess ? "Copied!" : "Copy Password" }}
    </button>
    
    <!-- Password Length -->
    <div class="mb-4 w-full max-w-md">
      <p class="text-lg mb-2 text-center">Password Length: {{ passwordRange }}</p>
      <input
        type="range"
        min="6"
        max="100"
        v-model.number="passwordRange"
        class="w-full"
      />
    </div>
    
    <!-- Options Box -->
    <div class="mb-6 w-full max-w-md bg-white border border-black rounded-xl p-4">
      <h2 class="text-lg font-semibold mb-3 text-center">Select Options</h2>
      
      <div class="grid grid-cols-2 gap-3">
        <div class="flex items-center">
          <input type="checkbox" id="upper" value="upper" v-model="selectedOptions" class="mr-2 h-4 w-4" />
          <label for="upper">A-Z</label>
        </div>
        
        <div class="flex items-center">
          <input type="checkbox" id="lower" value="lower" v-model="selectedOptions" class="mr-2 h-4 w-4" />
          <label for="lower">a-z</label>
        </div>
        
        <div class="flex items-center">
          <input type="checkbox" id="special" value="special" v-model="selectedOptions" class="mr-2 h-4 w-4" />
          <label for="special">!@#$%^&*()</label>
        </div>
        
        <div class="flex items-center">
          <input type="checkbox" id="number" value="number" v-model="selectedOptions" class="mr-2 h-4 w-4" />
          <label for="number">0-9</label>
        </div>
      </div>
    </div>
    
    <!-- Generate Button -->
    <button
      @click="genPass"
      class="px-6 py-3 mt-2 text-xl font-bold border-2 border-green-800 rounded-full hover:bg-green-800 hover:text-white cursor-pointer transition"
    >
      Generate Password
    </button>
    
    <!-- Error Message -->
    <h2 class="mt-4 text-lg text-red-600 font-bold" v-if="showError">
      Please select at least one option
    </h2>
    
    <!-- Signature -->
     <div class="mt-8 bg-black/10 backdrop-blur-sm rounded-xl px-4 py-2">
      <p class=" text-gray-700 text-xl">
        Made by 
        <a 
          href="https://github.com/fatintawsifhoque" 
          target="_blank"
          class="text-amber-700 font-bold hover:underline text-xl"
        >
          Fatin Tawsif Hoque
        </a>
      </p>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";

const password = ref("");
const passwordRange = ref(8);
const selectedOptions = ref([]);
const showError = ref(false);
const copySuccess = ref(false);

// Character sets
const charSets = {
  upper: "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
  lower: "abcdefghijklmnopqrstuvwxyz",
  special: "!@#$%^&*()",
  number: "0123456789"
};

// Generate password
const genPass = () => {
  if (selectedOptions.value.length === 0) {
    showError.value = true;
    password.value = "";
    return;
  }
  
  showError.value = false;
  
  // Build character pool
  let pool = "";
  selectedOptions.value.forEach(option => {
    pool += charSets[option];
  });
  
  // Generate password
  let result = "";
  for (let i = 0; i < passwordRange.value; i++) {
    const randomIndex = Math.floor(Math.random() * pool.length);
    result += pool[randomIndex];
  }
  
  password.value = result;
  copySuccess.value = false;
};

// Copy to clipboard
const copyPassword = () => {
  if (!password.value) return;
  
  navigator.clipboard.writeText(password.value).then(() => {
    copySuccess.value = true;
    setTimeout(() => {
      copySuccess.value = false;
    }, 2000);
  });
};
</script>