# Lab 19 — Thiết kế chung ba phương án

**Nhóm:** BYD · **Case kế thừa:** 5 — Ghi chú: Gom việc từ ghi chú  
**Phạm vi:** Chặng 1–3; tài liệu cơ sở để Hiếu và Minh mỗi người dựng một bộ A/B/C. Đây là bản thiết kế chính thức nhóm sử dụng để xây dựng hai bộ prototype. Các kết luận về hành vi người dùng cần dựa trên kiểm thử thực tế.

## 1. Khóa giả thuyết — Evidence Continuity

### Hypothesis Problem

**Khi** kết thúc một buổi họp học tập hoặc dự án và chuẩn bị theo dõi phần việc của mình (**Situation**), **học viên có ghi chú nội dung cuộc họp** (**User**) gặp khó khăn trong việc **nhận biết và đưa các việc cần làm cùng thời hạn vào một danh sách để theo dõi** (**Job**), bởi vì **đầu việc, thời hạn và thông tin tham khảo nằm xen trong ghi chú và chưa được chuyển nhất quán sang cách theo dõi** (**Barrier**), dẫn đến **có thể nhớ ra việc muộn so với kế hoạch, mất thời gian tìm lại yêu cầu và giảm thời gian phối hợp hoặc rà soát** (**Consequence**).

Đây là một giả thuyết có phạm vi cụ thể, không khẳng định cấu trúc ghi chú là nguyên nhân duy nhất hay mọi người học đều gặp vấn đề này. Việc tạo được danh sách cũng chưa chứng minh người dùng sẽ hoàn thành việc đúng hạn.

### Dấu vết từ Lab 17

- Insight 1, P01: “Sau khi đóng ghi chú thì mình lại không nhớ lại các việc đó cho đến lúc bạn hỏi”. Trong sự kiện này, P01 kể đã ghi việc tổng hợp khảo sát cùng nội dung họp; sau khi được nhắc, họ ước lượng mất khoảng 15 phút để xác định đủ yêu cầu và mở dữ liệu. Nhóm vẫn nộp đúng hạn nhưng có ít thời gian góp ý hơn. Đây là lời kể về một sự kiện, không phải quan sát trực tiếp hay bằng chứng phổ biến.
- Insight 2, P01: “Lần đó mình nhớ việc và biết deadline nhưng đã tính thiếu mất thời gian cần làm”. Sự kiện này ủng hộ cách giải thích cạnh tranh: nhận biết việc chưa đủ để bảo đảm hoàn thành đúng hạn.
- Insight 3, P02: lời kể về ghi nhầm hoặc viết tắt rồi đọc lại không hiểu gợi ý rằng ngữ cảnh có thể không đủ; chưa có sự kiện hậu quả cụ thể để khẳng định mức độ vấn đề. P02 cũng chủ động lập kế hoạch cuối ngày, nên không mặc định người dùng không tự rà soát.

Nguồn: Insight Summary và hai bản ghi chép phỏng vấn trong bộ tài liệu Lab 17 của nhóm. Các câu trích là từ transcript; Lab 17 ghi rõ chưa đối chiếu độc lập với âm thanh.

### Ẩn số cần thử

Trong cùng một ghi chú, người dùng có tự nhận biết, kiểm tra và điều chỉnh các đầu việc và thông tin thời hạn khi dùng ba cách phân quyền khác nhau không? Họ chấp nhận đánh đổi công sức rà soát lấy mức chủ động nào? Đặc biệt, họ xử lý một thời hạn chưa được nêu rõ ra sao?

Thử nghiệm ngắn chỉ có thể cho thấy hành vi trong tình huống mẫu và điểm tắc luồng; chưa chứng minh hiệu quả dài hạn, mức phổ biến của vấn đề hay nhu cầu thị trường.

**Gate 1:** Đã nêu đủ năm thành tố, có dấu vết Lab 17 và ẩn số kiểm thử; bản giả thuyết này là điểm tựa thống nhất cho cả hai bộ prototype.

## 2. Chọn ba Solution Options — Meaningful Options

