[Client]
│ (Gửi currentProductId, token chứa userId)
▼
[RecommendationController]
│
▼
[RecommendationService] ──(Check Role/Status)──> [Module QuanLyChinhSach]
│
├──> Lấy lịch sử mua hàng từ [OrderRepository]
│
├──> (Nhánh A: Có lịch sử) -> Chạy logic gợi ý cá nhân hóa (Collaborative/Content-based)
│
└──> (Nhánh B: Không có lịch sử) -> Chạy logic gợi ý theo sản phẩm đang xem (Item-based/Trending)
│
▼
[ProductRepository] (Truy vấn danh sách Product entity)
│
▼
[Client] (Trả về List<ProductRecommendationDTO>)

[Vai trò]: Đóng vai trò là một Senior Business Analyst chuyên thiết kế tài liệu hệ thống phần mềm (SRS).

[Ngữ cảnh]: Khách hàng của dự án Shop AI đưa ra một yêu cầu thô: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."
Hệ thống Backend được xây dựng theo kiến trúc Spring MVC. Cần lưu ý việc xác thực và lấy trạng thái người dùng phải thông qua module `QuanLyChinhSach`.

[Nhiệm vụ]: Biến yêu cầu thô trên thành một phần tài liệu Đặc tả Yêu cầu Phần mềm (SRS) hoàn chỉnh cho module "Gợi ý sản phẩm thông minh".

[Yêu cầu Định dạng Đầu ra]:
1. **Use Case Description:** Định nghĩa luồng sự kiện (Main flow & Alternative flow), Tiền điều kiện (Pre-conditions).
2. **Functional Requirements (FRs):** Bóc tách thành các gạch đầu dòng yêu cầu chức năng chi tiết, đặc biệt chú trọng logic xử lý "Cold Start" (khi người dùng chưa có lịch sử mua hàng).
3. **Data Dictionary sơ bộ:** Lập bảng mô tả các trường dữ liệu cần thiết cho API Response (ProductRecommendationDTO). Trình bày bằng Markdown Table.

Chỉ xuất ra nội dung tài liệu, không cần giải thích thêm.