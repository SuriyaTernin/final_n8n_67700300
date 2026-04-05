<template>
  <div class="container py-5">
    <div class="text-center mb-4">
      <h2 class="fw-bold text-primary">📋 ระบบแสดงข้อมูลการเบิกอุปกรณ์</h2>
      <p class="text-muted">ข้อมูลจาก Google Sheets ผ่าน n8n API</p>
    </div>

    <div class="card shadow-lg border-0 rounded-4">
      <div class="card-body">
        <div class="d-flex justify-content-between align-items-center mb-3">
          <h5 class="mb-0">รายการเบิกอุปกรณ์</h5>
          <button class="btn btn-primary" @click="fetchData">
            🔄 โหลดข้อมูล
          </button>
        </div>

        <div v-if="loading" class="text-center my-4">
          <div class="spinner-border text-primary"></div>
          <p class="mt-2">กำลังโหลดข้อมูล...</p>
        </div>

        <div v-else-if="equipments.length > 0" class="table-responsive">
          <table class="table table-hover align-middle text-center">
            <thead class="table-primary">
              <tr>
                <th>#</th>
                <th>ชื่อ-นามสกุล</th>
                <th>รายการอุปกรณ์</th>
                <th>แผนก</th>
                <th>วันที่เบิก</th>
                <th>จำนวน</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(row, index) in equipments" :key="index">
                <td>{{ index + 1 }}</td>
                <td>{{ row.name }}</td>
                <td>{{ row.item }}</td>
                <td>{{ row.dep }}</td>
                <td>{{ row.date }}</td>
                <td>{{ row.qty }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-else class="text-center text-muted py-4">
          ❌ ไม่มีข้อมูล
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const equipments = ref([])
const loading = ref(false)

const fetchData = async () => {
  loading.value = true
  try {
    const response = await fetch('http://localhost:5678/webhook/data')

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`)
    }

    const data = await response.json()
    console.log('API Response:', data)

    if (Array.isArray(data)) {
      equipments.value = data
    } else if (data && typeof data === 'object') {
      equipments.value = [data]
    } else {
      equipments.value = []
    }

    console.log('equipments:', equipments.value)
  } catch (error) {
    console.error('Fetch Error:', error)
    equipments.value = []
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchData()
})
</script>

<style>
body {
  background-color: #f8f9fa;
}
</style>