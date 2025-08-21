<template>
  <section class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-text-primary mb-4">
          用户真实反馈
        </h2>
        <p class="text-xl text-text-secondary max-w-3xl mx-auto">
          来自一线HR和招聘专家的使用体验分享
        </p>
      </div>

      <!-- Testimonials Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mb-16">
        <!-- Testimonial 1 -->
        <div class="card">
          <div class="flex items-center mb-4">
            <img src="/images/avatars/avatar-1.png" alt="李招聘经理" class="w-12 h-12 rounded-full mr-4">
            <div>
              <h4 class="font-semibold text-text-primary">李招聘经理</h4>
              <p class="text-sm text-text-secondary">某互联网公司</p>
            </div>
          </div>
          
          <div class="flex text-yellow-400 mb-4">
            <span>⭐⭐⭐⭐⭐</span>
          </div>
          
          <p class="text-text-secondary mb-4">
            "使用HR开聊王3个月，筛选效率提升了60%，匹配精度也大幅提高。现在每天能处理的候选人数量是之前的3倍，而且质量更好。"
          </p>
          
          <div class="bg-success/10 p-3 rounded-lg">
            <div class="text-sm text-success font-medium">
              📊 效果数据：筛选效率提升60%，日处理量增加3倍
            </div>
          </div>
        </div>

        <!-- Testimonial 2 -->
        <div class="card">
          <div class="flex items-center mb-4">
            <img src="/images/avatars/avatar-2.png" alt="王猎头顾问" class="w-12 h-12 rounded-full mr-4">
            <div>
              <h4 class="font-semibold text-text-primary">王猎头顾问</h4>
              <p class="text-sm text-text-secondary">资深猎头</p>
            </div>
          </div>
          
          <div class="flex text-yellow-400 mb-4">
            <span>⭐⭐⭐⭐⭐</span>
          </div>
          
          <p class="text-text-secondary mb-4">
            "AI分析真的很准确，能够识别出我之前可能忽略的优质候选人。现在开聊成功率从30%提升到了80%，客户满意度也大幅提高。"
          </p>
          
          <div class="bg-success/10 p-3 rounded-lg">
            <div class="text-sm text-success font-medium">
              📈 成功率：开聊成功率从30%提升至80%
            </div>
          </div>
        </div>

        <!-- Testimonial 3 -->
        <div class="card">
          <div class="flex items-center mb-4">
            <img src="/images/avatars/avatar-3.png" alt="张HR专员" class="w-12 h-12 rounded-full mr-4">
            <div>
              <h4 class="font-semibold text-text-primary">张HR专员</h4>
              <p class="text-sm text-text-secondary">制造业公司</p>
            </div>
          </div>
          
          <div class="flex text-yellow-400 mb-4">
            <span>⭐⭐⭐⭐⭐</span>
          </div>
          
          <p class="text-text-secondary mb-4">
            "作为新手HR，这个工具帮助我快速上手。AI的分析结果很详细，让我学到了很多筛选技巧。现在工作效率比老员工还高！"
          </p>
          
          <div class="bg-success/10 p-3 rounded-lg">
            <div class="text-sm text-success font-medium">
              🚀 新手友好：快速提升专业技能
            </div>
          </div>
        </div>
      </div>

      <!-- Success Stories -->
      <div class="bg-gradient-to-r from-primary/5 to-secondary/5 rounded-3xl p-8">
        <div class="text-center mb-12">
          <h3 class="text-2xl md:text-3xl font-bold text-text-primary mb-4">
            成功案例
          </h3>
          <p class="text-text-secondary">
            真实数据展示HR开聊王的实际效果
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
          <!-- Case Study 1 -->
          <div class="bg-white rounded-2xl p-6">
            <div class="flex items-center mb-4">
              <div class="w-16 h-16 bg-blue-100 rounded-xl flex items-center justify-center mr-4">
                <span class="text-2xl">🏢</span>
              </div>
              <div>
                <h4 class="text-lg font-bold text-text-primary">某科技公司</h4>
                <p class="text-text-secondary">技术人才招聘</p>
              </div>
            </div>
            
            <div class="space-y-3">
              <div class="flex justify-between items-center">
                <span class="text-text-secondary">招聘周期</span>
                <span class="font-semibold text-success">缩短40%</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-text-secondary">面试通过率</span>
                <span class="font-semibold text-success">提升至75%</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-text-secondary">招聘成本</span>
                <span class="font-semibold text-success">降低50%</span>
              </div>
            </div>
            
            <div class="mt-4 p-3 bg-blue-50 rounded-lg">
              <p class="text-sm text-text-secondary">
                "3个月内成功招聘50+技术人才，AI筛选准确率达到90%"
              </p>
            </div>
          </div>

          <!-- Case Study 2 -->
          <div class="bg-white rounded-2xl p-6">
            <div class="flex items-center mb-4">
              <div class="w-16 h-16 bg-green-100 rounded-xl flex items-center justify-center mr-4">
                <span class="text-2xl">🏭</span>
              </div>
              <div>
                <h4 class="text-lg font-bold text-text-primary">某制造企业</h4>
                <p class="text-text-secondary">批量招聘项目</p>
              </div>
            </div>
            
            <div class="space-y-3">
              <div class="flex justify-between items-center">
                <span class="text-text-secondary">处理简历数</span>
                <span class="font-semibold text-success">5000+份</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-text-secondary">筛选时间</span>
                <span class="font-semibold text-success">节省80%</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-text-secondary">入职率</span>
                <span class="font-semibold text-success">提升至85%</span>
              </div>
            </div>
            
            <div class="mt-4 p-3 bg-green-50 rounded-lg">
              <p class="text-sm text-text-secondary">
                "大规模招聘项目中，AI帮助快速筛选出优质候选人"
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- Statistics -->
      <div class="mt-16 grid grid-cols-2 md:grid-cols-4 gap-8">
        <div class="text-center">
          <div class="text-3xl md:text-4xl font-bold text-primary mb-2">10,000+</div>
          <div class="text-text-secondary">活跃用户</div>
        </div>
        <div class="text-center">
          <div class="text-3xl md:text-4xl font-bold text-primary mb-2">500万+</div>
          <div class="text-text-secondary">简历分析</div>
        </div>
        <div class="text-center">
          <div class="text-3xl md:text-4xl font-bold text-primary mb-2">85%</div>
          <div class="text-text-secondary">用户满意度</div>
        </div>
        <div class="text-center">
          <div class="text-3xl md:text-4xl font-bold text-primary mb-2">4.8分</div>
          <div class="text-text-secondary">Chrome商店评分</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'TestimonialsSection'
}
</script>