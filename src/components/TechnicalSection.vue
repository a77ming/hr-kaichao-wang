<template>
  <section class="py-20 bg-background">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-text-primary mb-4">
          技术优势
        </h2>
        <p class="text-xl text-text-secondary max-w-3xl mx-auto">
          基于前沿AI技术，为招聘行业带来革命性体验
        </p>
      </div>

      <!-- Technical Features -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-12 mb-16">
        <!-- Left: Technical Details -->
        <div class="space-y-8">
          <!-- AI Model -->
          <div class="card">
            <div class="flex items-start">
              <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center mr-4 mt-1">
                <span class="text-2xl">🧠</span>
              </div>
              <div class="flex-1">
                <h3 class="text-xl font-bold text-text-primary mb-2">GPT-4o-mini模型</h3>
                <p class="text-text-secondary mb-3">
                  采用OpenAI最新的GPT-4o-mini模型，具备强大的自然语言理解和分析能力
                </p>
                <div class="flex flex-wrap gap-2">
                  <span class="bg-primary/10 text-primary px-3 py-1 rounded-full text-sm">业界领先</span>
                  <span class="bg-primary/10 text-primary px-3 py-1 rounded-full text-sm">高精度分析</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Response Speed -->
          <div class="card">
            <div class="flex items-start">
              <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center mr-4 mt-1">
                <span class="text-2xl">⚡</span>
              </div>
              <div class="flex-1">
                <h3 class="text-xl font-bold text-text-primary mb-2">极速响应</h3>
                <p class="text-text-secondary mb-3">
                  1-3秒完成候选人分析，支持批量处理，大幅提升工作效率
                </p>
                <div class="flex flex-wrap gap-2">
                  <span class="bg-success/10 text-success px-3 py-1 rounded-full text-sm">1-3秒分析</span>
                  <span class="bg-success/10 text-success px-3 py-1 rounded-full text-sm">批量处理</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Intelligent Degradation -->
          <div class="card">
            <div class="flex items-start">
              <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center mr-4 mt-1">
                <span class="text-2xl">🛡️</span>
              </div>
              <div class="flex-1">
                <h3 class="text-xl font-bold text-text-primary mb-2">智能降级</h3>
                <p class="text-text-secondary mb-3">
                  服务异常时自动切换到备用方案，确保服务连续性和稳定性
                </p>
                <div class="flex flex-wrap gap-2">
                  <span class="bg-secondary/10 text-secondary px-3 py-1 rounded-full text-sm">高可用</span>
                  <span class="bg-secondary/10 text-secondary px-3 py-1 rounded-full text-sm">自动切换</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Data Security -->
          <div class="card">
            <div class="flex items-start">
              <div class="w-12 h-12 bg-primary/10 rounded-xl flex items-center justify-center mr-4 mt-1">
                <span class="text-2xl">🔒</span>
              </div>
              <div class="flex-1">
                <h3 class="text-xl font-bold text-text-primary mb-2">数据安全</h3>
                <p class="text-text-secondary mb-3">
                  本地处理敏感信息，严格保护用户隐私，符合数据安全规范
                </p>
                <div class="flex flex-wrap gap-2">
                  <span class="bg-green-100 text-green-700 px-3 py-1 rounded-full text-sm">本地处理</span>
                  <span class="bg-green-100 text-green-700 px-3 py-1 rounded-full text-sm">隐私保护</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right: Architecture Diagram -->
        <div class="card">
          <h3 class="text-xl font-bold text-text-primary mb-6 text-center">
            技术架构
          </h3>
          
          <div class="space-y-4">
            <!-- Browser Layer -->
            <div class="bg-blue-50 rounded-xl p-4 text-center">
              <div class="text-2xl mb-2">🌐</div>
              <div class="font-semibold text-text-primary">Chrome浏览器</div>
              <div class="text-sm text-text-secondary">用户界面层</div>
            </div>

            <div class="flex justify-center">
              <svg class="w-6 h-6 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
              </svg>
            </div>

            <!-- Extension Layer -->
            <div class="bg-green-50 rounded-xl p-4 text-center">
              <div class="text-2xl mb-2">🔧</div>
              <div class="font-semibold text-text-primary">HR开聊王插件</div>
              <div class="text-sm text-text-secondary">数据处理与分析</div>
            </div>

            <div class="flex justify-center">
              <svg class="w-6 h-6 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
              </svg>
            </div>

            <!-- AI Layer -->
            <div class="bg-purple-50 rounded-xl p-4 text-center">
              <div class="text-2xl mb-2">🧠</div>
              <div class="font-semibold text-text-primary">GPT-4o-mini</div>
              <div class="text-sm text-text-secondary">AI分析引擎</div>
            </div>

            <div class="flex justify-center">
              <svg class="w-6 h-6 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
              </svg>
            </div>

            <!-- Platform Layer -->
            <div class="bg-orange-50 rounded-xl p-4 text-center">
              <div class="text-2xl mb-2">🌐</div>
              <div class="font-semibold text-text-primary">招聘平台</div>
              <div class="text-sm text-text-secondary">Boss直聘、拉勾等</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Performance Metrics -->
      <div class="bg-white rounded-3xl p-8 shadow-lg">
        <div class="text-center mb-8">
          <h3 class="text-2xl md:text-3xl font-bold text-text-primary mb-4">
            性能指标
          </h3>
          <p class="text-text-secondary">
            经过严格测试验证的技术性能数据
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <!-- Analysis Speed -->
          <div class="text-center p-6 bg-blue-50 rounded-2xl">
            <div class="text-4xl mb-4">⚡</div>
            <h4 class="text-lg font-bold text-text-primary mb-2">分析速度</h4>
            <div class="text-3xl font-bold text-primary mb-2">1-3秒</div>
            <p class="text-text-secondary text-sm">
              单个候选人分析时间
            </p>
          </div>

          <!-- Accuracy Rate -->
          <div class="text-center p-6 bg-green-50 rounded-2xl">
            <div class="text-4xl mb-4">🎯</div>
            <h4 class="text-lg font-bold text-text-primary mb-2">准确率</h4>
            <div class="text-3xl font-bold text-success mb-2">85%+</div>
            <p class="text-text-secondary text-sm">
              匹配分析准确率
            </p>
          </div>

          <!-- Uptime -->
          <div class="text-center p-6 bg-purple-50 rounded-2xl">
            <div class="text-4xl mb-4">🛡️</div>
            <h4 class="text-lg font-bold text-text-primary mb-2">可用性</h4>
            <div class="text-3xl font-bold text-secondary mb-2">99.9%</div>
            <p class="text-text-secondary text-sm">
              服务可用时间
            </p>
          </div>

          <!-- Batch Processing -->
          <div class="text-center p-6 bg-orange-50 rounded-2xl">
            <div class="text-4xl mb-4">📊</div>
            <h4 class="text-lg font-bold text-text-primary mb-2">批处理</h4>
            <div class="text-3xl font-bold text-orange-600 mb-2">1000+</div>
            <p class="text-text-secondary text-sm">
              同时处理简历数量
            </p>
          </div>
        </div>
      </div>

      <!-- Security Features -->
      <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
        <div class="card text-center">
          <div class="w-16 h-16 bg-green-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
            <span class="text-2xl">🔐</span>
          </div>
          <h4 class="text-lg font-bold text-text-primary mb-2">端到端加密</h4>
          <p class="text-text-secondary text-sm">
            数据传输全程加密保护
          </p>
        </div>

        <div class="card text-center">
          <div class="w-16 h-16 bg-blue-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
            <span class="text-2xl">🏠</span>
          </div>
          <h4 class="text-lg font-bold text-text-primary mb-2">本地处理</h4>
          <p class="text-text-secondary text-sm">
            敏感信息本地处理，不上传
          </p>
        </div>

        <div class="card text-center">
          <div class="w-16 h-16 bg-purple-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
            <span class="text-2xl">✅</span>
          </div>
          <h4 class="text-lg font-bold text-text-primary mb-2">合规认证</h4>
          <p class="text-text-secondary text-sm">
            符合数据保护法规要求
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'TechnicalSection'
}
</script>