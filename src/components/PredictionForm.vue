<template>
  <div class="prediction-container">
    <el-card class="box-card" shadow="hover">
      <template #header>
        <div class="card-header">
          <div class="title-with-icon">
            <el-icon :size="24" class="header-icon"><Monitor /></el-icon>
            <span class="main-title">中医针灸女性不孕预测系统</span>
          </div>
          <el-tag type="info" effect="plain">智能辅助诊断</el-tag>
        </div>
      </template>
      
      <el-form 
        :model="form" 
        label-width="120px" 
        label-position="top" 
        size="default"
        class="main-form"
      >
        
        <el-tabs v-model="activeTab" type="border-card" class="custom-tabs">
          <!-- Tab 1: 基本信息与生活习惯 -->
          <el-tab-pane name="basic">
            <template #label>
              <span class="custom-tab-label">
                <el-icon><User /></el-icon>
                <span>基本信息与习惯</span>
              </span>
            </template>
            
            <div class="section-container">
              <div class="section-title"><el-icon><Postcard /></el-icon> 基本信息</div>
              <el-row :gutter="24">
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="编号">
                    <el-input v-model="form.id" placeholder="请输入编号" />
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="年龄">
                    <el-input-number v-model="form.age" :min="18" :max="60" style="width: 100%" />
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="病程（月）">
                    <el-input-number v-model="form.disease_duration" :min="0" style="width: 100%" />
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="分组">
                    <el-input v-model="form.group" placeholder="请输入分组" />
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="分中心">
                    <el-input v-model="form.sub_center" placeholder="请输入分中心" />
                  </el-form-item>
                </el-col>
              </el-row>

              <el-divider border-style="dashed" />

              <div class="section-title"><el-icon><Sunny /></el-icon> 生活习惯</div>
              <el-row :gutter="24">
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="使用香水">
                    <el-select v-model="form.perfume" placeholder="请选择" style="width: 100%">
                      <el-option label="1 - 从不" :value="1" />
                      <el-option label="2 - 偶尔" :value="2" />
                      <el-option label="3 - <3次/月" :value="3" />
                      <el-option label="4 - ≥3次/月" :value="4" />
                    </el-select>
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="烫发或染发">
                    <el-select v-model="form.hair_dye" placeholder="请选择" style="width: 100%">
                      <el-option label="1 - 从不" :value="1" />
                      <el-option label="2 - 偶尔" :value="2" />
                      <el-option label="3 - <1次/月" :value="3" />
                      <el-option label="4 - ≥1次/月" :value="4" />
                    </el-select>
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="运动情况">
                    <el-select v-model="form.exercise" placeholder="请选择" style="width: 100%">
                      <el-option label="1 - 几乎不运动" :value="1" />
                      <el-option label="2 - 1-2次/月" :value="2" />
                      <el-option label="3 - 1-2次/周" :value="3" />
                      <el-option label="4 - ≥3次/周" :value="4" />
                    </el-select>
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="特殊嗜好">
                    <el-select v-model="form.special_habits" placeholder="请选择" style="width: 100%">
                      <el-option label="0 - 无" :value="0" />
                      <el-option label="1 - 是" :value="1" />
                      <el-option label="2 - 吸烟" :value="2" />
                    </el-select>
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="饮食口味">
                    <el-select v-model="form.diet_taste" placeholder="请选择" style="width: 100%">
                      <el-option label="1 - 甜食" :value="1" />
                      <el-option label="2 - 高盐" :value="2" />
                      <el-option label="3 - 高脂肪饮食" :value="3" />
                      <el-option label="4 - 辛辣饮食" :value="4" />
                      <el-option label="5 - 其他" :value="5" />
                    </el-select>
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="入睡时间">
                    <el-time-picker v-model="form.sleep_time" format="HH:mm" placeholder="选择时间" style="width: 100%" />
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="6">
                  <el-form-item label="睡眠时长(小时)">
                    <el-input-number v-model="form.sleep_duration" :min="0" :step="0.5" style="width: 100%" />
                  </el-form-item>
                </el-col>
              </el-row>
            </div>
          </el-tab-pane>

          <!-- Tab 2: 孕产史与手术史 -->
          <el-tab-pane name="history">
            <template #label>
              <span class="custom-tab-label">
                <el-icon><FirstAidKit /></el-icon>
                <span>孕产与手术史</span>
              </span>
            </template>
            <div class="section-container">
              <div class="section-title"><el-icon><Calendar /></el-icon> 孕产史</div>
              <el-row :gutter="24">
                <el-col :xs="24" :sm="8">
                  <el-form-item label="孕次">
                    <el-input-number v-model="form.pregnancies" :min="0" style="width: 100%" />
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="8">
                  <el-form-item label="产次">
                    <el-input-number v-model="form.births" :min="0" style="width: 100%" />
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="8">
                  <el-form-item label="流产情况">
                     <el-radio-group v-model="form.abortion_history" class="full-width-radio">
                      <el-radio-button :label="1">1 - 没有流产</el-radio-button>
                      <el-radio-button :label="0">0 - 有流产</el-radio-button>
                    </el-radio-group>
                  </el-form-item>
                </el-col>
              </el-row>

              <el-divider border-style="dashed" />

              <div class="section-title"><el-icon><Scissor /></el-icon> 手术史</div>
              <el-row :gutter="24">
                <el-col :xs="24" :sm="12">
                  <el-form-item label="宫腔手术次数">
                    <el-input-number v-model="form.uterine_surgeries" :min="0" style="width: 100%" />
                  </el-form-item>
                </el-col>
                <el-col :xs="24" :sm="12">
                  <el-form-item label="腹腔手术史">
                    <el-radio-group v-model="form.abdominal_surgery" class="full-width-radio">
                      <el-radio-button :label="1">1 - 有</el-radio-button>
                      <el-radio-button :label="2">2 - 没有</el-radio-button>
                    </el-radio-group>
                  </el-form-item>
                </el-col>
              </el-row>
            </div>
          </el-tab-pane>

          <!-- Tab 3: T0 阶段检查 (基线) -->
          <el-tab-pane name="t0">
            <template #label>
              <span class="custom-tab-label">
                <el-icon><Timer /></el-icon>
                <span>T0 阶段检查</span>
              </span>
            </template>
            <div class="section-container">
              <div class="section-title"><el-icon><Odometer /></el-icon> 血常规 T0</div>
              <el-row :gutter="16">
                <el-col :span="6"><el-form-item label="白细胞"><el-input-number v-model="form.t0_wbc" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="红细胞"><el-input-number v-model="form.t0_rbc" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="血小板"><el-input-number v-model="form.t0_plt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="血红蛋白"><el-input-number v-model="form.t0_hb" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>

              <div class="section-title"><el-icon><Odometer /></el-icon> 凝血常规 T0</div>
              <el-row :gutter="16">
                <el-col :span="6"><el-form-item label="PT"><el-input-number v-model="form.t0_pt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="APTT"><el-input-number v-model="form.t0_aptt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="TT"><el-input-number v-model="form.t0_tt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="FIB"><el-input-number v-model="form.t0_fib" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>

              <div class="section-title"><el-icon><Odometer /></el-icon> 肝肾功能 T0</div>
              <el-row :gutter="16">
                <el-col :span="6"><el-form-item label="ALT"><el-input-number v-model="form.t0_alt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="AST"><el-input-number v-model="form.t0_ast" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="UREA"><el-input-number v-model="form.t0_urea" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="CREA"><el-input-number v-model="form.t0_crea" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>

              <el-divider border-style="dashed" />
              <div class="section-title"><el-icon><TrendCharts /></el-icon> 激素与评分 T0</div>
              <el-row :gutter="16">
                <el-col :span="4"><el-form-item label="AMH"><el-input-number v-model="form.t0_amh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="AFC"><el-input-number v-model="form.t0_afc" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="FSH"><el-input-number v-model="form.t0_fsh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="LH"><el-input-number v-model="form.t0_lh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="E2"><el-input-number v-model="form.t0_e2" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="FSH/LH"><el-input-number v-model="form.t0_fsh_lh_ratio" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>
              <el-row :gutter="16">
                <el-col :span="4"><el-form-item label="血管"><el-input-number v-model="form.t0_vascular" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="心理"><el-input-number v-model="form.t0_psych" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="生理"><el-input-number v-model="form.t0_physio" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="性生活"><el-input-number v-model="form.t0_sexual" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="SAS"><el-input-number v-model="form.t0_sas" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="SDS"><el-input-number v-model="form.t0_sds" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>
            </div>
          </el-tab-pane>

          <!-- Tab 4: T1 阶段检查 (治疗后/随访1) -->
          <el-tab-pane name="t1">
            <template #label>
              <span class="custom-tab-label">
                <el-icon><Timer /></el-icon>
                <span>T1 阶段检查</span>
              </span>
            </template>
            <div class="section-container">
              <div class="section-title"><el-icon><Odometer /></el-icon> 血常规 T1</div>
              <el-row :gutter="16">
                <el-col :span="6"><el-form-item label="白细胞"><el-input-number v-model="form.t1_wbc" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="红细胞"><el-input-number v-model="form.t1_rbc" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="血小板"><el-input-number v-model="form.t1_plt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="血红蛋白"><el-input-number v-model="form.t1_hb" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>

              <div class="section-title"><el-icon><Odometer /></el-icon> 凝血常规 T1</div>
              <el-row :gutter="16">
                <el-col :span="6"><el-form-item label="PT"><el-input-number v-model="form.t1_pt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="APTT"><el-input-number v-model="form.t1_aptt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="TT"><el-input-number v-model="form.t1_tt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="FIB"><el-input-number v-model="form.t1_fib" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>

              <div class="section-title"><el-icon><Odometer /></el-icon> 肝肾功能 T1</div>
              <el-row :gutter="16">
                <el-col :span="6"><el-form-item label="ALT"><el-input-number v-model="form.t1_alt" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="AST"><el-input-number v-model="form.t1_ast" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="UREA"><el-input-number v-model="form.t1_urea" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="CREA"><el-input-number v-model="form.t1_crea" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>

              <el-divider border-style="dashed" />
              <div class="section-title"><el-icon><TrendCharts /></el-icon> 激素与评分 T1</div>
              <el-row :gutter="16">
                <el-col :span="4"><el-form-item label="AMH"><el-input-number v-model="form.t1_amh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="AFC"><el-input-number v-model="form.t1_afc" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="FSH"><el-input-number v-model="form.t1_fsh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="LH"><el-input-number v-model="form.t1_lh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="E2"><el-input-number v-model="form.t1_e2" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="FSH/LH"><el-input-number v-model="form.t1_fsh_lh_ratio" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>
              <el-row :gutter="16">
                <el-col :span="4"><el-form-item label="血管"><el-input-number v-model="form.t1_vascular" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="心理"><el-input-number v-model="form.t1_psych" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="生理"><el-input-number v-model="form.t1_physio" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="性生活"><el-input-number v-model="form.t1_sexual" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="SAS"><el-input-number v-model="form.t1_sas" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="SDS"><el-input-number v-model="form.t1_sds" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>
            </div>
          </el-tab-pane>

          <!-- Tab 5: T2 阶段检查 & 结果 -->
          <el-tab-pane name="t2">
            <template #label>
              <span class="custom-tab-label">
                <el-icon><Timer /></el-icon>
                <span>T2 阶段与结果</span>
              </span>
            </template>
            <div class="section-container">
              <div class="section-title"><el-icon><TrendCharts /></el-icon> 激素与评分 T2</div>
              <el-row :gutter="16">
                <el-col :span="4"><el-form-item label="AMH"><el-input-number v-model="form.t2_amh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="AFC"><el-input-number v-model="form.t2_afc" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="FSH"><el-input-number v-model="form.t2_fsh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="LH"><el-input-number v-model="form.t2_lh" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="E2"><el-input-number v-model="form.t2_e2" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="FSH/LH"><el-input-number v-model="form.t2_fsh_lh_ratio" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>
              <el-row :gutter="16">
                <el-col :span="4"><el-form-item label="血管"><el-input-number v-model="form.t2_vascular" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="心理"><el-input-number v-model="form.t2_psych" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="生理"><el-input-number v-model="form.t2_physio" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="性生活"><el-input-number v-model="form.t2_sexual" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="SAS"><el-input-number v-model="form.t2_sas" :controls="false" style="width: 100%" /></el-form-item></el-col>
                <el-col :span="4"><el-form-item label="SDS"><el-input-number v-model="form.t2_sds" :controls="false" style="width: 100%" /></el-form-item></el-col>
              </el-row>

              <el-divider border-style="dashed" />
              <div class="section-title"><el-icon><Trophy /></el-icon> 最终结果</div>
              <el-form-item label="怀孕情况">
                 <el-input v-model="form.pregnancy_outcome" placeholder="请输入结果（如：已孕、未孕）" size="large" />
              </el-form-item>
            </div>
          </el-tab-pane>
        </el-tabs>

        <div class="form-actions">
          <el-button type="primary" size="large" @click="onSubmit" class="submit-btn" :icon="Monitor">开始智能预测</el-button>
          <el-button size="large" @click="resetForm" :icon="Refresh">重置所有数据</el-button>
        </div>
      </el-form>

