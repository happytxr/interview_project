<template>
  <div class="chart-section">
    <div class="chart-title">Project Hours Distribution</div>
    <div ref="chartRef" class="chart-box"></div>
  </div>
</template>

<!-- ProjectChart.vue: 项目工时分布图表组件 -->
<!-- 使用 ECharts 显示工单数据中各项目的工时分布柱状图 -->
<script setup lang="ts">

  import { ref, computed, onMounted, watch, onBeforeUnmount } from 'vue'
  import * as echarts from 'echarts'
  import type { TicketItem } from '../data/tickets'

  // 定义组件的 props，接收工单数据数组
  const props = defineProps<{
    tickets: TicketItem[]
  }>()

  // 图表容器的引用，用于挂载 ECharts 实例
  const chartRef = ref<HTMLDivElement | null>(null)
  // ECharts 实例
  let chartInstance: echarts.ECharts | null = null

  // 计算属性：根据工单数据计算项目工时分布
  const chartData = computed(() => {
    // 使用对象记录每个项目的总工时
    const projectMap: Record<string, number> = {}

    // 遍历工单数据，累加每个项目的工时
    props.tickets.forEach((item) => {
      if (!projectMap[item.project]) {
        projectMap[item.project] = 0
      }

      projectMap[item.project] += item.hours
    })

    // 返回图表所需的分类和数值数据
    return {
      categories: Object.keys(projectMap),
      values: Object.values(projectMap).map((value) =>
        Number(value.toFixed(1))
      ),
    }
  })

  // 渲染图表的方法
  const renderChart = () => {
    if (!chartRef.value) return

    if (!chartInstance) {
      chartInstance = echarts.init(chartRef.value)
    }

    // 设置图表配置选项
    chartInstance.setOption({
      tooltip: {
        trigger: 'axis',
      },

      grid: {
        top: 30,
        right: 20,
        bottom: 60,
        left: 40,
      },

      xAxis: {
        type: 'category',
        data: chartData.value.categories,
        axisLabel: {
          interval: 0,
          rotate: 20,
        },
      },

      yAxis: {
        type: 'value',
        name: 'Hours',
      },

      series: [
        {
          name: 'Hours',
          type: 'bar',
          data: chartData.value.values,
          barMaxWidth: 50,
        },
      ],
    })
  }

  // 处理窗口大小变化的方法
  const handleResize = () => {
    chartInstance?.resize()
  }

  // 监听 props.tickets 的变化，重新渲染图表
  watch(
    () => props.tickets,
    () => {
      renderChart()
    },
    { deep: true }
  )

  // 组件挂载时初始化图表并添加窗口调整大小监听器
  onMounted(() => {
    renderChart()
    window.addEventListener('resize', handleResize)
  })

  // 组件卸载前移除监听器并销毁图表实例
  onBeforeUnmount(() => {
    window.removeEventListener('resize', handleResize)
    chartInstance?.dispose()
    chartInstance = null
  })
</script>

<style scoped lang="less">
  .chart-section {
    background: #fff;
    border: 1px solid #f0f0f0;
    border-radius: 12px;
    padding: 16px;
  }

  .chart-title {
    margin-bottom: 16px;
    font-size: 20px;
    font-weight: 500;
    color: #1f1f1f;
  }

  .chart-box {
    height: 360px;
  }     
</style>