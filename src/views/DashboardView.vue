<template>
  <div class="dashboard-page">
    <a-card class="dashboard-card" :bordered="false">
      <div class="page-header">
        <div>
          <h1>Tasks</h1>
          <p>
            Current User: <strong>{{ userInfo.username }}</strong>
            <span class="divider">|</span>
            Role: <strong>{{ userInfo.role }}</strong>
          </p>
        </div>

        <a-button danger @click="handleLogout">
          Logout
        </a-button>
      </div>

      <div class="content-layout">
        <TicketTable
          :tickets="tickets"
          :is-admin="isAdmin"
          @delete-ticket="handleDelete"
        />

        <ProjectChart :tickets="tickets" />
      </div>
    </a-card>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { message } from 'ant-design-vue'
import TicketTable from '../components/TicketTable.vue'
import ProjectChart from '../components/ProjectChart.vue'
import { initialTickets } from '../data/tickets'

const router = useRouter()

const userInfo = JSON.parse(
  localStorage.getItem('userInfo') || '{"username":"","role":"user"}'
)

const isAdmin = userInfo.role === 'admin'

const tickets = ref([...initialTickets])

// 处理删除工单的逻辑
const handleDelete = (id: string) => {
  tickets.value = tickets.value.filter((item) => item.id !== id)
  message.success('Deleted successfully')
}

// 处理用户退出登录的逻辑
const handleLogout = () => {
  localStorage.removeItem('userInfo')
  message.success('Logged out successfully')
  router.push('/login')
}
</script>

<style scoped lang="less">
.dashboard-page {
  min-height: 100vh;
  padding: 24px;
  background: #f5f7fa;
}

.dashboard-card {
  max-width: 1200px;
  margin: 0 auto;
  border-radius: 16px;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 24px;

  h1 {
    margin: 0 0 8px;
    font-size: 32px;
    font-weight: 600;
    color: #1f1f1f;
  }

  p {
    margin: 0;
    font-size: 14px;
    color: #595959;
  }

  .divider {
    margin: 0 8px;
    color: #bfbfbf;
  }
}

.content-layout {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 20px;
  align-items: stretch;
}
</style>