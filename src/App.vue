<script setup lang="ts">
import { computed, ref } from 'vue'

type Page = '看板' | '销售订单' | '生产工单' | '采购跟单' | '库存物料' | 'MRP'

const activePage = ref<Page>('看板')
const menuOpen = ref(false)
const pages: Page[] = ['看板', '销售订单', '生产工单', '采购跟单', '库存物料', 'MRP']

const products = [
  { code: 'KM-MAC-13', name: 'Mac 13寸键盘膜', stock: 320, unit: '张', status: '正常' },
  { code: 'KM-WIN-15', name: 'Windows 15寸键盘膜', stock: 96, unit: '张', status: '预警' },
  { code: 'KM-NB-US', name: '通用笔记本键盘膜', stock: 540, unit: '张', status: '正常' },
]

const orders = [
  { no: 'SO-2026-001', customer: '东昇数码', product: 'Mac 13寸键盘膜', qty: 600, due: '12-22', status: '已确认' },
  { no: 'SO-2026-002', customer: '科创办公', product: 'Windows 15寸键盘膜', qty: 300, due: '12-24', status: '生产中' },
  { no: 'SO-2026-003', customer: '优品配件', product: '通用笔记本键盘膜', qty: 800, due: '12-28', status: '待确认' },
]

const workOrders = [
  { no: 'MO-001', product: 'Mac 13寸键盘膜', qty: 600, process: '复合', progress: 78, due: '12-22', risk: '正常' },
  { no: 'MO-002', product: 'Windows 15寸键盘膜', qty: 300, process: '裁切', progress: 42, due: '12-24', risk: '缺料' },
  { no: 'MO-003', product: '通用笔记本键盘膜', qty: 800, process: '包装', progress: 88, due: '12-28', risk: '正常' },
]

const purchases = [
  { no: 'PO-101', supplier: '华东卷材', material: '透明保护膜卷材', qty: '120卷', eta: '12-20', status: '待质检' },
  { no: 'PO-102', supplier: '佳和胶带', material: '定位胶带', qty: '80卷', eta: '12-21', status: '运输中' },
  { no: 'PO-103', supplier: '恒越包装', material: '包装袋', qty: '5,000个', eta: '12-23', status: '催货中' },
]

const materials = [
  { code: 'RM-001', name: '透明保护膜卷材', stock: 84, safe: 100, unit: '卷', status: '缺货' },
  { code: 'RM-002', name: '定位胶带', stock: 45, safe: 30, unit: '卷', status: '正常' },
  { code: 'RM-003', name: '包装袋', stock: 2600, safe: 3000, unit: '个', status: '预警' },
  { code: 'RM-004', name: '标签纸', stock: 48, safe: 20, unit: '卷', status: '正常' },
]

const mrpDemand = ref(600)
const bomPerUnit = ref(0.8)
const stock = ref(84)
const inbound = ref(120)
const mrpResult = computed(() => {
  const values = [mrpDemand.value, bomPerUnit.value, stock.value, inbound.value]
  const valid = values.every((value) => Number.isFinite(value) && value >= 0)
  if (!valid) {
    return { gross: 0, net: 0, fulfilled: false, valid: false }
  }
  const gross = mrpDemand.value * bomPerUnit.value
  const net = gross - stock.value - inbound.value
  return { gross, net: Math.max(0, net), fulfilled: net <= 0, valid: true }
})

function choosePage(page: Page) {
  activePage.value = page
  menuOpen.value = false
}
</script>

