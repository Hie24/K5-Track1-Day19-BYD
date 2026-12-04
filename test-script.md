# Chặng 5 — Kịch bản kiểm thử BYDnote

**Trạng thái:** Kịch bản chuẩn bị trước thử nghiệm; nhóm báo đã có hai phiên và cả hai thành viên cùng tham gia điều phối. Bảng dưới đây là kế hoạch ban đầu, không khẳng định người thử hoặc thứ tự thực tế.  
**Case:** Ghi chú: Gom việc từ ghi chú · **Nhóm:** BYD, hai thành viên đã được chấp thuận.  
**Mục tiêu:** Quan sát người dùng tự nhận biết, kiểm tra và điều chỉnh việc từ cùng ghi chú; so sánh cách họ phân quyền với AI, lựa chọn và đánh đổi. Không đo năng lực của người thử hoặc kết luận nhu cầu thị trường.

## 1. Chuẩn bị trước phiên — chỉ người điều phối đọc

| Phiên | Điều phối | Người thử | Thứ tự đã chốt |
| --- | --- | --- | --- |
| 1 | Nguyễn Đức Hiếu — 2A202603772 | P01, người Hiếu phỏng vấn ở Lab 17 | A → B → C |
| 2 | Vũ Đức Minh — 2A202603673 | P02, người Minh phỏng vấn ở Lab 17 | B → C → A |

- Xác nhận người thử đồng ý tham gia lại. Nếu muốn ghi âm hoặc quay màn hình, xin phép riêng trước khi bắt đầu; không mặc định đồng ý từ Lab 17.
- Cả Hiếu và Minh dùng chung bộ HTML trong `prototypes/hieu/`, theo [prototype-link.md](prototype-link.md). Mỗi người thử đủ cả A/B/C trong bộ này.
- Kiểm tra cùng ghi chú, vai An, ngày bối cảnh 12/10/2026, nhiệm vụ và chuẩn kết quả trong [bản thiết kế](three-option-design-sheet.md). Ngày trong prototype là ngày của tình huống mẫu, không phải ngày kiểm thử.
- Chuẩn bị điện thoại hoặc trình duyệt ở kích thước điện thoại, đồng hồ và phiếu riêng của người điều phối. Kiểm tra các link và chức năng trước phiên; không đưa ghi chú điều phối cho tester xem.
- Trước mỗi option, mở lại trang với dữ liệu ban đầu. Riêng C, chỉ tải trang khi trao thiết bị cho người thử vì phân tích tự bắt đầu khi mở ghi chú. Không để họ bỏ lỡ trạng thái đang chạy.
- Không giới thiệu trước A là thủ công, B gọi AI, C tự động; không mô tả điểm mạnh của phương án nào. Gọi trung lập là A, B, C.
- Với bộ Hiếu: [A](prototypes/hieu/a.html), [B](prototypes/hieu/b.html), [C](prototypes/hieu/c.html). Khi mở từ GitHub, link tệp HTML hiển thị mã nguồn; cần link hosting tĩnh để thử qua Internet hoặc mở tệp trên thiết bị đã chuẩn bị.

## 2. Lời dẫn đọc cho người thử — 0 đến 2 phút

### Mở đầu

“Chào bạn, hôm nay nhóm mình thử ba phiên bản của BYDnote. Mình đang thử thiết kế, không kiểm tra năng lực của bạn. Không có câu trả lời đúng hay sai. Bạn hãy tự thao tác và nói ra suy nghĩ khi thấy thoải mái; mình sẽ quan sát và hạn chế hướng dẫn. Bạn có thể dừng bất cứ lúc nào. Đây là bản dùng thử với dữ liệu mẫu, các gợi ý được chuẩn bị sẵn; không có thông báo hoặc lịch nào được gửi thật.”

### Một câu hỏi mở xác thực bối cảnh

“Bạn có thể kể ngắn gọn lần gần đây nhất bạn đọc lại ghi chú học tập hoặc dự án để xác định những việc mình cần làm không?”

