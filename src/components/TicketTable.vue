<template>
  <div class="table-section">
    <a-table
      :columns="columns"
      :data-source="tickets"
      :pagination="false"
      row-key="id"
      bordered
    >
      <!-- 使用插槽来渲染自定义列内容 -->
      <template #bodyCell="{ column, record }">
        <template v-if="column.key === 'overtime'">
          {{ record.overtime ? 'Yes' : 'No' }}
        </template>

        <template v-else-if="column.key === 'action'">
          <a-popconfirm
            title="Are you sure you want to delete this ticket?"
            ok-text="Yes"
            cancel-text="No"
            @confirm="emitDelete(record.id)"
          >
            <a-button danger size="small">
              Delete
            </a-button>
          </a-popconfirm>
        </template>
      </template>
    </a-table>
  </div>
</template>

<script setup lang="ts">
  import { computed } from 'vue'
  import type { TicketItem } from '../data/tickets'

  const props = defineProps<{
    tickets: TicketItem[]
    isAdmin: boolean
  }>()

  const emit = defineEmits<{
    (e: 'delete-ticket', id: string): void
  }>()

  const columns = computed(() => {
    const baseColumns = [
      {
        title: 'ID',
        dataIndex: 'id',
        key: 'id',
        width: 80,
      },
      {
        title: 'Project Name',
        dataIndex: 'project',
        key: 'project',
      },
      {
        title: 'Overtime',
        dataIndex: 'overtime',
        key: 'overtime',
        width: 120,
      },
      {
        title: 'Hours',
        dataIndex: 'hours',
        key: 'hours',
        width: 100,
      },
    ]

    if (props.isAdmin) {
      baseColumns.push({
        title: 'Action',
        dataIndex: 'action',
        key: 'action',
        width: 120,
      })
    }

    return baseColumns
  })

  const emitDelete = (id: string) => {
    emit('delete-ticket', id)
  }
</script>

<style scoped lang="less">
  .table-section {
    background: #fff;
    border: 1px solid #f0f0f0;
    border-radius: 12px;
    padding: 16px;
  }
</style>