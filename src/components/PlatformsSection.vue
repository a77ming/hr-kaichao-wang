<template>
  <section id="platforms" class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-text-primary mb-4">
          支持平台
        </h2>
        <p class="text-xl text-text-secondary max-w-3xl mx-auto">
          全面兼容主流招聘网站，一个插件解决所有需求
        </p>
      </div>

      <!-- Platform Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-16">
        <!-- Boss直聘 -->
        <div class="card group text-center">
          <div class="w-20 h-20 mx-auto mb-6 group-hover:scale-105 transition-transform duration-300 overflow-hidden rounded-2xl">
            <img src="/images/platforms/boss.png" alt="Boss直聘" class="w-full h-full object-cover">
          </div>
          <h3 class="text-xl font-semibold text-text-primary mb-2">Boss直聘</h3>
          <p class="text-text-secondary mb-4">zhipin.com</p>
          <div class="flex items-center justify-center">
            <span class="bg-success/10 text-success px-3 py-1 rounded-full text-sm font-medium">
              ✓ 完全支持
            </span>
          </div>
        </div>

        <!-- 拉勾网 -->
        <div class="card group text-center">
          <div class="w-20 h-20 mx-auto mb-6 group-hover:scale-105 transition-transform duration-300 overflow-hidden rounded-2xl">
            <img src="/images/platforms/lagou.png" alt="拉勾网" class="w-full h-full object-cover">
          </div>
          <h3 class="text-xl font-semibold text-text-primary mb-2">拉勾网</h3>
          <p class="text-text-secondary mb-4">lagou.com</p>
          <div class="flex items-center justify-center">
            <span class="bg-success/10 text-success px-3 py-1 rounded-full text-sm font-medium">
              ✓ 完全支持
            </span>
          </div>
        </div>

        <!-- 智联招聘 -->
        <div class="card group text-center">
          <div class="w-20 h-20 mx-auto mb-6 group-hover:scale-105 transition-transform duration-300 overflow-hidden rounded-2xl">
            <img src="/images/platforms/zhilian.png" alt="智联招聘" class="w-full h-full object-cover">
          </div>
          <h3 class="text-xl font-semibold text-text-primary mb-2">智联招聘</h3>
          <p class="text-text-secondary mb-4">zhaopin.com</p>
          <div class="flex items-center justify-center">
            <span class="bg-success/10 text-success px-3 py-1 rounded-full text-sm font-medium">
              ✓ 完全支持
            </span>
          </div>
        </div>

        <!-- 猎聘网 -->
        <div class="card group text-center">
          <div class="w-20 h-20 mx-auto mb-6 group-hover:scale-105 transition-transform duration-300 overflow-hidden rounded-2xl">
            <img src="/images/platforms/liepin.png" alt="猎聘网" class="w-full h-full object-cover">
          </div>
          <h3 class="text-xl font-semibold text-text-primary mb-2">猎聘网</h3>
          <p class="text-text-secondary mb-4">liepin.com</p>
          <div class="flex items-center justify-center">
            <span class="bg-success/10 text-success px-3 py-1 rounded-full text-sm font-medium">
              ✓ 完全支持
            </span>
          </div>
        </div>
      </div>

      <!-- Platform Features -->
      <div class="bg-background rounded-3xl p-8 mb-16">
        <div class="text-center mb-8">
          <h3 class="text-2xl md:text-3xl font-bold text-text-primary mb-4">
            平台特性支持
          </h3>
          <p class="text-text-secondary">
            针对不同平台的特殊功能进行深度优化
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <!-- 简历解析 -->
          <div class="bg-white rounded-2xl p-6">
            <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center mb-4">
              <span class="text-2xl">📄</span>
            </div>
            <h4 class="text-lg font-bold text-text-primary mb-2">智能简历解析</h4>
            <p class="text-text-secondary mb-4">
              自动识别不同平台的简历格式，提取关键信息
            </p>
            <ul class="text-sm text-text-secondary space-y-1">
              <li>• 工作经验提取</li>
              <li>• 技能标签识别</li>
              <li>• 教育背景分析</li>
            </ul>
          </div>

          <!-- 职位匹配 -->
          <div class="bg-white rounded-2xl p-6">
            <div class="w-12 h-12 bg-green-100 rounded-xl flex items-center justify-center mb-4">
              <span class="text-2xl">🎯</span>
            </div>
            <h4 class="text-lg font-bold text-text-primary mb-2">精准职位匹配</h4>
            <p class="text-text-secondary mb-4">
              基于平台特性进行个性化匹配算法优化
            </p>
            <ul class="text-sm text-text-secondary space-y-1">
              <li>• 薪资范围匹配</li>
              <li>• 地理位置考虑</li>
              <li>• 行业经验权重</li>
            </ul>
          </div>

          <!-- 沟通优化 -->
          <div class="bg-white rounded-2xl p-6">
            <div class="w-12 h-12 bg-purple-100 rounded-xl flex items-center justify-center mb-4">
              <span class="text-2xl">💬</span>
            </div>
            <h4 class="text-lg font-bold text-text-primary mb-2">沟通内容优化</h4>
            <p class="text-text-secondary mb-4">
              根据平台文化和用户习惯优化沟通策略
            </p>
            <ul class="text-sm text-text-secondary space-y-1">
              <li>• 平台语言风格</li>
              <li>• 最佳沟通时机</li>
              <li>• 个性化开场白</li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Coming Soon Platforms -->
      <div class="text-center mb-12">
        <h3 class="text-2xl font-bold text-text-primary mb-8">
          即将支持的平台
        </h3>
        
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
          <div class="card text-center opacity-60">
            <div class="w-16 h-16 bg-gray-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-2xl">📱</span>
            </div>
            <h4 class="font-semibold text-text-primary mb-2">前程无忧</h4>
            <span class="bg-gray-100 text-gray-600 px-3 py-1 rounded-full text-sm">
              开发中
            </span>
          </div>

          <div class="card text-center opacity-60">
            <div class="w-16 h-16 bg-gray-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-2xl">🌟</span>
            </div>
            <h4 class="font-semibold text-text-primary mb-2">脉脉</h4>
            <span class="bg-gray-100 text-gray-600 px-3 py-1 rounded-full text-sm">
              规划中
            </span>
          </div>

          <div class="card text-center opacity-60">
            <div class="w-16 h-16 bg-gray-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-2xl">💼</span>
            </div>
            <h4 class="font-semibold text-text-primary mb-2">LinkedIn</h4>
            <span class="bg-gray-100 text-gray-600 px-3 py-1 rounded-full text-sm">
              规划中
            </span>
          </div>

          <div class="card text-center opacity-60">
            <div class="w-16 h-16 bg-gray-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-2xl">🔧</span>
            </div>
            <h4 class="font-semibold text-text-primary mb-2">更多平台</h4>
            <span class="bg-gray-100 text-gray-600 px-3 py-1 rounded-full text-sm">
              持续更新
            </span>
          </div>
        </div>
      </div>

      <!-- Platform Statistics -->
      <div class="bg-gradient-to-r from-primary/5 to-secondary/5 rounded-3xl p-8">
        <div class="text-center mb-8">
          <h3 class="text-2xl font-bold text-text-primary mb-4">
            平台使用统计
          </h3>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-3xl font-bold text-primary mb-2">4+</div>
            <div class="text-text-secondary">支持平台数</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-primary mb-2">99.9%</div>
            <div class="text-text-secondary">兼容性</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-primary mb-2">500万+</div>
            <div class="text-text-secondary">处理简历数</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-primary mb-2">24/7</div>
            <div class="text-text-secondary">全天候支持</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'PlatformsSection'
}
</script>