<template>
  <div class="shell">
    <aside :class="['sidebar', { open: menuOpen }]">
      <div class="brand">
        <div class="brand-mark">膜</div>
        <div>
          <strong>键膜智造</strong>
          <span>生产物料看板</span>
        </div>
      </div>
      <nav>
        <button
          v-for="page in pages"
          :key="page"
          :class="{ active: activePage === page }"
          @click="choosePage(page)"
        >
          <span class="nav-icon">{{ page === '看板' ? '▦' : page === '销售订单' ? '▧' : page === '生产工单' ? '⚙' : page === '采购跟单' ? '↗' : page === '库存物料' ? '▤' : '∑' }}</span>
          {{ page }}
        </button>
      </nav>
      <div class="side-foot">
        <div class="avatar">管</div>
        <div>
          <strong>仓管演示账号</strong>
          <span>示例数据模式</span>
        </div>
      </div>
    </aside>

    <div v-if="menuOpen" class="overlay" @click="menuOpen = false"></div>

    <main>
      <header>
        <button class="menu-button" @click="menuOpen = true">☰</button>
        <div>
          <p class="eyebrow">智能生产管理</p>
          <h1>{{ activePage }}</h1>
        </div>
        <div class="header-actions">
          <span class="live-dot"></span>
          <span class="date">2026年12月19日</span>
        </div>
      </header>

      <section v-if="activePage === '看板'" class="content">
        <div class="metrics">
          <article class="metric blue">
            <span>今日订单</span>
            <strong>12</strong>
            <small>金额 ¥86,400</small>
          </article>
          <article class="metric orange">
            <span>在产工单</span>
            <strong>8</strong>
            <small>合计 2,350 件</small>
          </article>
          <article class="metric red">
            <span>缺料工单</span>
            <strong>3</strong>
            <small>需今日处理</small>
          </article>
          <article class="metric green">
            <span>准时交付率</span>
            <strong>94.6%</strong>
            <small>较上周 +2.4%</small>
          </article>
        </div>

        <div class="grid-2">
          <article class="panel">
            <div class="panel-head">
              <div>
                <p>生产进度</p>
                <h2>在产工单</h2>
              </div>
              <button class="text-button" @click="activePage = '生产工单'">查看全部</button>
            </div>
            <div class="work-list">
              <div v-for="item in workOrders" :key="item.no" class="work-row">
                <div class="work-title">
                  <strong>{{ item.product }}</strong>
                  <span>{{ item.no }} · {{ item.qty }}件 · {{ item.process }}</span>
                </div>
                <div class="progress-wrap">
                  <div class="progress"><span :style="{ width: item.progress + '%' }"></span></div>
                  <b>{{ item.progress }}%</b>
                </div>
              </div>
            </div>
          </article>

          <article class="panel">
            <div class="panel-head">
              <div>
                <p>库存异常</p>
                <h2>预警物料</h2>
              </div>
              <button class="text-button" @click="activePage = '库存物料'">查看库存</button>
            </div>
            <div class="alert-list">
              <div v-for="item in materials.filter(m => m.status !== '正常')" :key="item.code" class="alert-row">
                <div class="alert-icon">!</div>
                <div>
                  <strong>{{ item.name }}</strong>
                  <span>可用 {{ item.stock }}{{ item.unit }} · 安全库存 {{ item.safe }}{{ item.unit }}</span>
                </div>
                <b :class="item.status === '缺货' ? 'danger' : 'warning'">{{ item.status }}</b>
              </div>
            </div>
          </article>
        </div>

        <article class="panel">
          <div class="panel-head">
            <div>
              <p>到货计划</p>
              <h2>采购跟单</h2>
            </div>
            <button class="text-button" @click="activePage = '采购跟单'">查看全部</button>
          </div>
          <div class="table-wrap">
            <table>
              <thead><tr><th>采购单</th><th>供应商</th><th>物料</th><th>数量</th><th>预计到货</th><th>状态</th></tr></thead>
              <tbody>
                <tr v-for="item in purchases" :key="item.no">
                  <td><strong>{{ item.no }}</strong></td><td>{{ item.supplier }}</td><td>{{ item.material }}</td>
                  <td>{{ item.qty }}</td><td>{{ item.eta }}</td>
                  <td><span class="status" :class="item.status === '催货中' ? 'red-bg' : ''">{{ item.status }}</span></td>
                </tr>
              </tbody>
            </table>
          </div>
        </article>
      </section>

      <section v-else-if="activePage === '销售订单'" class="content">
        <article class="panel">
          <div class="panel-head"><div><p>客户需求</p><h2>销售订单</h2></div><button class="primary-button">+ 新增订单</button></div>
          <div class="table-wrap"><table><thead><tr><th>订单号</th><th>客户</th><th>产品</th><th>数量</th><th>交期</th><th>状态</th></tr></thead><tbody>
            <tr v-for="item in orders" :key="item.no"><td><strong>{{ item.no }}</strong></td><td>{{ item.customer }}</td><td>{{ item.product }}</td><td>{{ item.qty }} 张</td><td>{{ item.due }}</td><td><span class="status">{{ item.status }}</span></td></tr>
          </tbody></table></div>
        </article>
      </section>

      <section v-else-if="activePage === '生产工单'" class="content">
        <article class="panel">
          <div class="panel-head"><div><p>执行管理</p><h2>生产工单</h2></div><button class="primary-button">+ 新建工单</button></div>
          <div class="card-grid"><article v-for="item in workOrders" :key="item.no" class="work-card">
            <div class="card-top"><span>{{ item.no }}</span><b :class="{ danger: item.risk === '缺料' }">{{ item.risk }}</b></div>
            <h3>{{ item.product }}</h3><p>计划数量 <strong>{{ item.qty }} 件</strong></p>
            <p>当前工序 <strong>{{ item.process }}</strong></p>
            <div class="progress"><span :style="{ width: item.progress + '%' }"></span></div>
            <div class="card-bottom"><span>进度 {{ item.progress }}%</span><span>交期 {{ item.due }}</span></div>
          </article></div>
        </article>
      </section>

      <section v-else-if="activePage === '采购跟单'" class="content">
        <article class="panel">
          <div class="panel-head"><div><p>供应链协同</p><h2>采购跟单</h2></div><button class="primary-button">+ 新建采购</button></div>
          <div class="table-wrap"><table><thead><tr><th>采购单</th><th>供应商</th><th>物料</th><th>数量</th><th>预计到货</th><th>状态</th></tr></thead><tbody>
            <tr v-for="item in purchases" :key="item.no"><td><strong>{{ item.no }}</strong></td><td>{{ item.supplier }}</td><td>{{ item.material }}</td><td>{{ item.qty }}</td><td>{{ item.eta }}</td><td><span class="status" :class="item.status === '催货中' ? 'red-bg' : ''">{{ item.status }}</span></td></tr>
          </tbody></table></div>
        </article>
      </section>

      <section v-else-if="activePage === '库存物料'" class="content">
        <article class="panel">
          <div class="panel-head"><div><p>仓库管理</p><h2>库存物料</h2></div><button class="primary-button">+ 入库</button></div>
          <div class="table-wrap"><table><thead><tr><th>物料编码</th><th>物料名称</th><th>可用库存</th><th>安全库存</th><th>状态</th></tr></thead><tbody>
            <tr v-for="item in materials" :key="item.code"><td><strong>{{ item.code }}</strong></td><td>{{ item.name }}</td><td>{{ item.stock }} {{ item.unit }}</td><td>{{ item.safe }} {{ item.unit }}</td><td><span class="status" :class="item.status === '缺货' ? 'red-bg' : item.status === '预警' ? 'orange-bg' : ''">{{ item.status }}</span></td></tr>
          </tbody></table></div>
          <h3 class="sub-title">成品库存</h3>
          <div class="table-wrap"><table><thead><tr><th>产品编码</th><th>产品名称</th><th>可用库存</th><th>状态</th></tr></thead><tbody>
            <tr v-for="item in products" :key="item.code"><td><strong>{{ item.code }}</strong></td><td>{{ item.name }}</td><td>{{ item.stock }} {{ item.unit }}</td><td><span class="status" :class="item.status === '预警' ? 'orange-bg' : ''">{{ item.status }}</span></td></tr>
          </tbody></table></div>
        </article>
      </section>

      <section v-else class="content">
        <div class="grid-2 mrp-layout">
          <article class="panel">
            <div class="panel-head"><div><p>需求计算</p><h2>基础 MRP</h2></div></div>
            <div class="form-grid">
              <label>计划需求量<input v-model.number="mrpDemand" type="number" min="0" /></label>
              <label>单件用量（卷）<input v-model.number="bomPerUnit" type="number" min="0" step="0.1" /></label>
              <label>现有库存（卷）<input v-model.number="stock" type="number" min="0" /></label>
              <label>在途采购（卷）<input v-model.number="inbound" type="number" min="0" /></label>
            </div>
          </article>
          <article class="panel mrp-result" :class="{ success: mrpResult.fulfilled }">
            <p>计算结果</p>
            <h2>{{ mrpResult.valid ? (mrpResult.fulfilled ? '无需采购' : '建议采购') : '请检查输入值' }}</h2>
            <div class="result-row"><span>毛需求</span><strong>{{ mrpResult.valid ? mrpResult.gross : '-' }} 卷</strong></div>
            <div class="result-row"><span>净缺料</span><strong>{{ mrpResult.valid ? mrpResult.net : '-' }} 卷</strong></div>
          </article>
        </div>
      </section>
    </main>
  </div>
</template>
