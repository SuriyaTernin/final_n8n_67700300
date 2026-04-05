<template>
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-12 col-md-8 col-lg-6">
        <div class="card shadow-lg border-0 rounded-4">

          <div
            class="card-header text-center text-white rounded-top-4"
            style="background: linear-gradient(135deg, #0d6efd, #0dcaf0);"
          >
            <h4 class="mb-1 fw-bold">📦 เพิ่มรายการเบิกอุปกรณ์</h4>
            <small>กรอกข้อมูลเพื่อส่งเข้า n8n Webhook</small>
          </div>

          <div class="card-body p-4">
            <div
              v-if="status.message"
              :class="`alert alert-${status.type} alert-dismissible fade show`"
            >
              {{ status.message }}
              <button
                type="button"
                class="btn-close"
                @click="status.message = ''"
              ></button>
            </div>

            <form @submit.prevent="submitForm">
              <div class="mb-3">
                <label class="form-label">ชื่อ-นามสกุล *</label>
                <input
                  type="text"
                  class="form-control"
                  v-model="form.name"
                  required
                  placeholder="กรอกชื่อผู้เบิก"
                >
              </div>

              <div class="mb-3">
                <label class="form-label">แผนก *</label>
                <select class="form-select" v-model="form.dep" required>
                  <option value="" disabled>-- เลือกแผนก --</option>
                  <option value="ไอที">ไอที</option>
                  <option value="บัญชี">บัญชี</option>
                  <option value="บุคคล">บุคคล</option>
                  <option value="จัดซื้อ">จัดซื้อ</option>
                  <option value="ประชาสัมพันธ์">ประชาสัมพันธ์</option>
                  <option value="การตลาด">การตลาด</option>
                </select>
              </div>

              <div class="mb-3">
                <label class="form-label">รายการอุปกรณ์ *</label>
                <input
                  type="text"
                  class="form-control"
                  v-model="form.item"
                  required
                  placeholder="เช่น ปากกา, กระดาษ A4, แฟ้มเอกสาร"
                >
              </div>

              <div class="mb-3">
                <label class="form-label">จำนวน *</label>
                <input
                  type="number"
                  min="1"
                  class="form-control"
                  v-model="form.qty"
                  required
                  placeholder="กรอกจำนวน"
                >
              </div>

              <button class="btn btn-primary w-100 fw-bold" :disabled="loading">
                <span
                  v-if="loading"
                  class="spinner-border spinner-border-sm me-2"
                ></span>
                {{ loading ? 'กำลังส่งข้อมูล...' : 'บันทึกข้อมูล' }}
              </button>
            </form>
          </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from "vue";

const form = reactive({
  name: "",
  dep: "",
  item: "",
  qty: 1
});

const loading = ref(false);

const status = reactive({
  message: "",
  type: ""
});

const submitForm = async () => {
  loading.value = true;
  status.message = "";

  try {
    const response = await fetch("http://localhost:5678/webhook/register", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        ...form,
        date: new Date().toLocaleString("th-TH")
      })
    });

    if (!response.ok) {
      throw new Error("Error");
    }

    const result = await response.json();
    console.log(result);

    status.message = "✅ บันทึกข้อมูลการเบิกอุปกรณ์สำเร็จ!";
    status.type = "success";

    form.name = "";
    form.dep = "";
    form.item = "";
    form.qty = 1;

  } catch (error) {
    console.error(error);
    status.message = "❌ เกิดข้อผิดพลาด กรุณาลองใหม่";
    status.type = "danger";
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.card {
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-5px);
}

.form-control:focus,
.form-select:focus {
  box-shadow: 0 0 0 0.2rem rgba(13, 110, 253, 0.2);
  border-color: #0d6efd;
}
</style>