<template>
  <div class="result-container">
    <el-card class="box-card result-card" shadow="always">
      <template #header>
        <div class="card-header">
          <div class="header-left">
             <el-button @click="goBack" circle :icon="ArrowLeft" class="back-btn" />
             <span class="main-title">预测分析报告</span>
          </div>
          <el-tag :type="resultType" size="large" effect="dark" class="status-tag">
            {{ predictionLevel }}
          </el-tag>
        </div>
      </template>

      <div class="report-content">
        <!-- 核心评分区域 -->
        <div class="score-section">
          <el-progress 
            type="dashboard" 
            :percentage="riskScore" 
            :color="customColors"
            :width="180"
            :stroke-width="12"
          >
            <template #default="{ percentage }">
              <span class="percentage-value">{{ percentage }}</span>
              <span class="percentage-label">风险评分</span>
            </template>
          </el-progress>
          
          <div class="score-summary">
            <h3>{{ predictionTitle }}</h3>
            <p class="summary-text">{{ predictionDesc }}</p>
          </div>
        </div>

        <el-divider><el-icon><DataAnalysis /></el-icon> 详细指标分析</el-divider>

        <!-- 详细分析网格 -->
        <el-row :gutter="20" class="analysis-grid">
          <el-col :span="8" :xs="24">
            <el-card shadow="hover" class="analysis-item">
              <template #header>
                <div class="item-header"><el-icon><User /></el-icon> 个人体质因素</div>
              </template>
              <ul class="analysis-list">
                <li>
                  <span>年龄风险：</span>
                  <el-tag size="small" :type="formData.age > 35 ? 'danger' : 'success'">
                    {{ formData.age }}岁
                  </el-tag>
                </li>
                <li>
                  <span>生活习惯评分：</span>
                  <el-rate
                    v-model="lifestyleScore"
                    disabled
                    show-score
                    text-color="#ff9900"
                    score-template="{value}"
                  />
                </li>
                 <li>
                  <span>BMI/体质：</span>
                  <span class="text-gray">正常范围</span>
                </li>
              </ul>
            </el-card>
          </el-col>

          <el-col :span="8" :xs="24">
            <el-card shadow="hover" class="analysis-item">
              <template #header>
                <div class="item-header"><el-icon><FirstAidKit /></el-icon> 临床病史因素</div>
              </template>
               <ul class="analysis-list">
                <li>
                  <span>孕产史：</span>
                  <span class="text-bold">{{ formData.pregnancies }}孕 {{ formData.births }}产</span>
                </li>
                <li>
                  <span>流产史：</span>
                  <el-tag size="small" :type="formData.abortion_history === 0 ? 'warning' : 'success'">
                    {{ formData.abortion_history === 0 ? '有' : '无' }}
                  </el-tag>
                </li>
                <li>
                  <span>手术干预：</span>
                  <span v-if="formData.uterine_surgeries > 0 || formData.abdominal_surgery === 1" class="text-danger">
                    有相关手术史
                  </span>
                  <span v-else class="text-success">无明显手术史</span>
                </li>
              </ul>
            </el-card>
          </el-col>

          <el-col :span="8" :xs="24">
            <el-card shadow="hover" class="analysis-item">
              <template #header>
                <div class="item-header"><el-icon><TrendCharts /></el-icon> 激素与生化指标</div>
              </template>
               <ul class="analysis-list">
                <li>
                  <span>AMH水平(T0)：</span>
                  <span class="text-primary">{{ formData.t0_amh || '未录入' }}</span>
                </li>
                <li>
                  <span>FSH/LH比值：</span>
                  <span class="text-primary">{{ formData.t0_fsh_lh_ratio || '未录入' }}</span>
                </li>
                <li>
                  <span>激素综合评估：</span>
                  <span class="text-gray">需结合周期判断</span>
                </li>
              </ul>
            </el-card>
          </el-col>
        </el-row>

        <el-divider><el-icon><Notebook /></el-icon> 中医针灸调理建议</el-divider>

        <div class="suggestion-box">
          <el-descriptions :column="1" border>
            <el-descriptions-item label="辨证分析">
              根据您的舌脉及输入的体质特征，倾向于{{ tcmType }}。建议进一步面诊确认。
            </el-descriptions-item>
            <el-descriptions-item label="针灸方案">
              建议取穴：{{ acupuncturePoints }}。每周{{ treatmentFreq }}次，{{ treatmentDuration }}为一个疗程。
            </el-descriptions-item>
            <el-descriptions-item label="生活调摄">
              {{ lifestyleAdvice }}
            </el-descriptions-item>
          </el-descriptions>
        </div>

        <div class="action-area">
          <el-button type="primary" size="large" @click="printReport" :icon="Printer">打印/保存报告</el-button>
          <el-button size="large" @click="goBack">返回修改数据</el-button>
        </div>

      </div>
    </el-card>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { ArrowLeft, DataAnalysis, User, FirstAidKit, TrendCharts, Notebook, Printer } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'

const router = useRouter()
const route = useRoute()

// Mock data storage (in real app, use Pinia or pass via query/props securely)
// For now, we'll try to parse query params or use a global state if available.
// Since we don't have Pinia set up yet, we'll rely on route.query for demo purposes.
// Note: Passing large objects in query is not ideal for prod, but works for demo.
const formData = ref<any>({})
const riskScore = ref(0)

