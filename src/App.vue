<template>
  <div class="p-6 space-y-4">
    <div class="flex space-x-4">
      <p>asdad</p>
      <button
        @click="previewPDF"
        class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
      >
        แสดงตัวอย่าง PDF
      </button>

      <button
        @click="downloadPDF"
        class="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700"
      >
        ดาวน์โหลด PDF
      </button>
    </div>

    <!-- ✅ แสดง PDF แบบฝังหน้าเว็บ -->
    <div v-if="pdfUrl" class="mt-4 border rounded overflow-hidden">
      <iframe :src="pdfUrl" width="100%" height="600px" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import pdfMake from '@/plugins/pdfmake'

const pdfUrl = ref('')

// ========== ฟังก์ชันสร้างเอกสาร (Doc Definition) ==========
const createDocDefinition = () => ({
  pageSize: 'A4',
  pageOrientation: 'landscape',
  pageMargins: [20, 20, 20, 20],
  content: [
    {
      table: {
        headerRows: 3,
        widths: Array(12).fill('*'),
        body: [
          // ===== Header Row 1
          [
            { text: 'เลขใบเสร็จรับเงิน', style: 'th', rowSpan: 3, alignment: 'center' },
            { text: 'รายการ', style: 'th', rowSpan: 3, alignment: 'center' },
            { text: 'รับชำระโดย', colSpan: 4, style: 'th', alignment: 'center' },
            {},
            {},
            {},
            { text: 'ที่อยู่', style: 'th', rowSpan: 3, alignment: 'center' },
            { text: 'Item1', style: 'th', rowSpan: 3, alignment: 'center' },
            { text: 'Item2', style: 'th', rowSpan: 3, alignment: 'center' },
            { text: 'รวม', style: 'th', rowSpan: 3, alignment: 'center' },
            { text: 'สรุปผล', style: 'th', rowSpan: 3, alignment: 'center' },
            { text: 'จำนวนเงิน', style: 'th', rowSpan: 3, alignment: 'center' },
          ],
          // ===== Header Row 2
          [
            {},
            {},
            { text: 'ลูกหนี้', style: 'th', alignment: 'center' },
            { text: 'เพิ่ม', style: 'th', alignment: 'center' },
            { text: 'ลด', style: 'th', alignment: 'center' },
            { text: 'หมายเหตุ', style: 'th', alignment: 'center' },
            {},
            {},
            {},
            {},
            {},
            {},
          ],
          // ===== Header Row 3
          [
            {},
            {},
            { text: 'เงินสด', style: 'th', alignment: 'center' },
            { text: 'โอน', style: 'th', alignment: 'center' },
            { text: 'ระหว่างธนาคาร', style: 'th', alignment: 'center' },
            { text: 'รวม', style: 'th', alignment: 'center' },
            {},
            {},
            {},
            {},
            {},
            {},
          ],
          // ===== Data Rows
          ['001', 'ลูกหนี้ กรมบัญชีกลาง', '', '', '', '', 'Bangkok', '', '', '', '', ''],
          ['002', '2025-11-07', '', '', '', '', 'Chiang Mai', '', '', '', '', ''],
          ['003', '2025-11-08', '', '', '', '', 'Phuket', '', '', '', '', ''],
        ],
      },
      layout: {
        fillColor: (rowIndex) => (rowIndex < 3 ? '#f2f2f2' : null),
        hLineWidth: () => 0.5,
        vLineWidth: () => 0.5,
      },
    },
  ],
  styles: {
    th: { bold: true, fontSize: 9, color: 'black' },
  },
  defaultStyle: {
    font: 'THSarabunNew',
    fontSize: 9,
  },
})

// ========== แสดงตัวอย่าง PDF ==========
const previewPDF = () => {
  const docDefinition = createDocDefinition()
  pdfMake.createPdf(docDefinition).getDataUrl((dataUrl) => {
    pdfUrl.value = dataUrl
  })
}

// ========== ดาวน์โหลด PDF ==========
const downloadPDF = () => {
  const docDefinition = createDocDefinition()
  pdfMake.createPdf(docDefinition).download('report.pdf')
}
</script>