### Nguồn kế thừa và lựa chọn

Từ Solution Parking Lot Lab 17, nhóm dùng các hướng: đánh dấu thủ công một đoạn thành đầu việc, nhận diện đầu việc/thời hạn để chờ xác nhận, và hỏi làm rõ nội dung hoặc thời hạn thiếu ngữ cảnh. Hai phương án B/C cùng dùng hướng nhận diện nhưng khác **điểm kích hoạt, phạm vi AI chủ động và trình tự rà soát**. Không cần tạo thêm một danh sách ý tưởng mới.

### Comparison Contract — phần giữ nguyên

| Thành tố | Quyết định chung cho cả A/B/C và hai bộ prototype |
| --- | --- |
| Target user | Sinh viên/học viên ghi nội dung họp học tập hoặc dự án và cần theo dõi phần việc của mình. |
| Situation | Vừa kết thúc buổi họp nhóm; đang đọc lại một ghi chú gồm việc của mình, việc của người khác và thông tin tham khảo. |
| Task | Từ ghi chú mẫu, chuẩn bị một danh sách các việc của mình cần theo dõi cùng thông tin thời hạn có thể xác định, xử lý phần chưa rõ theo cách mình thấy phù hợp. |
| Desired outcome | Một danh sách để người dùng xem và chỉnh sửa, thể hiện đúng những việc họ quyết định theo dõi; thời hạn chưa rõ được để trống hoặc đánh dấu cần làm rõ. Không yêu cầu gửi đi hay đặt nhắc thật. |
| Content / data fixture | Cùng một ghi chú tổng hợp giả lập bên dưới; cùng vai người dùng là An; cùng ngày bối cảnh. |
| Màn hình và UI chung | Cùng màn hình bối cảnh, nội dung, thứ tự thông tin, nhãn điều hướng chung và bộ thành phần/màu sắc; dùng cùng chuẩn kết quả, mức hoàn thiện và cách reset. Khác biệt chính nằm ở tương tác then chốt. |

### Dữ liệu mẫu chung — tổng hợp giả lập

**Bối cảnh:** An vừa họp nhóm dự án vào thứ Hai, ngày 12/10/2026. An đang đọc lại ghi chú dưới đây để chuẩn bị theo dõi việc của mình. Nội dung này là dữ liệu tổng hợp cho prototype, không phải ghi chú hay lời nói thật của người tham gia Lab 17.

> **Họp nhóm dự án — 12/10**
>
> - An tổng hợp kết quả khảo sát, gửi cho nhóm trước 23:00 thứ Năm 15/10. Link dữ liệu: `khaosat-nhom.example/ket-qua` (liên kết giả lập).
> - Bình hoàn thiện bố cục slide sau khi nhận số liệu.
> - Cô góp ý phần nhận xét cần so sánh hai nhóm câu trả lời; ý tưởng dùng biểu đồ cột.
> - An kiểm tra lại nguồn số liệu để bổ sung vào phần nhận xét. Chưa chốt thời hạn.
> - Nhóm sẽ trao đổi tiếp về cách trình bày trong buổi họp tới; chưa phân công ai chuẩn bị.

**Các điểm cần giữ đúng khi mô phỏng:** Có hai việc được giao cho An; chỉ việc tổng hợp khảo sát có hạn cụ thể. Việc của Bình, góp ý và nội dung chưa phân công không mặc nhiên là việc của An. AI không được tự tạo hạn cho việc kiểm tra nguồn. Đây là căn cứ để thiết kế phản hồi giả lập, không phải đáp án bắt buộc áp đặt lên tester; nếu tester chọn khác, ghi nhận hành vi và lý do.

### Các biến khác nhau

