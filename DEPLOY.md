# Hướng Dẫn Deploy Web Application Paginis

## Tổng Quan
Đây là một **static website** (website tĩnh), không cần backend hay build process phức tạp. Bạn có thể deploy lên nhiều nền tảng miễn phí.

---

## Phương Án 1: Netlify (Khuyến Nghị - Dễ Nhất) ⭐

### Cách 1: Deploy bằng Drag & Drop (Nhanh nhất)
1. Truy cập: https://app.netlify.com/drop
2. Đăng nhập bằng GitHub/GitLab/Bitbucket hoặc Email
3. Kéo thả toàn bộ folder `Paginis` vào vùng drop
4. Đợi vài giây → Website đã được deploy!
5. Netlify sẽ cung cấp URL dạng: `https://random-name-123.netlify.app`

### Cách 2: Deploy bằng GitHub
1. Đẩy code lên GitHub repository
2. Truy cập: https://app.netlify.com
3. Click "Add new site" → "Import an existing project"
4. Chọn GitHub và chọn repository của bạn
5. Cấu hình:
   - **Build command:** (để trống - không cần build)
   - **Publish directory:** `/` (root folder)
6. Click "Deploy site"

### Ưu điểm:
- ✅ Miễn phí
- ✅ HTTPS tự động
- ✅ Custom domain miễn phí
- ✅ Deploy tự động khi push code lên GitHub
- ✅ CDN toàn cầu (nhanh)

---

## Phương Án 2: Vercel (Rất Nhanh)

### Cách Deploy:
1. Truy cập: https://vercel.com
2. Đăng nhập bằng GitHub
3. Click "Add New Project"
4. Import GitHub repository hoặc upload folder
5. Cấu hình:
   - **Framework Preset:** Other
   - **Root Directory:** `./`
   - **Build Command:** (để trống)
   - **Output Directory:** `./`
6. Click "Deploy"

### Ưu điểm:
- ✅ Miễn phí
- ✅ Rất nhanh
- ✅ HTTPS tự động
- ✅ Custom domain miễn phí
- ✅ Deploy tự động

---

## Phương Án 3: GitHub Pages (Miễn Phí, Tích Hợp GitHub)

### Cách Deploy:
1. Đẩy code lên GitHub repository
2. Vào repository → Settings → Pages
3. Trong "Source", chọn branch `main` (hoặc `master`)
4. Chọn folder `/ (root)`
5. Click "Save"
6. Đợi vài phút → Website sẽ có tại: `https://username.github.io/repository-name`

### Lưu ý:
- Nếu đường dẫn file dùng `/assets/...` thì cần đảm bảo repository name đúng
- Hoặc đổi tất cả đường dẫn thành relative paths

### Ưu điểm:
- ✅ Miễn phí hoàn toàn
- ✅ Tích hợp với GitHub
- ✅ HTTPS tự động

---

## Phương Án 4: Surge.sh (Command Line - Nhanh)

### Cách Deploy:
1. Cài đặt Surge (cần Node.js):
   ```bash
   npm install -g surge
   ```

2. Trong folder `Paginis`, chạy:
   ```bash
   surge
   ```

3. Làm theo hướng dẫn:
   - Nhập email và password (tạo tài khoản mới nếu chưa có)
   - Chọn domain (hoặc để Surge tự tạo)
   - Xác nhận → Xong!

### Ưu điểm:
- ✅ Miễn phí
- ✅ Rất nhanh (chỉ vài giây)
- ✅ Custom domain miễn phí
- ✅ HTTPS tự động

---

## Phương Án 5: Firebase Hosting (Của Google)

### Cách Deploy:
1. Cài đặt Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```

2. Đăng nhập:
   ```bash
   firebase login
   ```

3. Khởi tạo project:
   ```bash
   firebase init hosting
   ```
   - Chọn "Use an existing project" hoặc tạo mới
   - **Public directory:** `./`
   - **Single-page app:** No
   - **Automatic builds:** No

4. Deploy:
   ```bash
   firebase deploy --only hosting
   ```

### Ưu điểm:
- ✅ Miễn phí
- ✅ Tích hợp với các dịch vụ Google
- ✅ CDN toàn cầu

---

## Kiểm Tra Sau Khi Deploy

1. **Kiểm tra PDF load được không:**
   - Mở website đã deploy
   - Xem PDF `spst.pdf` có hiển thị không
   - Kiểm tra console browser (F12) xem có lỗi không

2. **Kiểm tra đường dẫn file:**
   - Đảm bảo tất cả file CSS, JS, images load được
   - Kiểm tra file PDF trong `/assets/spst.pdf`

3. **Kiểm tra tính năng:**
   - Lật trang sách hoạt động không
   - Trang cuối (trang 13) có tự động đóng sau 15 giây không
   - UI đã ẩn các nút GitHub, Themes, Control Panel chưa

---

## Xử Lý Lỗi Thường Gặp

### Lỗi: PDF không load được
- **Nguyên nhân:** CORS hoặc đường dẫn sai
- **Giải pháp:** Đảm bảo PDF nằm trong folder `assets/` và đường dẫn là `/assets/spst.pdf`

### Lỗi: CSS/JS không load
- **Nguyên nhân:** Đường dẫn file sai
- **Giải pháp:** Kiểm tra tất cả đường dẫn trong `index.html` phải là relative paths (không có `/` ở đầu) hoặc absolute paths đúng

### Lỗi: 404 Not Found
- **Nguyên nhân:** File không tồn tại hoặc đường dẫn sai
- **Giải pháp:** Kiểm tra lại cấu trúc folder và đường dẫn

---

## Khuyến Nghị

**Cho người mới bắt đầu:** Dùng **Netlify Drag & Drop** (Phương án 1 - Cách 1)
- Đơn giản nhất
- Không cần cài đặt gì
- Chỉ cần kéo thả folder

**Cho developer:** Dùng **Vercel** hoặc **Netlify + GitHub**
- Tích hợp với Git
- Deploy tự động khi push code
- Dễ quản lý version

---

## Liên Kết Nhanh

- **Netlify:** https://app.netlify.com
- **Vercel:** https://vercel.com
- **GitHub Pages:** https://pages.github.com
- **Surge.sh:** https://surge.sh
- **Firebase:** https://firebase.google.com

---

## Hỗ Trợ

Nếu gặp vấn đề khi deploy, kiểm tra:
1. Console browser (F12) để xem lỗi JavaScript
2. Network tab để xem file nào không load được
3. Đảm bảo tất cả file trong folder `Paginis` đã được upload đầy đủ

