<template>
  <section id="workflow" class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-text-primary mb-4">
          简单四步，开启智能招聘
        </h2>
        <p class="text-xl text-text-secondary max-w-3xl mx-auto">
          从安装到使用，只需几分钟即可体验AI驱动的精准招聘
        </p>
      </div>

      <!-- Workflow Steps -->
      <div class="relative">
        <!-- Connection Line -->
        <div class="hidden lg:block absolute top-1/2 left-0 right-0 h-0.5 bg-gradient-to-r from-primary/20 via-primary to-primary/20 transform -translate-y-1/2"></div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <!-- Step 1: 安装插件 -->
          <div class="relative">
            <div class="card text-center group">
              <!-- Step Number -->
              <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 w-8 h-8 bg-primary text-white rounded-full flex items-center justify-center font-bold text-sm z-10">
                1
              </div>
              
              <!-- Icon -->
              <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6 mt-4 group-hover:bg-primary/20 transition-colors duration-300">
                <span class="text-3xl">📥</span>
              </div>
              
              <!-- Content -->
              <h3 class="text-xl font-semibold text-text-primary mb-4">安装插件</h3>
              <p class="text-text-secondary mb-4">
                一键安装到Chrome浏览器，无需复杂配置
              </p>
              <div class="text-sm text-primary font-medium">
                ⏱️ 仅需30秒
              </div>
            </div>
          </div>

          <!-- Step 2: 设置JD -->
          <div class="relative">
            <div class="card text-center group">
              <!-- Step Number -->
              <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 w-8 h-8 bg-primary text-white rounded-full flex items-center justify-center font-bold text-sm z-10">
                2
              </div>
              
              <!-- Icon -->
              <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6 mt-4 group-hover:bg-primary/20 transition-colors duration-300">
                <span class="text-3xl">📝</span>
              </div>
              
              <!-- Content -->
              <h3 class="text-xl font-semibold text-text-primary mb-4">设置JD</h3>
              <p class="text-text-secondary mb-4">
                输入详细职位描述，让AI了解你的招聘需求
              </p>
              <div class="text-sm text-primary font-medium">
                📋 支持批量导入
              </div>
            </div>
          </div>

          <!-- Step 3: 启动AI -->
          <div class="relative">
            <div class="card text-center group">
              <!-- Step Number -->
              <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 w-8 h-8 bg-primary text-white rounded-full flex items-center justify-center font-bold text-sm z-10">
                3
              </div>
              
              <!-- Icon -->
              <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6 mt-4 group-hover:bg-primary/20 transition-colors duration-300">
                <span class="text-3xl">🚀</span>
              </div>
              
              <!-- Content -->
              <h3 class="text-xl font-semibold text-text-primary mb-4">启动AI</h3>
              <p class="text-text-secondary mb-4">
                开启智能筛选模式，AI开始分析候选人
              </p>
              <div class="text-sm text-primary font-medium">
                🧠 实时智能分析
              </div>
            </div>
          </div>

          <!-- Step 4: 自动开聊 -->
          <div class="relative">
            <div class="card text-center group">
              <!-- Step Number -->
              <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 w-8 h-8 bg-primary text-white rounded-full flex items-center justify-center font-bold text-sm z-10">
                4
              </div>
              
              <!-- Icon -->
              <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-6 mt-4 group-hover:bg-primary/20 transition-colors duration-300">
                <span class="text-3xl">💬</span>
              </div>
              
              <!-- Content -->
              <h3 class="text-xl font-semibold text-text-primary mb-4">自动开聊</h3>
              <p class="text-text-secondary mb-4">
                AI分析后精准发送招呼，提升沟通成功率
              </p>
              <div class="text-sm text-primary font-medium">
                🎯 精准匹配开聊
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Demo Video Section -->
      <div class="mt-20">
        <div class="text-center mb-12">
          <h3 class="text-2xl md:text-3xl font-bold text-text-primary mb-4">
            观看操作演示
          </h3>
          <p class="text-text-secondary">
            2分钟了解完整使用流程
          </p>
        </div>

        <div class="max-w-4xl mx-auto">
          <div class="relative bg-white rounded-3xl p-8 shadow-lg">
            <div class="bg-gray-100 rounded-2xl aspect-video flex items-center justify-center relative overflow-hidden">
              <!-- Video Placeholder -->
              <div class="text-center text-gray-500">
              </div>
              <video class="w-full h-full object-cover" autoplay muted loop controls>
                  <source src="/video/video.mov" type="video/mp4">
              </video>
            </div>
          </div>
        </div>
      </div>

      <!-- Quick Stats -->
      <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
        <div class="text-center">
          <div class="text-3xl md:text-4xl font-bold text-primary mb-2">30秒</div>
          <div class="text-text-secondary">完成安装配置</div>
        </div>
        <div class="text-center">
          <div class="text-3xl md:text-4xl font-bold text-primary mb-2">1-3秒</div>
          <div class="text-text-secondary">AI分析速度</div>
        </div>
        <div class="text-center">
          <div class="text-3xl md:text-4xl font-bold text-primary mb-2">85%</div>
          <div class="text-text-secondary">匹配准确率</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'WorkflowSection'
}
</script>