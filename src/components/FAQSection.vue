<template>
  <section id="faq" class="py-20 bg-background">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-text-primary mb-4">
          常见问题
        </h2>
        <p class="text-xl text-text-secondary">
          快速找到您关心的问题答案
        </p>
      </div>

      <!-- FAQ Items -->
      <div class="space-y-6">
        <!-- FAQ 1 -->
        <div class="card">
          <button 
            @click="toggleFAQ(0)"
            class="w-full text-left flex items-center justify-between p-6 focus:outline-none"
          >
            <h3 class="text-lg font-semibold text-text-primary pr-4">
              如何设置AI筛选条件？
            </h3>
            <svg 
              :class="{ 'rotate-180': openFAQ === 0 }"
              class="w-5 h-5 text-text-secondary transform transition-transform duration-300"
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <div 
            v-show="openFAQ === 0"
            class="px-6 pb-6 text-text-secondary"
          >
            <p class="mb-4">
              设置AI筛选条件非常简单：
            </p>
            <ol class="list-decimal list-inside space-y-2 mb-4">
              <li>点击插件图标，进入设置页面</li>
              <li>在"职位描述"区域输入详细的JD信息</li>
              <li>设置关键技能要求和经验年限</li>
              <li>选择匹配度阈值（推荐75%以上）</li>
              <li>保存设置，开始智能筛选</li>
            </ol>
            <p class="text-sm bg-blue-50 p-3 rounded-lg">
              💡 提示：JD描述越详细，AI分析越准确。建议包含具体技能要求、工作职责和任职资格。
            </p>
          </div>
        </div>

        <!-- FAQ 2 -->
        <div class="card">
          <button 
            @click="toggleFAQ(1)"
            class="w-full text-left flex items-center justify-between p-6 focus:outline-none"
          >
            <h3 class="text-lg font-semibold text-text-primary pr-4">
              支持哪些招聘网站？
            </h3>
            <svg 
              :class="{ 'rotate-180': openFAQ === 1 }"
              class="w-5 h-5 text-text-secondary transform transition-transform duration-300"
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <div 
            v-show="openFAQ === 1"
            class="px-6 pb-6 text-text-secondary"
          >
            <p class="mb-4">
              目前HR开聊王支持以下主流招聘平台：
            </p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
              <div class="flex items-center">
                <span class="w-2 h-2 bg-success rounded-full mr-3"></span>
                <span>Boss直聘 (zhipin.com)</span>
              </div>
              <div class="flex items-center">
                <span class="w-2 h-2 bg-success rounded-full mr-3"></span>
                <span>拉勾网 (lagou.com)</span>
              </div>
              <div class="flex items-center">
                <span class="w-2 h-2 bg-success rounded-full mr-3"></span>
                <span>智联招聘 (zhaopin.com)</span>
              </div>
              <div class="flex items-center">
                <span class="w-2 h-2 bg-success rounded-full mr-3"></span>
                <span>猎聘网 (liepin.com)</span>
              </div>
            </div>
            <p class="text-sm bg-green-50 p-3 rounded-lg">
              🚀 我们正在持续增加更多平台支持，包括前程无忧、脉脉等，敬请期待！
            </p>
          </div>
        </div>

        <!-- FAQ 3 -->
        <div class="card">
          <button 
            @click="toggleFAQ(2)"
            class="w-full text-left flex items-center justify-between p-6 focus:outline-none"
          >
            <h3 class="text-lg font-semibold text-text-primary pr-4">
              AI分析准确率如何？
            </h3>
            <svg 
              :class="{ 'rotate-180': openFAQ === 2 }"
              class="w-5 h-5 text-text-secondary transform transition-transform duration-300"
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <div 
            v-show="openFAQ === 2"
            class="px-6 pb-6 text-text-secondary"
          >
            <p class="mb-4">
              基于GPT-4o-mini模型，HR开聊王的分析准确率表现优异：
            </p>
            <div class="space-y-3 mb-4">
              <div class="flex justify-between items-center p-3 bg-green-50 rounded-lg">
                <span>整体匹配准确率</span>
                <span class="font-bold text-success">85%+</span>
              </div>
              <div class="flex justify-between items-center p-3 bg-blue-50 rounded-lg">
                <span>技能匹配识别</span>
                <span class="font-bold text-primary">90%+</span>
              </div>
              <div class="flex justify-between items-center p-3 bg-purple-50 rounded-lg">
                <span>经验年限判断</span>
                <span class="font-bold text-secondary">88%+</span>
              </div>
            </div>
            <p class="text-sm bg-yellow-50 p-3 rounded-lg">
              📊 数据来源：基于10万+真实招聘案例的测试结果，准确率会随着使用持续优化。
            </p>
          </div>
        </div>

        <!-- FAQ 4 -->
        <div class="card">
          <button 
            @click="toggleFAQ(3)"
            class="w-full text-left flex items-center justify-between p-6 focus:outline-none"
          >
            <h3 class="text-lg font-semibold text-text-primary pr-4">
              是否需要付费使用？
            </h3>
            <svg 
              :class="{ 'rotate-180': openFAQ === 3 }"
              class="w-5 h-5 text-text-secondary transform transition-transform duration-300"
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <div 
            v-show="openFAQ === 3"
            class="px-6 pb-6 text-text-secondary"
          >
            <p class="mb-4">
              HR开聊王提供灵活的使用方案：
            </p>
            <div class="space-y-4 mb-4">
              <div class="border-l-4 border-success pl-4">
                <h4 class="font-semibold text-success mb-2">免费版</h4>
                <ul class="text-sm space-y-1">
                  <li>• 每日50次AI分析</li>
                  <li>• 基础筛选功能</li>
                  <li>• 支持所有平台</li>
                </ul>
              </div>
              <div class="border-l-4 border-primary pl-4">
                <h4 class="font-semibold text-primary mb-2">专业版</h4>
                <ul class="text-sm space-y-1">
                  <li>• 无限次AI分析</li>
                  <li>• 高级筛选算法</li>
                  <li>• 批量处理功能</li>
                  <li>• 优先客服支持</li>
                </ul>
              </div>
            </div>
            <p class="text-sm bg-blue-50 p-3 rounded-lg">
              🎁 新用户注册即可获得7天专业版免费试用！
            </p>
          </div>
        </div>

        <!-- FAQ 5 -->
        <div class="card">
          <button 
            @click="toggleFAQ(4)"
            class="w-full text-left flex items-center justify-between p-6 focus:outline-none"
          >
            <h3 class="text-lg font-semibold text-text-primary pr-4">
              数据安全如何保障？
            </h3>
            <svg 
              :class="{ 'rotate-180': openFAQ === 4 }"
              class="w-5 h-5 text-text-secondary transform transition-transform duration-300"
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <div 
            v-show="openFAQ === 4"
            class="px-6 pb-6 text-text-secondary"
          >
            <p class="mb-4">
              我们非常重视用户数据安全，采用多重保护措施：
            </p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
              <div class="flex items-start">
                <span class="w-6 h-6 bg-green-100 rounded-full flex items-center justify-center mr-3 mt-1">
                  <svg class="w-3 h-3 text-success" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                  </svg>
                </span>
                <div>
                  <h4 class="font-semibold mb-1">本地处理</h4>
                  <p class="text-sm">敏感信息在本地处理，不上传服务器</p>
                </div>
              </div>
              <div class="flex items-start">
                <span class="w-6 h-6 bg-green-100 rounded-full flex items-center justify-center mr-3 mt-1">
                  <svg class="w-3 h-3 text-success" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                  </svg>
                </span>
                <div>
                  <h4 class="font-semibold mb-1">加密传输</h4>
                  <p class="text-sm">所有数据传输采用SSL加密</p>
                </div>
              </div>
              <div class="flex items-start">
                <span class="w-6 h-6 bg-green-100 rounded-full flex items-center justify-center mr-3 mt-1">
                  <svg class="w-3 h-3 text-success" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                  </svg>
                </span>
                <div>
                  <h4 class="font-semibold mb-1">权限控制</h4>
                  <p class="text-sm">严格的权限管理和访问控制</p>
                </div>
              </div>
              <div class="flex items-start">
                <span class="w-6 h-6 bg-green-100 rounded-full flex items-center justify-center mr-3 mt-1">
                  <svg class="w-3 h-3 text-success" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                  </svg>
                </span>
                <div>
                  <h4 class="font-semibold mb-1">合规认证</h4>
                  <p class="text-sm">符合GDPR等数据保护法规</p>
                </div>
              </div>
            </div>
            <p class="text-sm bg-green-50 p-3 rounded-lg">
              🔒 我们承诺永不出售用户数据，严格遵守隐私保护原则。
            </p>
          </div>
        </div>

        <!-- FAQ 6 -->
        <div class="card">
          <button 
            @click="toggleFAQ(5)"
            class="w-full text-left flex items-center justify-between p-6 focus:outline-none"
          >
            <h3 class="text-lg font-semibold text-text-primary pr-4">
              遇到问题如何获得帮助？
            </h3>
            <svg 
              :class="{ 'rotate-180': openFAQ === 5 }"
              class="w-5 h-5 text-text-secondary transform transition-transform duration-300"
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <div 
            v-show="openFAQ === 5"
            class="px-6 pb-6 text-text-secondary"
          >
            <p class="mb-4">
              我们提供多种支持渠道，确保您能及时获得帮助：
            </p>
            <div class="space-y-3 mb-4">
              <div class="flex items-center p-3 bg-blue-50 rounded-lg">
                <span class="text-2xl mr-3">📚</span>
                <div>
                  <h4 class="font-semibold">在线文档</h4>
                  <p class="text-sm">详细的使用教程和常见问题解答</p>
                </div>
              </div>
              <div class="flex items-center p-3 bg-green-50 rounded-lg">
                <span class="text-2xl mr-3">💬</span>
                <div>
                  <h4 class="font-semibold">在线客服</h4>
                  <p class="text-sm">工作日9:00-18:00实时在线支持</p>
                </div>
              </div>
              <div class="flex items-center p-3 bg-purple-50 rounded-lg">
                <span class="text-2xl mr-3">📧</span>
                <div>
                  <h4 class="font-semibold">邮件支持</h4>
                  <p class="text-sm">support@hrchatking.com，24小时内回复</p>
                </div>
              </div>
              <div class="flex items-center p-3 bg-orange-50 rounded-lg">
                <span class="text-2xl mr-3">👥</span>
                <div>
                  <h4 class="font-semibold">用户社群</h4>
                  <p class="text-sm">加入微信群，与其他用户交流经验</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Contact CTA -->
      <div class="mt-16 text-center">
        <div class="bg-white rounded-3xl p-8 shadow-lg">
          <h3 class="text-2xl font-bold text-text-primary mb-4">
            还有其他问题？
          </h3>
          <p class="text-text-secondary mb-6">
            我们的专业团队随时为您提供帮助
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-primary">
              联系客服
            </a>
            <a href="https://inbeidou.feishu.cn/wiki/Az8uwVlZiif7JikxlB3csf5on5e" target="_blank" class="btn-secondary">
              查看更多文档
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'FAQSection',
  setup() {
    const openFAQ = ref(null)
    
    const toggleFAQ = (index) => {
      openFAQ.value = openFAQ.value === index ? null : index
    }
    
    return {
      openFAQ,
      toggleFAQ
    }
  }
}
</script>