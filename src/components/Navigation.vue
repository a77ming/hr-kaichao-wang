<template>
  <nav class="fixed top-0 w-full z-50 glass-effect">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-16">
        <!-- Logo -->
        <div class="flex items-center">
          <div class="flex-shrink-0 flex items-center">
            <div class="w-8 h-8 bg-primary rounded-lg flex items-center justify-center mr-3">
              <span class="text-white font-bold text-sm">HR</span>
            </div>
            <span class="text-xl font-bold text-text-primary">HR开聊王</span>
          </div>
        </div>

        <!-- Desktop Navigation -->
        <div class="hidden md:block">
          <div class="ml-10 flex items-baseline space-x-8">
            <a href="#features" class="text-text-secondary hover:text-primary transition-colors duration-300">功能特性</a>
            <a href="#workflow" class="text-text-secondary hover:text-primary transition-colors duration-300">使用流程</a>
            <a href="#comparison" class="text-text-secondary hover:text-primary transition-colors duration-300">效果对比</a>
            <a href="#platforms" class="text-text-secondary hover:text-primary transition-colors duration-300">支持平台</a>
            <a href="#faq" class="text-text-secondary hover:text-primary transition-colors duration-300">常见问题</a>
          </div>
        </div>

        <!-- CTA Button -->
        <div class="hidden md:block">
          <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-primary inline-block">
            免费下载
          </a>
        </div>

        <!-- Mobile menu button -->
        <div class="md:hidden">
          <button @click="mobileMenuOpen = !mobileMenuOpen" class="text-text-secondary hover:text-primary">
            <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile menu -->
    <div v-show="mobileMenuOpen" class="md:hidden glass-effect">
      <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
        <a href="#features" class="block px-3 py-2 text-text-secondary hover:text-primary">功能特性</a>
        <a href="#workflow" class="block px-3 py-2 text-text-secondary hover:text-primary">使用流程</a>
        <a href="#comparison" class="block px-3 py-2 text-text-secondary hover:text-primary">效果对比</a>
        <a href="#platforms" class="block px-3 py-2 text-text-secondary hover:text-primary">支持平台</a>
        <a href="#faq" class="block px-3 py-2 text-text-secondary hover:text-primary">常见问题</a>
        <div class="px-3 py-2">
          <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-primary w-full inline-block text-center">免费下载</a>
        </div>
      </div>
    </div>
  </nav>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'Navigation',
  setup() {
    const mobileMenuOpen = ref(false)
    
    return {
      mobileMenuOpen
    }
  }
}
</script>