| Tiêu chí | A — Người dùng đánh dấu | B — AI phác thảo theo yêu cầu | C — AI chủ động đề xuất |
| --- | --- | --- | --- |
| Solution mechanism | Người dùng chọn đoạn và tự tạo từng việc từ ghi chú; không suy luận tự động. | Người dùng gọi AI phân tích toàn bộ ghi chú; AI tạo bản nháp để cùng rà soát từng mục. | Khi vào bước tương tác, AI mô phỏng tự phân tích ghi chú và đưa danh sách đề xuất cùng điểm cần chú ý, chờ người dùng duyệt. |
| User action | Tự chọn nội dung, nhập hoặc sửa tên việc và hạn, thêm vào danh sách. | Chủ động gọi AI; xem nguồn, sửa, bỏ hoặc giữ mục; quyết định danh sách cuối. | Xem đề xuất chủ động và cảnh báo; kiểm tra, sửa, bỏ hoặc giữ mục; quyết định danh sách cuối. |
| AI action | Không có AI suy luận; giao diện cho phép làm thủ công. | Chỉ tạo gợi ý sau yêu cầu; gắn đoạn nguồn và đánh dấu hạn chưa rõ. | Tự tạo gợi ý khi tới bước tương tác; gắn đoạn nguồn và đánh dấu hạn chưa rõ. Không tự lưu hay gửi. |
| Trigger | Người dùng bắt đầu đánh dấu/tạo việc; không có trigger AI. | Người dùng bấm yêu cầu phân tích. | Chuyển vào bước tương tác kích hoạt phân tích mô phỏng. |
| Primary trade-off | Kiểm soát trực tiếp, không phụ thuộc suy đoán; tốn công đọc và nhập, có thể bỏ sót. | Giảm công trích xuất, người dùng chủ động lúc gọi; vẫn cần rà soát và có thể bỏ sót hoặc hiểu sai. | Ít thao tác khởi động; tăng nguy cơ tin hoặc bỏ qua đề xuất tự xuất hiện và giảm cảm giác chủ động. |

### Distance Check

- **A khác B:** A yêu cầu người dùng tự xác định và tạo việc; B để AI tạo bản nháp sau khi người dùng yêu cầu.
- **B khác C:** B chỉ phân tích khi được gọi; C chủ động phân tích khi vào bước tương tác và đưa đề xuất trước. Hai phương án cùng giữ người dùng quyết định kết quả, nhưng khác thời điểm hệ thống can thiệp và cách người dùng khởi đầu.
- **A khác C:** A không dùng suy luận AI và người dùng tự tạo việc; C chủ động đưa danh sách suy luận để người dùng giám sát và sửa.

**Gate 2:** Ba phương án cùng giải một nhiệm vụ nhưng khác cách tạo danh sách và phân quyền. B/C có cùng loại đầu ra, nên khi dựng cần thể hiện rõ sự khác biệt về trigger và trình tự tương tác; không chỉ đổi nhãn nút.

## 3. Human–AI Design Pass — Human Control

### Điểm tương tác then chốt

Từ cùng ghi chú, người dùng tạo hoặc rà soát danh sách việc của An, đặc biệt khi một việc không có thời hạn. Cả ba dừng ở kết quả do người dùng quyết định; không thực sự gửi thông báo, cập nhật lịch hay gọi mô hình.

