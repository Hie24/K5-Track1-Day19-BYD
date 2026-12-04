# Lab 19 — Nhóm BYD

**Trạng thái:** Thiết kế Chặng 1–3, bộ prototype chung và kịch bản thử nghiệm đã có. Nhóm báo đã thử với hai người học; đã chốt một hướng thay đổi tiếp theo; ghi chép chi tiết từng phiên đang cần bổ sung. [Thành viên](TEAM.md).

## 1. Case

**Case 5 — Ghi chú: Gom việc từ ghi chú**, kế thừa Lab 17. Nhóm hai người đã được chấp thuận; cả nhóm dùng chung bộ A/B/C; theo thông tin Hiếu cung cấp, Hiếu phụ trách prototype 1 và 2, Minh phụ trách prototype 3, và cả hai cùng tham gia điều phối kiểm thử.

## 2. Hypothesis Problem

Khi kết thúc một buổi họp học tập hoặc dự án và chuẩn bị theo dõi phần việc của mình, học viên có ghi chú nội dung cuộc họp gặp khó khăn trong việc nhận biết và đưa các việc cần làm cùng thời hạn vào một danh sách để theo dõi, bởi vì đầu việc, thời hạn và thông tin tham khảo nằm xen trong ghi chú và chưa được chuyển nhất quán sang cách theo dõi, dẫn đến có thể nhớ ra việc muộn so với kế hoạch, mất thời gian tìm lại yêu cầu và giảm thời gian phối hợp hoặc rà soát.

Dấu vết, giới hạn bằng chứng và ẩn số được ghi trong [bản thiết kế](three-option-design-sheet.md). Đây vẫn là giả thuyết, chưa phải kết luận đã được xác thực.

## 3. Three Solution Options

- **A — Người dùng đánh dấu:** tự chọn đoạn và tạo từng việc; không dùng suy luận AI.
- **B — AI theo yêu cầu:** người dùng gọi AI tạo bản nháp, rồi kiểm tra và quyết định.
- **C — AI chủ động:** AI tự tạo đề xuất khi mở ghi chú; người dùng rà soát và quyết định.

Cả ba dùng chung người dùng, tình huống, nhiệm vụ và dữ liệu mẫu. Chi tiết trong [bản thiết kế](three-option-design-sheet.md); đường dẫn bộ prototype chung trong [prototype-link.md](prototype-link.md).

## 4. Đóng góp của từng thành viên

Hiếu cho biết cả hai thành viên đã xác nhận phần đóng góp được nêu dưới đây.

- **Nguyễn Đức Hiếu — 2A202603772:** Tôi phụ trách prototype 1 và 2, sử dụng Codex hỗ trợ xây dựng và điều chỉnh giao diện, thời hạn, nhắc việc và các thao tác kiểm soát. Tôi làm việc với Codex để xây dựng bảng Human–AI và kịch bản kiểm thử, đưa ra các yêu cầu chỉnh sửa, cùng Minh tham gia điều phối thử nghiệm và cung cấp phản hồi tổng hợp.
- **Vũ Đức Minh — 2A202603673:** Phụ trách prototype 3 và cùng tham gia điều phối kiểm thử. Chưa có thông tin chi tiết riêng về đóng góp vào bảng Human–AI và hỗ trợ đồng đội.

## 5. Dữ liệu kiểm thử và bài học

Nhóm báo đã kiểm thử với hai người học; cả hai chọn C. Theo nhóm, lý do liên quan đến gợi ý sắp xếp, làm rõ và quản lý đầu việc, tiết kiệm thời gian. Đây là tóm tắt của nhóm, chưa phải số đo thời gian hay trích dẫn nguyên văn. Theo lời kể của nhóm, người thử 1 tự bấm hết các nút rồi xem và hiểu cách hoạt động; người thử 2 tự bấm các nút chính có kích thước lớn, màu khác. Chưa có thứ tự bấm cụ thể, đối chiếu người thử với từng phiếu hay sự đánh đổi riêng. Cả hai cùng tham gia điều phối; mỗi thành viên tự hoàn thiện ghi chép của mình trong [phiếu Hiếu](prototype-feedback-2A202603772.md) và [phiếu Minh](prototype-feedback-2A202603673.md). Kịch bản chung nằm trong [test-script.md](test-script.md). Next Change được chọn cho vòng sau là đưa các mục thiếu hạn hoặc chưa rõ người phụ trách lên đầu phần rà soát của C, kèm nguồn và thao tác bổ sung. Đây là quyết định dựa trên phản hồi tổng hợp, chưa phải lỗi đã được quan sát. [Bảng tổng hợp](group-feedback-synthesis.md) ghi rõ Still Unproven. Không suy diễn kết quả hoặc tuyên bố xác thực từ số ít phiên thử.

## 6. AI Support Log

Hiếu dùng Codex hỗ trợ đọc tài liệu, soạn thiết kế, dựng prototype, kịch bản và tổng hợp. Hiếu yêu cầu thay đổi giao diện, thêm chọn ngày giờ/nhắc việc, phân biệt B/C và giảm nút; các điều chỉnh được ghi trong [AI Support Log](ai-support-log.md). Chưa có thông tin về việc Minh dùng AI hoặc tự sửa phần nào.












