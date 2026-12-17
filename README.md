# Vote Management

Website Next.js + Supabase để quản lý danh sách địa chỉ email, trạng thái vote và theo dõi GAP thủ công.

## Chức năng
- Đăng nhập quản trị bằng Supabase Auth.
- Dashboard: tổng email, email đã/chưa vote.
- Thêm, tìm kiếm, đổi trạng thái, xóa địa chỉ email.
- Ranking trạng thái tài khoản.
- Thêm các nhà/đội, nhập số vote thủ công, chọn nhà mình.
- Tự tính GAP: vote nhà mình trừ vote nhà đối thủ.
- Lưu lịch sử mỗi lần cập nhật số vote.

> Bảo mật: Không nhập hoặc lưu mật khẩu hộp thư/email. Chỉ lưu địa chỉ email và ghi chú tùy chọn. Không dùng website để tạo tài khoản hàng loạt hoặc tự động thực hiện vote.

## 1. Tạo Supabase
1. Vào https://supabase.com/ và tạo project mới.
2. Mở **SQL Editor** > **New query**.
3. Sao chép toàn bộ nội dung `supabase/schema.sql`, dán vào và nhấn **Run**.
4. Vào **Project Settings > API** (hoặc Connect) lấy:
   - Project URL
   - Publishable/anon key (không dùng service_role key ở trình duyệt).
5. Vào **Authentication > Providers > Email**, bật Email provider.
6. Tạo tài khoản quản trị trong **Authentication > Users > Add user**. Tắt public sign-ups trong phần Auth settings nếu không cần người dùng tự đăng ký.

## 2. Chạy trên máy
Cài Node.js bản LTS từ https://nodejs.org/ . Giải nén project, mở Terminal tại thư mục và chạy:

```bash
npm install
```

Tạo file `.env.local` ở thư mục gốc, theo mẫu:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

Chạy:

```bash
npm run dev
```

Mở http://localhost:3000 và đăng nhập bằng tài khoản admin vừa tạo.

## 3. Đưa lên Vercel
1. Đẩy toàn bộ thư mục project lên GitHub.
2. Vào https://vercel.com/ > Add New > Project, import repository.
3. Framework tự nhận Next.js.
4. Trong **Environment Variables**, thêm hai biến:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
5. Nhấn Deploy. Sau khi deploy, mở domain Vercel và đăng nhập.

## 4. Cách dùng GAP
1. Mở **GAP Vote**.
2. Thêm nhà mình và nhập tổng vote hiện tại.
3. Thêm từng nhà khác cùng số vote hiện tại.
4. Nhấn **Chọn là nhà mình** ở dòng nhà mình.
5. Khi có số liệu mới, sửa số vote rồi nhấn **Lưu số vote**.
6. Website tính GAP và ghi lại lịch sử trong mục **Lịch sử GAP**.

GAP dương: nhà mình đang dẫn. GAP âm: nhà mình đang bị dẫn.

## 5. Lưu ý triển khai
- Đây là bản MVP để quản trị nội bộ. Bảng xếp hạng tài khoản hiện sắp xếp theo trạng thái đã vote/chưa vote; nó không thể tự xác minh lượt vote trên ứng dụng bên ngoài.
- Policy SQL cho phép người dùng đã xác thực truy cập dữ liệu. Vì vậy chỉ tạo tài khoản admin đáng tin cậy và tắt đăng ký công khai. Nếu cần nhiều vai trò quản trị/nhân viên, nên bổ sung bảng phân quyền và policy riêng.
- Không bao giờ đưa `service_role` key vào biến `NEXT_PUBLIC_*` hoặc mã chạy trên trình duyệt.
