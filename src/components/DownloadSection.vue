<template>
  <section class="py-20 bg-background relative overflow-hidden">
    <!-- Background Elements -->
    <div class="absolute inset-0">
      <div class="absolute top-10 left-10 w-64 h-64 bg-white/5 rounded-full blur-3xl"></div>
      <div class="absolute bottom-10 right-10 w-80 h-80 bg-white/5 rounded-full blur-3xl"></div>
    </div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-text-primary mb-4">
          立即下载安装
        </h2>
        <p class="text-xl text-text-secondary max-w-3xl mx-auto">
          简单几步，开启AI智能招聘新体验
        </p>
      </div>

      <!-- Download Cards -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 mb-16">
        <!-- Chrome Store Download -->
        <div class="bg-white rounded-3xl p-8 shadow-lg">
          <div class="text-center mb-8">
            <div class="w-20 h-20 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6">
              <span class="text-4xl">🌐</span>
            </div>
            <h3 class="text-2xl font-bold text-text-primary mb-4">Chrome商店下载</h3>
            <p class="text-text-secondary">
              官方渠道，安全可靠，自动更新
            </p>
          </div>

          <div class="space-y-4 mb-8">
            <div class="flex items-center text-text-primary">
              <svg class="w-5 h-5 mr-3 text-green-400" fill="currentColor" viewBox="0 0 20 20">
                <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
              </svg>
              <span>官方认证，安全保障</span>
            </div>
            <div class="flex items-center text-text-primary">
              <svg class="w-5 h-5 mr-3 text-green-400" fill="currentColor" viewBox="0 0 20 20">
                <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
              </svg>
              <span>自动更新到最新版本</span>
            </div>
            <div class="flex items-center text-text-primary">
              <svg class="w-5 h-5 mr-3 text-green-400" fill="currentColor" viewBox="0 0 20 20">
                <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
              </svg>
              <span>用户评价和反馈</span>
            </div>
          </div>

          <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="w-full btn-primary flex items-center justify-center">
            <svg class="w-6 h-6 mr-3" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
            </svg>
            前往下载页面
          </a>
        </div>

        <!-- Installation Guide -->
        <div class="bg-white rounded-3xl p-8 shadow-lg">
          <div class="text-center mb-8">
            <div class="w-20 h-20 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6">
              <span class="text-4xl">📋</span>
            </div>
            <h3 class="text-2xl font-bold text-text-primary mb-4">安装指南</h3>
            <p class="text-text-secondary">
              详细步骤，轻松上手
            </p>
          </div>

          <div class="space-y-6">
            <div class="flex items-start">
              <div class="w-8 h-8 bg-primary rounded-full flex items-center justify-center mr-4 mt-1">
                <span class="text-white font-bold text-sm">1</span>
              </div>
              <div class="text-text-primary">
                <div class="font-semibold mb-1">访问Chrome商店</div>
                <div class="text-sm text-text-secondary">点击上方按钮或搜索"HR开聊王"</div>
              </div>
            </div>

            <div class="flex items-start">
              <div class="w-8 h-8 bg-primary rounded-full flex items-center justify-center mr-4 mt-1">
                <span class="text-white font-bold text-sm">2</span>
              </div>
              <div class="text-text-primary">
                <div class="font-semibold mb-1">点击"添加至Chrome"</div>
                <div class="text-sm text-text-secondary">确认安装权限，等待下载完成</div>
              </div>
            </div>

            <div class="flex items-start">
              <div class="w-8 h-8 bg-primary rounded-full flex items-center justify-center mr-4 mt-1">
                <span class="text-white font-bold text-sm">3</span>
              </div>
              <div class="text-text-primary">
                <div class="font-semibold mb-1">完成安装配置</div>
                <div class="text-sm text-text-secondary">按照引导完成初始设置</div>
              </div>
            </div>

            <div class="flex items-start">
              <div class="w-8 h-8 bg-primary rounded-full flex items-center justify-center mr-4 mt-1">
                <span class="text-white font-bold text-sm">4</span>
              </div>
              <div class="text-text-primary">
                <div class="font-semibold mb-1">开始使用</div>
                <div class="text-sm text-text-secondary">访问招聘网站，体验AI智能筛选</div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- System Requirements -->
      <div class="bg-white rounded-3xl p-8 mb-16 shadow-lg">
        <div class="text-center mb-8">
          <h3 class="text-2xl font-bold text-text-primary mb-4">
            系统要求
          </h3>
          <p class="text-text-secondary">
            确保您的系统满足以下要求
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="text-center">
            <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-2xl">🌐</span>
            </div>
            <h4 class="text-lg font-bold text-text-primary mb-2">浏览器版本</h4>
            <p class="text-text-secondary">Chrome 88+</p>
          </div>

          <div class="text-center">
            <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-2xl">💻</span>
            </div>
            <h4 class="text-lg font-bold text-text-primary mb-2">操作系统</h4>
            <p class="text-text-secondary">Windows / macOS / Linux</p>
          </div>

          <div class="text-center">
            <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-2xl">🌍</span>
            </div>
            <h4 class="text-lg font-bold text-text-primary mb-2">网络连接</h4>
            <p class="text-text-secondary">稳定的互联网连接</p>
          </div>
        </div>
      </div>

      <!-- Support Links -->
      <div class="text-center">
        <h3 class="text-2xl font-bold text-text-primary mb-8">
          需要帮助？
        </h3>
        
        <div class="flex flex-col sm:flex-row gap-4 justify-center items-center">
          <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-secondary flex items-center">
            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.746 0 3.332.477 4.5 1.253v13C20.832 18.477 19.246 18 17.5 18c-1.746 0-3.332.477-4.5 1.253"/>
            </svg>
            使用教程
          </a>
          
          <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-secondary flex items-center">
            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
            </svg>
            联系我们
          </a>
          
          <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-secondary flex items-center">
            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
            </svg>
            更新日志
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'DownloadSection'
}
</script>