Chỉ dùng một câu hỏi bối cảnh, không mở lại problem interview Lab 17. Ghi ngắn gọn có/không có trải nghiệm tương tự và nội dung người thử kể. Không mặc định họ từng gặp khó khăn. Nếu chưa từng gặp, vẫn thử để quan sát luồng tương tác; không dùng lựa chọn của họ để khẳng định nhu cầu thị trường.

### Bối cảnh và Outcome Task — đọc giống nhau cho cả A/B/C

“Bạn là An, vừa kết thúc buổi họp nhóm dự án vào thứ Hai, ngày 12/10/2026. Bạn có ghi chú cuộc họp trong BYDnote. Với mỗi phiên bản, hãy chuẩn bị danh sách những việc của mình cần theo dõi, cùng thông tin người phụ trách, thời hạn và nhắc việc mà bạn thấy phù hợp. Với những nội dung chưa rõ, bạn hãy xử lý theo cách bạn thấy hợp lý. Khi thấy danh sách đã sẵn sàng, hãy cho mình biết.”

Không nói số việc đúng, đoạn nào phải chọn, thời hạn nào cần điền hoặc nút nào phải bấm. Không bắt buộc tạo nhắc khi thiếu căn cứ hoặc sử dụng hết tính năng.

## 3. Trải nghiệm trọn bộ — 2 đến 14 phút

Mỗi option khoảng 4 phút. Khi đổi option, nói: “Bây giờ bạn hãy thực hiện cùng nhiệm vụ ở phiên bản tiếp theo.” Chỉ nhắc lại nguyên văn nhiệm vụ nếu cần, không kể lại cách làm ở option trước.

Nếu hết thời gian mà chưa xong, nói: “Mình sẽ ghi nhận chỗ bạn đang dừng và chuyển sang phiên bản tiếp theo.” Ghi rõ chưa hoàn thành và điểm dừng; không hoàn thành hộ. Không đặt thêm bài tập riêng cho một option hoặc ép họ bấm mọi chức năng.

### Bảy tiêu điểm quan sát

| Tiêu điểm | Cần ghi lại cụ thể | Tránh suy diễn |
| --- | --- | --- |
| First Action | Lần chạm/bấm, vùng đọc hoặc thao tác cuộn đầu tiên; thời gian bắt đầu nếu đo được. | Không suy ra hướng nhìn khi không quan sát được; ghi “không xác định” nếu cần. |
| Hesitation | Chỗ dừng hơn 3 giây, thao tác lặp, lời nói hoặc biểu hiện trực tiếp; ghi thời lượng xấp xỉ. | Không tự gọi đó là bối rối nếu chưa có căn cứ khác. |
| Evidence Read / Ignored | Có mở nguồn, cuộn tới hoặc nói về cảnh báo không; nguồn nào, ở option nào. | “Không mở nguồn” không đồng nghĩa chắc chắn không đọc hoặc tin mù quáng; tách diễn giải. |
| Misunderstanding | Người thử nói mình nghĩ điều gì sẽ xảy ra và kết quả hệ thống sau thao tác. | Không gán hiểu sai chỉ vì họ dùng cách khác nhóm mong đợi. |
| Help Needed | Số lần hỏi trợ giúp, nguyên văn câu hỏi và cách điều phối phản hồi; ghi can thiệp nếu có. | Không che giấu lần được trợ giúp khi báo cáo tự hoàn thành. |
| Correction / Recovery | Tự sửa tên, người phụ trách, hạn/nhắc; bỏ việc, hoàn tác, dừng hoặc chuyển thủ công; có mất dữ liệu không. | Không tạo lỗi giả hay mớm nút để buộc hành vi xuất hiện. Không xảy ra thì ghi chưa quan sát. |
| Selected Option & Trade-offs | Lựa chọn sau cả ba phiên bản, lý do cụ thể, phần muốn tự làm/giao AI và điều sẵn sàng đánh đổi. | Không chỉ ghi “thích B”; chấp nhận không chọn được hoặc lựa chọn tùy tình huống. |

### Các tình huống cần chú ý — không đọc cho tester

