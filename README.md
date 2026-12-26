# Gia Sư Online — Brand Kit v1.0.0

> **Tải toàn bộ tài nguyên:** [Gia-Su-Online-Brand-Kit-v1.0.0.zip](Gia-Su-Online-Brand-Kit-v1.0.0.zip) chứa 138 tệp. Giải nén để có thư mục `gst-brand-kit/` với đầy đủ logo, font, token và tài liệu theo cấu trúc bên dưới. Các file PDF, Markdown và logo chính cũng có thể xem riêng ngay tại root repository.

**Ngày phát hành:** 26/12/2026 | **Trạng thái:** Bộ tài nguyên thiết kế sẵn sàng tích hợp thử nghiệm, chờ phê duyệt thương hiệu chính thức.

Đây là bộ nhận diện của nền tảng gia sư AI GST, được chuẩn hóa từ concept đã chọn. Không phụ thuộc hình ảnh raster AI trong các file logo: tất cả logo SVG gồm đường vector, chữ đã outline; PNG được xuất trực tiếp từ SVG.

## Bắt đầu nhanh
1. Đọc `guidelines/GST-Brand-Guidelines.pdf` và `guidelines/GST-INTEGRATION.md`.
2. Website sáng: dùng `logos/svg/gst-horizontal-color.svg`; website tối: `logos/svg/gst-horizontal-white.svg`.
3. Logo marketing có slogan: `logos/svg/gst-horizontal-color-tagline.svg`.
4. Mobile: dùng ảnh PNG trong `app/` và `logos/png/` theo nền, kích cỡ.
5. Dùng CSS/JSON/TypeScript trong `tokens/`; tránh hardcode lại màu.
6. Phải dùng file chuẩn trong bộ này; không cắt logo từ ảnh trong `concept/`.

## Thư mục
| Thư mục | Nội dung |
|---|---|
| logos/svg | 16 logo vector độc lập, không cần font ngoài |
| logos/png | 44 PNG nền trong suốt, nhiều chiều rộng |
| logos/manifest.json | Danh sách tên, biến thể, kích thước xuất |
| app | SVG + PNG icon, favicon SVG/ICO/PNG, biểu tượng vuông và maskable |
| icons | 7 biểu tượng Toán, Vật lý, Hóa học, AI, lộ trình, luyện tập, Liêm Coin |
| graphics | Họa tiết thương hiệu dạng SVG + PNG |
| templates | 4 mẫu SVG có chữ sửa được + PNG xem trước |
| fonts | Manrope Regular/Bold và giấy phép SIL OFL |
| tokens | CSS, JSON, TypeScript, manifest icon tham khảo |
| guidelines | PDF, Markdown, hướng dẫn tích hợp đa nền tảng |
| concept | 3 ảnh tham chiếu do ImageGen tạo, chỉ để tham khảo định hướng |

## Lưu ý
- Tên hiển thị chuẩn là **Gia Sư Online**. GST là mã dự án nội bộ, không dùng thay logo công khai.
- Font concept ban đầu là Be Vietnam Pro; kit v1 sử dụng **Manrope** có hỗ trợ tiếng Việt và kèm font, vì Be Vietnam Pro không có sẵn trong môi trường tạo file. Wordmark đã outline và không được gõ lại.
- File PNG của các logo và icon trong `logos/` là nền trong suốt. App icon vuông và maskable chủ động có nền xanh đặc để hệ điều hành cắt mask; bản rounded có góc trong suốt.
- Không có xác minh đăng ký nhãn hiệu; kiểm tra pháp lý trước khi đăng ký hoặc công bố chính thức.
- Các mẫu tài liệu và mã tích hợp là tài nguyên tham khảo, chưa được áp dụng hay kiểm thử trong repository GST thực tế.
