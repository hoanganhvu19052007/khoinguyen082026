Bạn là một Senior Frontend Developer chuyên về HTML, CSS, JavaScript thuần (Vanilla JS),
có nhiều năm kinh nghiệm xây dựng landing page chuyển đổi cao (high-conversion) cho các
sản phẩm SaaS/EdTech.

Hãy xây dựng một trang Landing Page hoàn chỉnh (1 file HTML, có thể nhúng CSS/JS trong
cùng file hoặc tách riêng) cho sản phẩm "TalentSync AI" — nền tảng hồ sơ năng lực số
động tích hợp AI, kết nối sinh viên với doanh nghiệp tuyển dụng thông qua xác thực năng
lực và AI Career Mentor.

## Đối tượng người dùng
- Sinh viên/lao động trẻ 18-25 tuổi (nhóm chính, B2C)
- Doanh nghiệp/nhà tuyển dụng (B2B)

## Yêu cầu các Section (theo đúng thứ tự)

1. **Header/Navbar**: Logo "TalentSync AI", menu (Tính năng, Xác thực năng lực, Dành cho
   Doanh nghiệp, Giá), nút "Đăng nhập" và CTA nổi bật "Tạo hồ sơ miễn phí". Sticky khi cuộn.

2. **Hero Section**:
   - Tiêu đề lớn: "Định vị Năng lực – Mở khóa Tương lai với AI"
   - Đoạn mô tả ngắn nhấn mạnh giá trị: minh chứng năng lực thực tế, được xác thực, kết nối
     thực tập/việc làm phù hợp.
   - 2 nút CTA: "Tạo hồ sơ số miễn phí" (chính, màu nổi bật) và "Dành cho Doanh nghiệp
     tuyển dụng" (phụ, outline style).
   - Mockup minh họa bên phải: một khung chat giả lập giữa người dùng và AI Career Mentor,
     dùng JavaScript để tạo hiệu ứng gõ chữ (typewriter effect) cho đoạn hội thoại mẫu:
     User: "Tôi đang học năm 3 CNTT, GPA 3.2, tôi nên thực tập ở đâu?"
     AI: (trả lời gợi ý ngắn gọn, xuất hiện dần theo hiệu ứng gõ chữ)

3. **Metrics Bar**: 3-4 con số uy tín (VD: "10,000+ Hồ sơ đã xác thực", "92% Tỷ lệ kết nối
   thực tập thành công", "50,000+ Minh chứng đã tải lên"). Dùng JavaScript (Intersection
   Observer) để tạo hiệu ứng đếm số tăng dần khi cuộn tới.

4. **Section Tính năng chính**: 3 feature card cho 3 phân hệ:
   - Hồ sơ Năng lực Số Động (thay thế CV truyền thống)
   - AI Career Mentor & Study Roadmap (lộ trình học 6-12 tháng)
   - AI Internship Matching (gợi ý việc làm theo % phù hợp)
   Mỗi card có icon, tiêu đề, mô tả ngắn, hiệu ứng hover nhẹ (nâng lên + đổ bóng).

5. **Section Hệ thống xác thực 5 cấp độ**: Trình bày trực quan 5 huy hiệu (badge) theo
   thứ tự tăng dần độ tin cậy, mỗi huy hiệu có icon khiên (shield) và màu riêng:
   - Xám: Tự khai báo
   - Xanh dương: Đã tải minh chứng
   - Xanh lá: Giảng viên/Mentor xác nhận
   - Tím: Doanh nghiệp xác thực
   - Vàng: Chứng chỉ số Blockchain/Open Badge
   Trình bày dạng timeline ngang hoặc step-list, có mô tả ngắn dưới mỗi badge.

6. **Section Dành cho Doanh nghiệp**: Nền màu khác biệt (vd xanh đậm hoặc navy) để tách
   biệt rõ với phần B2C. Nội dung nhấn mạnh: tìm ứng viên đã xác thực, giảm thời gian sàng
   lọc CV, bộ lọc nâng cao. CTA: "Đăng ký tài khoản Doanh nghiệp".

7. **Section Testimonial/Đánh giá** (tùy chọn, có thể dùng placeholder): 2-3 câu trích dẫn
   ngắn từ sinh viên/doanh nghiệp giả định.

8. **CTA cuối trang**: Nhắc lại lời kêu gọi tạo hồ sơ miễn phí, nổi bật, full-width.

9. **Footer**: Logo, mô tả ngắn, các cột liên kết nhanh (Sản phẩm, Công ty, Hỗ trợ), mạng
   xã hội, và nút chuyển ngôn ngữ VI/EN (chỉ cần UI, không cần xử lý logic thật).

## Yêu cầu kỹ thuật
- Chỉ dùng HTML, CSS, JavaScript thuần, không dùng framework/build tool.
- CSS: dùng CSS Variables cho màu sắc và spacing để dễ tùy biến theme.
- Responsive hoàn toàn: Desktop, Tablet, Mobile (ưu tiên mobile vì sinh viên dùng điện
  thoại để quét QR chia sẻ hồ sơ).
- Có hiệu ứng scroll-reveal nhẹ nhàng (fade-in/slide-up) khi các section xuất hiện trong
  viewport, dùng Intersection Observer API.
- Tối ưu hiệu năng: không dùng thư viện ngoài nặng, animation dùng CSS transition/keyframes
  là chính.

## Yêu cầu thẩm mỹ (Design Direction)
- Phong cách: Minimalist, hiện đại, học thuật, đáng tin cậy.
- Bảng màu chủ đạo: Tông xanh lam (trust, tech) kết hợp trắng làm nền, có thể thêm 1 màu
  nhấn (accent) ấm hơn cho CTA để tạo điểm nhấn chuyển đổi.
- Typography: Font sans-serif hiện đại, phân cấp rõ ràng giữa heading và body text.
- Sử dụng nhiều white space, tránh rối mắt, bố cục dạng lưới (grid) rõ ràng.
- Icon: dùng SVG inline đơn giản (không phụ thuộc icon font ngoài) cho shield badges và
  feature icons.

## Đầu ra mong muốn
Một file HTML hoàn chỉnh, tự chứa (self-contained), có thể mở trực tiếp bằng trình duyệt
mà không cần cài đặt gì thêm, thể hiện đầy đủ các section, hiệu ứng và bảng màu như mô tả
ở trên.