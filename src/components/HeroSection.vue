<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden pt-16 bg-background">
    <!-- Background -->
    <div class="absolute inset-0 bg-white"></div>
    
    <!-- Animated background elements -->
    <div class="absolute inset-0">
      <div class="absolute top-20 left-10 w-72 h-72 bg-white/5 rounded-full blur-3xl animate-float"></div>
      <div class="absolute bottom-20 right-10 w-96 h-96 bg-white/5 rounded-full blur-3xl animate-float" style="animation-delay: 1s;"></div>
    </div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
      <div class="animate-fade-in">
        <!-- Main Title -->
        <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold text-text-primary mb-6">
          HR开聊王
          <span class="block text-2xl md:text-3xl lg:text-4xl font-normal mt-2 text-text-secondary">
            AI智能招聘助手
          </span>
        </h1>

        <!-- Subtitle -->
        <p class="text-xl md:text-2xl text-text-secondary mb-12 max-w-4xl mx-auto leading-relaxed">
          让每一次开聊都精准有效，AI驱动的智能招聘新体验
        </p>

        <!-- Core Selling Points -->
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 mb-12 max-w-4xl mx-auto">
          <div class="bg-white rounded-2xl p-4 text-center shadow-lg">
            <div class="text-3xl mb-2">🧠</div>
            <div class="text-text-primary font-medium">AI智能分析</div>
          </div>
          <div class="bg-white rounded-2xl p-4 text-center shadow-lg">
            <div class="text-3xl mb-2">⚡</div>
            <div class="text-text-primary font-medium">效率提升50%</div>
          </div>
          <div class="bg-white rounded-2xl p-4 text-center shadow-lg">
            <div class="text-3xl mb-2">🎯</div>
            <div class="text-text-primary font-medium">准确率达85%</div>
          </div>
          <div class="bg-white rounded-2xl p-4 text-center shadow-lg">
            <div class="text-3xl mb-2">🌐</div>
            <div class="text-text-primary font-medium">多平台支持</div>
          </div>
        </div>

        <!-- CTA Buttons -->
        <div class="flex flex-col sm:flex-row gap-4 justify-center items-center mb-12">
          <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-primary text-lg px-10 py-4 inline-block">
            <span class="flex items-center">
              <svg class="w-5 h-5 mr-2" fill="currentColor" viewBox="0 0 20 20">
                <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
              </svg>
              免费下载插件
            </span>
          </a>
          <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-secondary inline-block">
            关于我们
          </a>
        </div>

        <!-- Trust Indicators -->
        <div class="flex flex-col sm:flex-row items-center justify-center gap-8 text-text-secondary">
          <div class="flex items-center">
            <div class="flex text-yellow-400 mr-2">
              <span>⭐⭐⭐⭐⭐</span>
            </div>
            <span>Chrome商店 4.8分</span>
          </div>
          <div class="flex items-center">
            <svg class="w-5 h-5 mr-2" fill="currentColor" viewBox="0 0 20 20">
              <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
            </svg>
            <span>10,000+ 用户信赖</span>
          </div>
        </div>
      </div>

      <!-- Product Screenshot -->
      <div class="mt-16 animate-slide-up">
        <div class="relative max-w-4xl mx-auto">
          <div class="bg-white rounded-3xl p-8 shadow-2xl">
            <div class="rounded-2xl aspect-video overflow-hidden">
              <img src="/images/zhanshi.png" alt="HR开聊王插件界面展示" class="w-full h-full object-cover">
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce">
      <svg class="w-6 h-6 text-text-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
      </svg>
    </div>
  </section>
</template>

<script>
export default {
  name: 'HeroSection'
}
</script>