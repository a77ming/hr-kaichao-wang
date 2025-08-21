<template>
  <section id="comparison" class="py-20 bg-background">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-text-primary mb-4">
          效果对比
        </h2>
        <p class="text-xl text-text-secondary max-w-3xl mx-auto">
          数据说话，看看AI如何革命性提升招聘效率
        </p>
      </div>

      <!-- Comparison Cards -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-16">
        <!-- Traditional Method -->
        <div class="bg-white rounded-3xl p-8 shadow-lg border-2 border-gray-100">
          <div class="text-center mb-8">
            <div class="w-16 h-16 bg-gray-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-3xl">👤</span>
            </div>
            <h3 class="text-2xl font-bold text-text-primary mb-2">传统人工筛选</h3>
            <p class="text-text-secondary">依赖经验判断，效率有限</p>
          </div>

          <div class="space-y-6">
            <div class="flex items-center justify-between p-4 bg-red-50 rounded-xl">
              <div class="flex items-center">
                <div class="w-3 h-3 bg-red-400 rounded-full mr-3"></div>
                <span class="text-text-primary">筛选准确率</span>
              </div>
              <span class="font-bold text-red-600">60%</span>
            </div>

            <div class="flex items-center justify-between p-4 bg-red-50 rounded-xl">
              <div class="flex items-center">
                <div class="w-3 h-3 bg-red-400 rounded-full mr-3"></div>
                <span class="text-text-primary">时间效率</span>
              </div>
              <span class="font-bold text-red-600">基准</span>
            </div>

            <div class="flex items-center justify-between p-4 bg-red-50 rounded-xl">
              <div class="flex items-center">
                <div class="w-3 h-3 bg-red-400 rounded-full mr-3"></div>
                <span class="text-text-primary">无效招呼</span>
              </div>
              <span class="font-bold text-red-600">基准</span>
            </div>

            <div class="flex items-center justify-between p-4 bg-red-50 rounded-xl">
              <div class="flex items-center">
                <div class="w-3 h-3 bg-red-400 rounded-full mr-3"></div>
                <span class="text-text-primary">分析速度</span>
              </div>
              <span class="font-bold text-red-600">人工判断</span>
            </div>
          </div>

          <div class="mt-8 p-4 bg-gray-50 rounded-xl">
            <h4 class="font-semibold text-text-primary mb-2">主要问题：</h4>
            <ul class="text-sm text-text-secondary space-y-1">
              <li>• 依赖个人经验，标准不统一</li>
              <li>• 处理速度慢，效率低下</li>
              <li>• 容易疲劳，判断质量下降</li>
              <li>• 无法处理大量候选人</li>
            </ul>
          </div>
        </div>

        <!-- AI Method -->
        <div class="bg-white rounded-3xl p-8 shadow-lg border-2 border-primary/20 relative overflow-hidden">
          <!-- Highlight Badge -->
          <div class="absolute top-4 right-4 bg-primary text-white px-3 py-1 rounded-full text-sm font-medium">
            推荐
          </div>

          <div class="text-center mb-8">
            <div class="w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <span class="text-3xl">🤖</span>
            </div>
            <h3 class="text-2xl font-bold text-text-primary mb-2">AI智能筛选</h3>
            <p class="text-text-secondary">数据驱动，精准高效</p>
          </div>

          <div class="space-y-6">
            <div class="flex items-center justify-between p-4 bg-green-50 rounded-xl">
              <div class="flex items-center">
                <div class="w-3 h-3 bg-success rounded-full mr-3"></div>
                <span class="text-text-primary">筛选准确率</span>
              </div>
              <div class="flex items-center">
                <span class="font-bold text-success mr-2">85%</span>
                <span class="text-xs bg-success/20 text-success px-2 py-1 rounded-full">↑25%</span>
              </div>
            </div>

            <div class="flex items-center justify-between p-4 bg-green-50 rounded-xl">
              <div class="flex items-center">
                <div class="w-3 h-3 bg-success rounded-full mr-3"></div>
                <span class="text-text-primary">时间效率</span>
              </div>
              <div class="flex items-center">
                <span class="font-bold text-success mr-2">节省50%</span>
                <span class="text-xs bg-success/20 text-success px-2 py-1 rounded-full">↑50%</span>
              </div>
            </div>

            <div class="flex items-center justify-between p-4 bg-green-50 rounded-xl">
              <div class="flex items-center">
                <div class="w-3 h-3 bg-success rounded-full mr-3"></div>
                <span class="text-text-primary">无效招呼</span>
              </div>
              <div class="flex items-center">
                <span class="font-bold text-success mr-2">减少70%</span>
                <span class="text-xs bg-success/20 text-success px-2 py-1 rounded-full">↓70%</span>
              </div>
            </div>

            <div class="flex items-center justify-between p-4 bg-green-50 rounded-xl">
              <div class="flex items-center">
                <div class="w-3 h-3 bg-success rounded-full mr-3"></div>
                <span class="text-text-primary">分析速度</span>
              </div>
              <div class="flex items-center">
                <span class="font-bold text-success mr-2">1-3秒</span>
                <span class="text-xs bg-success/20 text-success px-2 py-1 rounded-full">极速</span>
              </div>
            </div>
          </div>

          <div class="mt-8 p-4 bg-primary/5 rounded-xl">
            <h4 class="font-semibold text-text-primary mb-2">核心优势：</h4>
            <ul class="text-sm text-text-secondary space-y-1">
              <li>• 标准化分析，结果一致可靠</li>
              <li>• 批量处理，效率大幅提升</li>
              <li>• 24/7不间断工作</li>
              <li>• 持续学习优化算法</li>
            </ul>
          </div>
        </div>
      </div>

      <!-- ROI Calculator -->
      <div class="bg-white rounded-3xl p-8 shadow-lg">
        <div class="text-center mb-8">
          <h3 class="text-2xl md:text-3xl font-bold text-text-primary mb-4">
            投资回报计算
          </h3>
          <p class="text-text-secondary">
            看看HR开聊王能为你节省多少时间和成本
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <!-- Time Savings -->
          <div class="text-center p-6 bg-blue-50 rounded-2xl">
            <div class="text-4xl mb-4">⏰</div>
            <h4 class="text-xl font-bold text-text-primary mb-2">时间节省</h4>
            <div class="text-3xl font-bold text-primary mb-2">50%</div>
            <p class="text-text-secondary text-sm">
              每天节省4小时筛选时间
            </p>
          </div>

          <!-- Cost Reduction -->
          <div class="text-center p-6 bg-green-50 rounded-2xl">
            <div class="text-4xl mb-4">💰</div>
            <h4 class="text-xl font-bold text-text-primary mb-2">成本降低</h4>
            <div class="text-3xl font-bold text-success mb-2">70%</div>
            <p class="text-text-secondary text-sm">
              减少无效沟通成本
            </p>
          </div>

          <!-- Efficiency Boost -->
          <div class="text-center p-6 bg-purple-50 rounded-2xl">
            <div class="text-4xl mb-4">📈</div>
            <h4 class="text-xl font-bold text-text-primary mb-2">效率提升</h4>
            <div class="text-3xl font-bold text-secondary mb-2">3x</div>
            <p class="text-text-secondary text-sm">
              招聘效率提升3倍
            </p>
          </div>
        </div>

        <!-- Monthly Savings -->
        <div class="mt-12 p-6 bg-gradient-to-r from-primary/10 to-secondary/10 rounded-2xl">
          <div class="text-center">
            <h4 class="text-xl font-bold text-text-primary mb-4">
              月度效益预估
            </h4>
            <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
              <div>
                <div class="text-2xl font-bold text-primary">160小时</div>
                <div class="text-sm text-text-secondary">节省筛选时间</div>
              </div>
              <div>
                <div class="text-2xl font-bold text-primary">300+</div>
                <div class="text-sm text-text-secondary">精准匹配候选人</div>
              </div>
              <div>
                <div class="text-2xl font-bold text-primary">85%</div>
                <div class="text-sm text-text-secondary">沟通成功率</div>
              </div>
              <div>
                <div class="text-2xl font-bold text-primary">¥50,000</div>
                <div class="text-sm text-text-secondary">节省人力成本</div>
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
  name: 'ComparisonSection'
}
</script>