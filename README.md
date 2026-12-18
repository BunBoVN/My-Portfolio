# Portfolio & Bộ Resume — Phạm Văn Hiếu

Kho lưu trữ trang Portfolio cá nhân (Dark Mode) và **2 phiên bản Resume 1 trang chuẩn ATS (theo mẫu LaTeX)** dành cho đợt thực tập CNTT.

## Cấu trúc thư mục

```text
My CV/
├── index.html             # Trang Portfolio Dark Mode (chạy trực tiếp trên GitHub Pages)
├── resume-dev.pdf         # Bản CV 1: Thực tập sinh Frontend / Full-stack Web & Phần mềm
├── resume-ba.pdf          # Bản CV 2: Thực tập sinh Technical BA / QA & Triển khai Phần mềm
├── README.md              # Hướng dẫn chỉnh sửa và đưa lên GitHub Pages
└── source/
    ├── resume-dev.html    # File nguồn HTML/CSS xuất ra resume-dev.pdf
    ├── resume-ba.html     # File nguồn HTML/CSS xuất ra resume-ba.pdf
    ├── resume-dev.tex     # File nguồn LaTeX (Overleaf - XeLaTeX) bản Dev
    └── resume-ba.tex      # File nguồn LaTeX (Overleaf - XeLaTeX) bản Technical BA/QA
```

## 1. Cách đưa Portfolio + Resume lên mạng miễn phí (GitHub Pages)

1. Vào [github.com/new](https://github.com/new) tạo repository **Public** mới tên **`My-Portfolio`** *(không cần tick Add README)*.
2. Mở PowerShell / Terminal ngay trong thư mục `My CV` này và chạy lần lượt:
   ```powershell
   git init
   git add .
   git commit -m "Initial portfolio and dual ATS resumes"
   git branch -M main
   git remote add origin https://github.com/BunBoVN/My-Portfolio.git
   git push -u origin main
   ```
3. Trên GitHub, vào repo **`My-Portfolio`** → tab **Settings** → mục **Pages** (cột trái):
   - Ở **Build and deployment / Source**, chọn **Deploy from a branch**.
   - Ở **Branch**, chọn **`main`** và thư mục **`/ (root)`** → bấm **Save**.
4. Chờ khoảng 1–2 phút, trang web của bạn sẽ online tại:
   - Portfolio: `https://bunbovn.github.io/My-Portfolio/`
   - Resume (Dev): `https://bunbovn.github.io/My-Portfolio/resume-dev.pdf`
   - Resume (BA/QA): `https://bunbovn.github.io/My-Portfolio/resume-ba.pdf`
5. Gắn link Portfolio này lên phần **Website / Bio** của GitHub (`BunBoVN`) và phần **Featured / Contact Info** của LinkedIn.

## 2. Cách chỉnh sửa Resume khi cần cập nhật sau này

Bạn có **2 cách** rất tiện:

- **Cách nhanh (không cần cài phần mềm):**
  1. Mở `source/resume-dev.html` (hoặc `source/resume-ba.html`) bằng VS Code / Notepad, sửa nội dung cần cập nhật rồi lưu lại.
  2. Mở file `.html` đó bằng Chrome hoặc Microsoft Edge → bấm nút **In / Lưu PDF** (hoặc `Ctrl + P`) → chọn **Save as PDF**, khổ giấy **A4**, bỏ chọn *Headers and footers* → lưu đè lên `resume-dev.pdf` (hoặc `resume-ba.pdf`).
- **Cách dùng Overleaf (LaTeX chuẩn):**
  1. Mở [overleaf.com](https://www.overleaf.com/), tạo dự án mới và dán nội dung file `source/resume-dev.tex` (hoặc `source/resume-ba.tex`).
  2. Vào **Menu** (góc trên bên trái) → mục **Compiler** → đổi sang **`XeLaTeX`** (để hiển thị dấu tiếng Việt đẹp) → bấm **Recompile** và tải PDF.

## 3. Lưu ý nhanh trước khi gửi CV cho nhà tuyển dụng

- **Nộp công ty tuyển Dev (Frontend / Full-stack / Python / .NET):** Gửi file `resume-dev.pdf` + link Portfolio.
- **Nộp công ty tuyển Technical BA / QA / Triển khai:** Gửi file `resume-ba.pdf` + link Portfolio.
- **Chuẩn bị GitHub đồng bộ:**
  - Điền Bio, khu vực (*Đồng Nai / TP.HCM*), email `hieucpham54@gmail.com` và link Portfolio trên trang chủ `github.com/BunBoVN`.
  - Cập nhật lại `README.md` của repo `AWS-Hackathon` thành phần giới thiệu sản phẩm *Take Ownership* thay cho đề bài mẫu của ban tổ chức.
  - Thêm vài ảnh chụp giao diện vào `README.md` của `CRPMovie`.