onMounted(() => {
  if (route.query.data) {
    try {
      formData.value = JSON.parse(route.query.data as string)
      calculateRisk()
    } catch (e) {
      console.error('Failed to parse data', e)
      ElMessage.error('数据加载失败')
    }
  }
})

const calculateRisk = () => {
  // Re-implement or reuse logic. ideally this should be shared.
  let score = 0
  if (formData.value.age > 35) score += 20
  if (formData.value.special_habits === 2) score += 15
  if (formData.value.exercise === 1) score += 10
  if (formData.value.abortion_history === 0) score += 15
  if (formData.value.uterine_surgeries > 0) score += 10 * formData.value.uterine_surgeries
  if (score > 100) score = 100
  riskScore.value = score
}

const predictionLevel = computed(() => {
  if (riskScore.value < 30) return '低风险'
  if (riskScore.value < 60) return '中等风险'
  return '高风险'
})

const predictionTitle = computed(() => {
  if (riskScore.value < 30) return '预后良好'
  if (riskScore.value < 60) return '需关注'
  return '建议加强干预'
})

const predictionDesc = computed(() => {
  if (riskScore.value < 30) return '您的各项指标总体良好，保持当前生活习惯，定期复查即可。'
  if (riskScore.value < 60) return '存在部分风险因素，建议调整作息，配合适当的中医调理。'
  return '多项指标显示存在一定风险，建议立即咨询专业医生制定系统的治疗方案。'
})

const resultType = computed(() => {
  if (riskScore.value < 30) return 'success'
  if (riskScore.value < 60) return 'warning'
  return 'danger'
})

const customColors = [
  { color: '#67C23A', percentage: 30 },
  { color: '#E6A23C', percentage: 60 },
  { color: '#F56C6C', percentage: 100 },
]

// Computed TCM logic based on form data
const tcmType = computed(() => {
  if (formData.value.diet_taste === 3) return '痰湿体质' // High fat
  if (formData.value.diet_taste === 4) return '湿热体质' // Spicy
  if (formData.value.sleep_duration < 6) return '阴虚火旺'
  return '气血两虚' // Default fallback
})

const acupuncturePoints = computed(() => {
  if (tcmType.value === '痰湿体质') return '丰隆、足三里、中脘'
  if (tcmType.value === '湿热体质') return '曲池、合谷、阴陵泉'
  if (tcmType.value === '阴虚火旺') return '三阴交、太溪、神门'
  return '关元、气海、足三里'
})

const treatmentFreq = computed(() => riskScore.value > 60 ? '3-4' : '2-3')
const treatmentDuration = computed(() => riskScore.value > 60 ? '3个月' : '1个月')

const lifestyleAdvice = computed(() => {
  let advice = '保持心情舒畅，避免熬夜。'
  if (formData.value.exercise === 1) advice += ' 建议增加适量运动，如慢跑或瑜伽。'
  if (formData.value.diet_taste === 1) advice += ' 减少甜食摄入，控制血糖。'
  return advice
})

const lifestyleScore = computed(() => {
  // Simple calc for display (5 stars max)
  let stars = 5
  if (formData.value.special_habits === 2) stars -= 1
  if (formData.value.exercise === 1) stars -= 1
  if (formData.value.sleep_duration < 6) stars -= 1
  if (formData.value.diet_taste > 1) stars -= 0.5
  return Math.max(0, stars)
})

const goBack = () => {
  router.push('/')
}

const printReport = () => {
  window.print()
}
</script>

<style scoped>
.result-container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.header-left {
  display: flex;
  align-items: center;
  gap: 15px;
}
.main-title {
  font-size: 1.4em;
  font-weight: 700;
  color: #303133;
}
.back-btn {
  font-size: 18px;
}
.score-section {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 40px;
  padding: 30px 0;
  background: linear-gradient(to bottom, #fdfdfd, #f5f7fa);
  border-radius: 8px;
  margin-bottom: 30px;
}
.percentage-value {
  display: block;
  font-size: 28px;
  font-weight: bold;
}
.percentage-label {
  display: block;
  font-size: 12px;
  color: #909399;
  margin-top: 5px;
}
.score-summary h3 {
  margin: 0 0 10px 0;
  font-size: 24px;
  color: #303133;
}
.summary-text {
  color: #606266;
  max-width: 400px;
  line-height: 1.6;
}
.analysis-grid {
  margin-bottom: 30px;
}
.analysis-item {
  height: 100%;
}
.item-header {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  color: #409EFF;
}
.analysis-list {
  list-style: none;
  padding: 0;
  margin: 0;
}
.analysis-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f0f2f5;
  font-size: 14px;
}
.analysis-list li:last-child {
  border-bottom: none;
}
.text-bold { font-weight: 600; }
.text-gray { color: #909399; }
.text-danger { color: #F56C6C; }
.text-success { color: #67C23A; }
.text-primary { color: #409EFF; }

.suggestion-box {
  background: #fdfdfd;
  padding: 10px;
  border-radius: 4px;
}

.action-area {
  margin-top: 40px;
  text-align: center;
  display: flex;
  justify-content: center;
  gap: 20px;
}

@media print {
  .action-area, .back-btn {
    display: none;
  }
  .box-card {
    box-shadow: none !important;
    border: none !important;
  }
}
</style>
