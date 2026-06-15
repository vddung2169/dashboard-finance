# 📊 Finance Dashboard — Next.js + Google Sheets

Dashboard tài chính kết nối trực tiếp với Google Sheets, xây dựng bằng Next.js App Router + Tailwind CSS + Recharts.

## 🚀 Cài đặt nhanh

```bash
# 1. Clone hoặc tạo project
npx create-next-app@latest google-sheets-dashboard
cd google-sheets-dashboard

# 2. Cài dependencies
npm install recharts google-spreadsheet google-auth-library

# 3. Copy file env
cp .env.example .env.local
# → Mở .env.local và điền thông tin Google Sheet của bạn

# 4. Chạy dev server
npm run dev
```

Mở http://localhost:3000

---

## 📋 Cấu trúc Google Sheet

Sheet phải có header ở dòng đầu tiên:

| Date       | Category | Amount   | Description   | Status         |
| ---------- | -------- | -------- | ------------- | -------------- |
| 15/01/2024 | Thu nhập | 15000000 | Lương tháng 1 | Đã nhận        |
| 20/01/2024 | Chi phí  | 3500000  | Tiền thuê nhà | Đã trả         |
| 10/03/2024 | Chi phí  | 5000000  | Mua đồ        | Chờ thanh toán |

**Định dạng ngày hỗ trợ:** `dd/mm/yyyy` hoặc `yyyy-mm-dd`

---

## 🔑 Cấu hình kết nối

### Trường hợp 1: Public Sheet (Dễ nhất)

1. Mở Google Sheet → **File → Share → Publish to Web**
2. Chọn sheet cần publish → Format: **CSV** → Publish
3. Lấy `SHEET_ID` từ URL: `https://docs.google.com/spreadsheets/d/**SHEET_ID**/edit`
4. Điền vào `.env.local`:

```
NEXT_PUBLIC_SHEET_ID=abc123xyz
NEXT_PUBLIC_GID=0
```

### Trường hợp 2: Private Sheet (Service Account)

1. Vào [Google Cloud Console](https://console.cloud.google.com)
2. Tạo project mới (hoặc chọn project có sẵn)
3. **APIs & Services → Library** → Enable **Google Sheets API**
4. **APIs & Services → Credentials → Create Credentials → Service Account**
5. Tạo xong → vào Service Account → tab **Keys → Add Key → JSON**
6. Mở file JSON tải về, copy các giá trị vào `.env.local`:

```
GOOGLE_SERVICE_ACCOUNT_EMAIL=abc@project.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----\n"
GOOGLE_SHEET_ID=your_sheet_id
```

7. Chia sẻ Google Sheet với email Service Account (Viewer là đủ)

> ⚠️ **Quan trọng:** Nếu cả Public và Private env đều có, hệ thống ưu tiên dùng **Private (Service Account)**.

---

## 📁 Cấu trúc thư mục

```
├── app/
│   ├── api/sheets/route.ts     # API Route — fetch & xử lý data
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
├── components/
│   ├── charts/
│   │   └── RevenueChart.tsx    # Biểu đồ cột/đường
│   ├── dashboard/
│   │   ├── DashboardClient.tsx # Container chính
│   │   ├── StatCard.tsx        # Thẻ chỉ số
│   │   └── DataTable.tsx       # Bảng + filter
│   └── ui/
│       └── ErrorState.tsx
├── lib/
│   └── sheets.ts               # Logic kết nối Google Sheets
├── types/
│   └── index.ts
└── .env.local                  # ← Điền thông tin tại đây
```

---

## 🛠 Tính năng

- **4 thẻ chỉ số:** Tổng thu nhập, tổng chi phí, số dư ròng, khoản chờ thanh toán
- **Biểu đồ:** Toggle cột/đường, tooltip tùy chỉnh, responsive
- **Bảng dữ liệu:** Filter theo loại/trạng thái, tìm kiếm, phân trang
- **Loading skeleton:** Hiển thị trong khi fetch data
- **Error handling:** Thông báo lỗi + nút thử lại
- **Responsive:** Mobile-first, đẹp trên mọi màn hình
- **Dark mode:** Tự động theo system preference

---

## 🚢 Deploy lên Vercel

```bash
npm install -g vercel
vercel
```

Thêm các biến môi trường trong **Vercel Dashboard → Settings → Environment Variables**.

> ⚠️ `GOOGLE_PRIVATE_KEY` trên Vercel: Dán nguyên giá trị từ file JSON (có `\n`), **không** wrap thêm dấu ngoặc kép.
# dashboard-finance