<!-- Result area removed -->
    </el-card>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import { 
  Monitor, User, Postcard, Sunny, FirstAidKit, Calendar, Scissor, 
  Timer, Odometer, TrendCharts, Trophy, Refresh, DataLine 
} from '@element-plus/icons-vue'

const router = useRouter()
const activeTab = ref('basic')

const form = reactive({
  // Basic
  id: '',
  age: 30,
  disease_duration: 0,
  group: '',
  sub_center: '',
  
  // Lifestyle
  perfume: 1,
  hair_dye: 1,
  exercise: 1,
  special_habits: 0,
  diet_taste: 1,
  sleep_time: null,
  sleep_duration: 8,
  
  // History
  pregnancies: 0,
  births: 0,
  abortion_history: 1, // 1-No, 0-Yes (as per user spec)
  uterine_surgeries: 0,
  abdominal_surgery: 2, // 1-Yes, 2-No
  
  // T0
  t0_wbc: 0, t0_rbc: 0, t0_plt: 0, t0_hb: 0,
  t0_pt: 0, t0_aptt: 0, t0_tt: 0, t0_fib: 0,
  t0_alt: 0, t0_ast: 0, t0_urea: 0, t0_crea: 0,
  t0_amh: 0, t0_afc: 0, t0_fsh: 0, t0_lh: 0, t0_e2: 0, t0_fsh_lh_ratio: 0,
  t0_vascular: 0, t0_psych: 0, t0_physio: 0, t0_sexual: 0, t0_sas: 0, t0_sds: 0,
  
  // T1
  t1_wbc: 0, t1_rbc: 0, t1_plt: 0, t1_hb: 0,
  t1_pt: 0, t1_aptt: 0, t1_tt: 0, t1_fib: 0,
  t1_alt: 0, t1_ast: 0, t1_urea: 0, t1_crea: 0,
  t1_amh: 0, t1_afc: 0, t1_fsh: 0, t1_lh: 0, t1_e2: 0, t1_fsh_lh_ratio: 0,
  t1_vascular: 0, t1_psych: 0, t1_physio: 0, t1_sexual: 0, t1_sas: 0, t1_sds: 0,
  
  // T2
  t2_amh: 0, t2_afc: 0, t2_fsh: 0, t2_lh: 0, t2_e2: 0, t2_fsh_lh_ratio: 0,
  t2_vascular: 0, t2_psych: 0, t2_physio: 0, t2_sexual: 0, t2_sas: 0, t2_sds: 0,
  
  // Outcome
  pregnancy_outcome: ''
})