| Trụ cột | A — Người dùng đánh dấu | B — AI theo yêu cầu | C — AI chủ động |
| --- | --- | --- | --- |
| **Expectation** | Ghi rõ “Bạn tự chọn và tạo việc từ ghi chú”; không hứa AI tự tìm việc. Người dùng thấy nội dung gốc cạnh vùng tạo việc. | Trước khi gọi, ghi rõ AI sẽ đề xuất việc từ ghi chú và có thể bỏ sót/hiểu sai; không tự đặt hạn. | Trước hoặc ngay tại bước phân tích, nói rõ hệ thống đang tự tạo đề xuất từ ghi chú, có thể sai và chưa lưu; cho phép dừng hoặc bỏ qua. |
| **Role & Agency: Act / Ask / Don’t Act** | **Act:** giao diện hiển thị ghi chú và lưu tạm thao tác trong prototype. **Ask:** người dùng chủ động thêm hoặc xác nhận mục. **Don’t Act:** không tự suy đoán việc/hạn hay đặt nhắc. | **Act:** sau yêu cầu, AI mô phỏng tạo bản nháp. **Ask:** hỏi người dùng trước khi chấp nhận danh sách; mục thiếu hạn chờ người dùng tự quyết định. **Don’t Act:** không tự gửi, đặt lịch hoặc khẳng định hạn không có nguồn. | **Act:** tự tạo bản nháp tạm khi vào bước tương tác. **Ask:** yêu cầu xác nhận trước khi lưu kết quả mô phỏng. **Don’t Act:** không tự gửi, đặt lịch hoặc tự điền hạn không có căn cứ. |
| **Evidence & Uncertainty** | Khi chọn đoạn, giữ đoạn nguồn hoặc cho mở lại ghi chú; nhãn “chưa có thời hạn” nếu người dùng để trống. Không gán độ tin cậy AI. | Mỗi đề xuất liên kết đến đúng đoạn nguồn; mục kiểm tra nguồn hiển thị “Chưa có thời hạn trong ghi chú — cần làm rõ”, không tạo con số độ tin cậy giả. | Như B: từng mục dẫn tới đoạn nguồn; mục chưa rõ có cảnh báo dễ thấy ngay trong danh sách tự xuất hiện. |
| **Control & Recovery** | Sửa/xóa từng mục, quay lại ghi chú và hoàn tác thao tác gần nhất; dữ liệu gốc được giữ. | Xem trước, sửa hoặc bỏ từng gợi ý; hủy tạo bản nháp/dừng mô phỏng nếu đang xử lý; hoàn tác và chuyển sang tạo thủ công với ghi chú gốc còn nguyên. | Có nút dừng/bỏ qua phân tích, sửa hoặc từ chối từng mục, hoàn tác và chuyển sang tạo thủ công; ghi chú gốc còn nguyên. |

**Chi phí nếu sai:** Bỏ sót hoặc gán sai người phụ trách có thể khiến người dùng theo dõi sai việc; bịa hạn có thể làm họ lập kế hoạch sai. Để lỗi có thể nhận ra, kết quả phải hiển thị nguồn và trạng thái thiếu hạn ngay tại mục liên quan. Prototype chỉ mô phỏng kết quả: không được tạo cảm giác hệ thống đã đặt lịch, gửi việc hay xác minh dữ liệu bên ngoài.

**Fallback chung:** người dùng có thể quay về ghi chú gốc và tự tạo/sửa danh sách mà không mất nội dung đang có. Mỗi bộ cần nút reset rõ ràng để trở về bối cảnh ban đầu cho lượt thử tiếp theo. Với xử lý mô phỏng tức thời, không nên trình bày nút Stop giả không có tác dụng: hoặc tạo trạng thái đang xử lý có thể dừng thật trong prototype, hoặc dùng đường “Bỏ qua đề xuất / Làm thủ công” hoạt động được.

**Feedback & Data Check:** Phạm vi này không có like/dislike, học sở thích, tài khoản hay lưu dữ liệu cá nhân. Nếu bổ sung sau, phải giải thích phản hồi tác động ở đâu và cách rút quyền/xóa dữ liệu.

**Gate 3:** Thiết kế đã mô tả bốn trụ cột và đường phục hồi cho cả ba phương án. Gate chỉ thực sự được kiểm tra khi các điều khiển hoạt động trong từng prototype.

## 4. Quy định triển khai đã chốt

1. Hai thành viên sử dụng tài liệu và dữ liệu mẫu đã chốt; mỗi người tự dựng một bộ A/B/C theo cùng hợp đồng.
2. Mỗi option có 2–3 trạng thái: bối cảnh chung → tương tác then chốt → kết quả/người dùng quyết định. Kết quả mô phỏng phải nhất quán với ghi chú; có thể cho người dùng sửa tự do.
3. Hai thành viên thử chéo, kiểm tra đường nguồn, cảnh báo thiếu hạn, chỉnh sửa, từ chối, phục hồi và reset. Ghi chú điều phối ở ngoài màn hình tester.
4. Kiểm thử thực tế và Feedback Notes là công việc sau; không suy ra phản hồi hoặc Next Change từ tài liệu thiết kế này.



