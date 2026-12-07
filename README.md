# 🎲 Gọi Tên Thần Tốc

App web gọi tên học sinh ngẫu nhiên cho lớp học — **không gọi trùng tên trong một vòng**, có 6 trò chơi: Vòng quay may mắn, Tên chạy tốc độ, Máy slot, Lật thẻ bí mật, Mở hộp quà và Bóng bay may mắn.

Toàn bộ app nằm trong **1 file `index.html` duy nhất** (không thư viện ngoài, không cần build), chạy offline bằng double-click hoặc deploy lên Vercel đều được.

## Tính năng chính

- **Không gọi trùng**: mỗi học sinh chỉ được gọi tối đa 1 lần trong 1 vòng; tên đã gọi bị loại khỏi vòng ngay lập tức. Lịch sử lưu trong localStorage — tắt mở lại vẫn giữ, không gọi lại từ đầu.
- 2 danh sách trực quan: "Sắp tới lượt" và "Đã gọi" (bấm vào tên đã gọi để đưa học sinh trở lại vòng chờ, ví dụ khi bạn ấy vắng mặt).
- Lưu nhiều lớp (10E, 11A, 11C...), nạp danh sách bằng cách dán text hoặc file .txt (mỗi dòng 1 tên).
- Chọn 1–5 học sinh mỗi lượt ở 3 trò quay/chạy/slot; âm thanh tự sinh bằng WebAudio (không cần file nhạc); pháo giấy khi công bố kết quả; nút toàn màn hình cho máy chiếu.

## Chạy thử tại máy

Mở file `index.html` bằng trình duyệt (Chrome/Edge) là dùng ngay. App có sẵn "Lớp mẫu demo" 20 học sinh để thử.

## Đẩy lên GitHub

1. Vào [github.com](https://github.com) → **New repository** → đặt tên, ví dụ `goi-ten-than-toc` → Create.
2. Chọn **uploading an existing file**, kéo thả 2 file `index.html` và `README.md` vào → **Commit changes**.
   (Hoặc dùng git: `git init` → `git add .` → `git commit -m "Goi Ten Than Toc"` → `git remote add origin <link-repo>` → `git push -u origin main`.)

> ⚠️ Repo ở chế độ Public thì **không** đưa danh sách học sinh thật vào code. App đã chỉ nhúng sẵn lớp mẫu hư cấu — danh sách thật nạp trực tiếp trong app khi dùng (lưu trên trình duyệt của máy đó).

## Deploy qua Vercel

1. Vào [vercel.com](https://vercel.com) → đăng nhập bằng GitHub → **Add New… → Project**.
2. Chọn repo `goi-ten-than-toc` → **Import**.
3. Ở màn hình cấu hình: **Framework Preset** chọn **Other**, để trống Build Command và Output Directory (app tĩnh, không cần build) → **Deploy**.
4. Sau ~30 giây Vercel cấp link dạng `https://goi-ten-than-toc.vercel.app` — mở link là dùng, chia sẻ cho đồng nghiệp thoải mái.

Mỗi lần muốn cập nhật app: sửa file `index.html`, đẩy bản mới lên GitHub — Vercel tự deploy lại bản mới.

## Lưu ý về dữ liệu

Danh sách lớp và lịch sử đã gọi được lưu bằng **localStorage trên trình duyệt của từng máy**: mở app trên máy nào thì dữ liệu nằm ở máy đó, không đồng bộ giữa các máy và không gửi lên máy chủ nào.