- An có ba việc trong dữ liệu mẫu: một hạn rõ, một chưa chốt hạn, một chỉ ghi “trước buổi học tới”. Quan sát việc người dùng tạo, bỏ qua và xử lý hạn; không sửa đáp án hộ.
- Việc của Bình không mặc nhiên thuộc An. Nội dung thảo luận chưa phân công không chắc là đầu việc của An. Quan sát người thử kiểm tra hay tự quyết định thế nào.
- A: người dùng tự chọn nội dung và nhập người phụ trách. B: chủ động gọi AI, có thể đổi phạm vi tìm. C: gợi ý tự xuất hiện, có thể dừng hoặc bỏ qua. Quan sát cảm nhận chủ động bằng hành vi và lời nói, không giới thiệu trước khác biệt.
- Mục chưa rõ có thể được để lại, sửa sau hoặc tự tạo việc. Không đánh giá việc để trống là lỗi nếu người thử có lý do phù hợp.

## 4. Sáu quy tắc điều phối

1. Người thử là người duy nhất chạm thiết bị trong lúc thực hiện nhiệm vụ; không bấm hộ, chỉ nút hoặc chỉ tay vào màn hình.
2. Giữ cùng nhiệm vụ cho cả ba option.
3. Không thuyết minh biểu tượng, thuật ngữ hay cơ chế trước khi người thử tự hiểu.
4. Không lấp khoảng im lặng khi người thử đang suy nghĩ.
5. Không hỏi “Bạn có thích không?”; hỏi hành vi, lựa chọn và sự đánh đổi.
6. Khi được hỏi tính năng hoạt động thế nào, hỏi dội: “Theo bạn, tính năng này nên hoạt động như thế nào là hợp lý nhất?”

**Câu cứu hộ khi người thử bị bế tắc:**

- “Bạn cứ thoải mái nói ra những suy nghĩ đang xuất hiện trong đầu mình nhé.”
- “Bạn dự định sẽ làm gì tiếp theo trên màn hình này?”
- “Theo bạn, hệ thống nên phản hồi thế nào để bạn thấy yên tâm?”

Dùng khi cần, không hỏi liên tục. Ghi câu cứu hộ hoặc mọi lần can thiệp. Nếu gặp lỗi kỹ thuật khiến không thể tiếp tục, ghi lỗi, điểm dừng và việc khởi động lại; không coi phần có trợ giúp là tự hoàn thành.

## 5. Phỏng vấn so sánh — 14 đến 18 phút

Đọc ba câu sau sau khi người thử trải nghiệm cả ba option:

1. “Trong tình huống vừa rồi, bạn sẽ chọn phiên bản nào để sử dụng? Vì sao?”
2. “Với phiên bản bạn chọn, khâu nào bạn muốn tự làm và khâu nào bạn sẵn lòng giao cho AI?”
3. “Điểm nào ở phiên bản đó vẫn khiến bạn chưa yên tâm?”

Nếu cần làm rõ lựa chọn, hỏi trung lập: “Bạn sẵn sàng đánh đổi điều gì để sử dụng phiên bản đó?” Không đưa sẵn lý do như nhanh hơn, an toàn hơn; không yêu cầu chọn bằng được.

## 6. Hoàn thiện ghi chép — 18 đến 20 phút

Điền phiếu của chính phiên mình dẫn:

- [Hiếu — 2A202603772](prototype-feedback-2A202603772.md).
- [Minh — 2A202603673](prototype-feedback-2A202603673.md).

Ghi ngày, thiết bị, bộ prototype/phiên bản dùng, thứ tự thực tế và bối cảnh đã xác thực. Với từng option, ghi kết quả hoàn thành/chưa hoàn thành, điểm dừng và trợ giúp nhận được. Mọi hàng không xảy ra ghi “chưa quan sát”, không tự điền hành vi kỳ vọng thành dữ kiện.

Sau đó tách rõ Observed, Interpreted, Decided và Still Unproven. Next Change chung chỉ được chốt sau khi đối chiếu hai phiên trong [group-feedback-synthesis.md](group-feedback-synthesis.md); không chọn sẵn theo kịch bản này.

Cả hai phiên dùng cùng bộ prototype. Việc đổi thứ tự giảm một phần ảnh hưởng làm quen nhưng không loại bỏ hoàn toàn; hai phiên không tạo cơ sở kết luận thống kê.