const result = ref<{ title: string; type: 'success' | 'warning' | 'error' | 'info'; description: string } | null>(null)

const onSubmit = () => {
  // Validate basic requirements if needed
  if (!form.id) {
    ElMessage.warning('请输入编号')
    return
  }

  // Navigate to result page with data
  // In a real app, you might save data to store/backend first
  router.push({
    path: '/result',
    query: { data: JSON.stringify(form) }
  })
}

const resetForm = () => {
  form.id = ''
  form.age = 30
  form.perfume = 1
  form.hair_dye = 1
  form.exercise = 1
  form.special_habits = 0
  form.diet_taste = 1
  form.sleep_time = null
  form.sleep_duration = 8
  form.pregnancies = 0
  form.births = 0
  form.abortion_history = 1
  form.uterine_surgeries = 0
  form.abdominal_surgery = 2
  form.pregnancy_outcome = ''
  
  // Reset labs
  Object.keys(form).forEach(key => {
    if (key.startsWith('t0_') || key.startsWith('t1_') || key.startsWith('t2_')) {
      (form as any)[key] = 0
    }
  })
  
  result.value = null
  activeTab.value = 'basic'
  ElMessage.info('表单已重置')
}
</script>

<style scoped>
.prediction-container {
  width: 100%;
}

.box-card {
  border-radius: 8px;
  overflow: hidden;
  border: none;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 5px 0;
}

