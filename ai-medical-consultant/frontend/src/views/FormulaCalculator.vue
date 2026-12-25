<template>
  <div class="page formula-calculator-page">
    <div class="calc-header panel">
      <div class="calc-header-main">
        <h1 class="calc-title">方剂使用计算器</h1>
      </div>
      <div class="calc-header-actions">
        <el-button size="small" @click="exportText">
          <el-icon><DocumentCopy /></el-icon>复制处方
        </el-button>
        <el-button size="small" type="danger" plain @click="resetDraft">
          <el-icon><Delete /></el-icon>清空
        </el-button>
      </div>
    </div>

    <div v-loading="loading" class="calc-body panel">
      <PrescriptionBlock
        v-model="prescription"
        :formula-index="formulaIndex"
        :formula-names="formulaNames"
        :show-symptoms-basis="false"
      />
      <div v-if="!loading && !formulaNames.length" class="calc-empty">
        暂未加载到方剂数据，请确认后端服务正常且已登录。
      </div>
    </div>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted, ref, watch } from 'vue'
import { ElMessage } from 'element-plus'
import { DocumentCopy, Delete } from '@element-plus/icons-vue'
import PrescriptionBlock from '../components/consult/PrescriptionBlock.vue'
import { formulasApi } from '../api'
import { buildFormulaPowderIndex } from '../utils/formulaPowder'

const DRAFT_KEY = 'formula-calculator-draft'

const loading = ref(false)
const formulaIndex = ref(new Map())
const formulaNames = ref([])

const prescription = ref({
  targetDose: 200,
  note: '',
  herbDoses: {},
  rows: []
})

function loadDraft() {
  try {
    const raw = localStorage.getItem(DRAFT_KEY)
    if (!raw) return
    const saved = JSON.parse(raw)
    prescription.value = {
      targetDose: saved?.targetDose ?? 200,
      note: saved?.note ?? '',
      herbDoses: saved?.herbDoses ?? {},
      rows: Array.isArray(saved?.rows) ? saved.rows : []
    }
  } catch {
    /* ignore */
  }
}

function saveDraft() {
  try {
    localStorage.setItem(DRAFT_KEY, JSON.stringify(prescription.value))
  } catch {
    /* ignore */
  }
}

async function loadFormulas() {
  loading.value = true
  try {
    const data = await formulasApi.list()
    const formulas = data?.formulas || []
    formulaIndex.value = buildFormulaPowderIndex(formulas)
    formulaNames.value = formulas
      .map((f) => f.name)
      .filter(Boolean)
      .sort((a, b) => a.localeCompare(b, 'zh-CN'))
  } catch {
    formulaIndex.value = new Map()
    formulaNames.value = []
  } finally {
    loading.value = false
  }
}

function resetDraft() {
  prescription.value = { targetDose: 200, note: '', herbDoses: {}, rows: [] }
  saveDraft()
  ElMessage.success('已清空处方')
}

function exportText() {
  const p = prescription.value
  const lines = []
  lines.push(`目标用量：${p.targetDose || 200}g`)
  const rows = (p.rows || []).filter((r) => r.name)
  if (rows.length) {
    lines.push('合方：')
    rows.forEach((r, i) => {
      const basis = r.basis ? `（${r.basis}）` : ''
      lines.push(`${i + 1}. ${r.name} × ${r.portions || 1} 份${basis}`)
    })
  }
  const herbDoses = p.herbDoses || {}
  const herbs = Object.keys(herbDoses).filter((h) => Number.isFinite(Number(herbDoses[h])) && Number(herbDoses[h]) > 0)
  if (herbs.length) {
    lines.push('中药用量：' + herbs.map((h) => `${h}${herbDoses[h]}g`).join('、'))
  }
  if (p.note) lines.push(`备注：${p.note}`)
  const text = lines.join('\n')
  navigator.clipboard?.writeText(text).then(
    () => ElMessage.success('处方文本已复制到剪贴板'),
    () => {
      // 降级：弹框展示
      window.prompt('复制下方文本：', text)
    }
  )
}

let stopWatch = null
onMounted(async () => {
  loadDraft()
  await loadFormulas()
  stopWatch = watch(prescription, saveDraft, { deep: true })
})

onUnmounted(() => {
  stopWatch?.()
  saveDraft()
})
</script>

<style scoped>
.formula-calculator-page {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.panel {
  background: #fff;
  border: 1px solid #e6ebf2;
  border-radius: 8px;
  box-sizing: border-box;
}
.calc-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  padding: 16px 20px;
  flex-wrap: wrap;
}
.calc-title {
  margin: 0;
  font-size: 18px;
  font-weight: 700;
  color: #1f2933;
}
.calc-header-actions {
  display: inline-flex;
  gap: 8px;
  flex-shrink: 0;
}
.calc-body {
  padding: 12px;
  min-height: 200px;
}
.calc-empty {
  padding: 24px 12px;
  text-align: center;
  color: #98a2b3;
  font-size: 13px;
}
</style>
