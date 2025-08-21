<template>
  <section id="features" class="py-20 bg-background">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-text-primary mb-4">
          核心功能特性
        </h2>
        <p class="text-xl text-text-secondary max-w-3xl mx-auto">
          基于GPT-4o-mini模型的智能分析，让招聘工作更高效、更精准
        </p>
      </div>

      <!-- Features Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <!-- AI智能筛选 -->
        <div class="card group">
          <div class="text-center">
            <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6 group-hover:bg-primary/20 transition-colors duration-300">
              <span class="text-3xl">🤖</span>
            </div>
            <h3 class="text-xl font-semibold text-text-primary mb-4">AI智能筛选</h3>
            <p class="text-text-secondary mb-4">
              GPT-4o-mini模型深度分析候选人与职位匹配度
            </p>
            <div class="bg-success/10 text-success px-3 py-1 rounded-full text-sm font-medium">
              匹配准确率提升至85%
            </div>
          </div>
        </div>

        <!-- 多重过滤机制 -->
        <div class="card group">
          <div class="text-center">
            <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6 group-hover:bg-primary/20 transition-colors duration-300">
              <span class="text-3xl">🔥</span>
            </div>
            <h3 class="text-xl font-semibold text-text-primary mb-4">多重过滤机制</h3>
            <p class="text-text-secondary mb-4">
              热词过滤 + AI语义分析双重保障
            </p>
            <div class="bg-success/10 text-success px-3 py-1 rounded-full text-sm font-medium">
              减少70%无效招呼
            </div>
          </div>
        </div>

        <!-- 实时智能反馈 -->
        <div class="card group">
          <div class="text-center">
            <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6 group-hover:bg-primary/20 transition-colors duration-300">
              <span class="text-3xl">⚡</span>
            </div>
            <h3 class="text-xl font-semibold text-text-primary mb-4">实时智能反馈</h3>
            <p class="text-text-secondary mb-4">
              显示AI分析过程和结果，透明化决策
            </p>
            <div class="bg-success/10 text-success px-3 py-1 rounded-full text-sm font-medium">
              1-3秒快速分析
            </div>
          </div>
        </div>

        <!-- 多平台兼容 -->
        <div class="card group">
          <div class="text-center">
            <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6 group-hover:bg-primary/20 transition-colors duration-300">
              <span class="text-3xl">🌐</span>
            </div>
            <h3 class="text-xl font-semibold text-text-primary mb-4">多平台兼容</h3>
            <p class="text-text-secondary mb-4">
              支持Boss直聘、拉勾、猎聘、智联等主流平台
            </p>
            <div class="bg-success/10 text-success px-3 py-1 rounded-full text-sm font-medium">
              一个插件解决所有需求
            </div>
          </div>
        </div>
      </div>

      <!-- Feature Details -->
      <div class="mt-20">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <!-- Left: Feature Image -->
          <div class="order-2 lg:order-1">
            <div class="bg-white rounded-3xl p-8 shadow-lg">
              <div class="bg-gray-100 rounded-2xl aspect-video flex items-center justify-center">
                <div class="text-center text-gray-500">
                <img src="/images/fenxi.png"></img>
                </div>
              </div>
            </div>
          </div>

          <!-- Right: Feature Description -->
          <div class="order-1 lg:order-2">
            <h3 class="text-2xl md:text-3xl font-bold text-text-primary mb-6">
              智能分析，精准匹配
            </h3>
            <div class="space-y-4">
              <div class="flex items-start">
                <div class="w-6 h-6 bg-primary rounded-full flex items-center justify-center mr-4 mt-1">
                  <svg class="w-3 h-3 text-white" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                  </svg>
                </div>
                <div>
                  <h4 class="font-semibold text-text-primary">深度语义理解</h4>
                  <p class="text-text-secondary">基于GPT-4o-mini的自然语言处理能力，深度理解JD和简历内容</p>
                </div>
              </div>
              
              <div class="flex items-start">
                <div class="w-6 h-6 bg-primary rounded-full flex items-center justify-center mr-4 mt-1">
                  <svg class="w-3 h-3 text-white" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                  </svg>
                </div>
                <div>
                  <h4 class="font-semibold text-text-primary">多维度评估</h4>
                  <p class="text-text-secondary">从技能匹配、经验相关性、发展潜力等多个维度综合评估</p>
                </div>
              </div>
              
              <div class="flex items-start">
                <div class="w-6 h-6 bg-primary rounded-full flex items-center justify-center mr-4 mt-1">
                  <svg class="w-3 h-3 text-white" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                  </svg>
                </div>
                <div>
                  <h4 class="font-semibold text-text-primary">实时优化</h4>
                  <p class="text-text-secondary">根据招聘反馈持续优化算法，匹配精度不断提升</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'FeaturesSection'
}
</script>