.title-with-icon {
  display: flex;
  align-items: center;
  gap: 12px;
}

.header-icon {
  color: #409EFF;
  background: #ecf5ff;
  padding: 8px;
  border-radius: 50%;
}

.main-title {
  font-size: 1.5em;
  font-weight: 700;
  color: #303133;
}

.custom-tabs {
  margin-top: 10px;
  box-shadow: none !important;
  border: 1px solid #e4e7ed;
  border-radius: 4px;
}

.custom-tab-label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 15px;
}

.section-container {
  padding: 10px 10px 20px;
}

.section-title {
  font-size: 16px;
  font-weight: 600;
  margin: 25px 0 15px;
  color: #303133;
  display: flex;
  align-items: center;
  gap: 8px;
  border-left: 4px solid #409EFF;
  padding-left: 12px;
  background: linear-gradient(to right, #f5f7fa, transparent);
  padding-top: 5px;
  padding-bottom: 5px;
}

.section-title .el-icon {
  color: #409EFF;
}

.form-actions {
  margin-top: 40px;
  margin-bottom: 20px;
  text-align: center;
  display: flex;
  justify-content: center;
  gap: 20px;
}

.submit-btn {
  min-width: 180px;
  font-weight: 600;
}

.result-area {
  margin-top: 40px;
  padding: 20px;
  background: #fcfcfc;
  border-radius: 8px;
}

.result-alert {
  margin-top: 15px;
}

.full-width-radio {
  width: 100%;
}

:deep(.el-form-item--label-top .el-form-item__label) {
  padding-bottom: 6px;
  font-weight: 500;
  color: #606266;
}

:deep(.el-input-number .el-input__inner) {
  text-align: left;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .main-title {
    font-size: 1.2em;
  }
  .header-icon {
    display: none;
  }
}
</style>
