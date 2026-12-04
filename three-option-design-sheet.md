# BaConSoc — Three Option Design Sheet

> **Trạng thái:** Bản tổng hợp Chặng 1–3 làm cơ sở cho prototype. Ba file HTML và link được ghi ở `prototype-link.md`; nhóm vẫn cần xác nhận nội dung dùng chung thực tế, quyền truy cập link và dữ kiện kiểm thử trước khi nộp.

## 1. Case và Hypothesis Problem

**Case:** AI Tutor — hỗ trợ sinh viên rà soát bài nộp theo rubric.

**Tình huống:** Còn khoảng 2–3 tiếng trước deadline; bài tập kỹ thuật/lập trình đã cơ bản hoàn thành nhưng người học chưa chắc bài có đáp ứng rubric hay không.

**Hypothesis Problem:** Khi chuẩn bị nộp bài tập kỹ thuật/lập trình trước deadline khoảng 2–3 tiếng, sinh viên đại học gặp khó khi tự đánh giá bài làm để quyết định nên sửa tiếp, tìm trợ giúp hay nộp, vì các tiêu chí rubric định tính khó đối chiếu với sản phẩm cụ thể và công cụ AI chat thông thường có thể đưa nhận xét chung chung mà không chỉ ra bằng chứng. Điều này có thể khiến người học mất thời gian thử các cách xử lý tạm thời và nộp bài trong trạng thái bất an.

### Bằng chứng được ghi nhận ngày 17

Các câu trích dẫn dưới đây được giữ nguyên theo tài liệu phỏng vấn do nhóm cung cấp. Chúng là bằng chứng định tính từ ba người được phỏng vấn, không đại diện cho mọi sinh viên.

| Người được phỏng vấn | Bối cảnh / dữ kiện ghi nhận | Trích dẫn |
| --- | --- | --- |
| Nguyễn Hải Anh (2A202603484) | Trước deadline Lab 16, khó đối chiếu tiêu chí giả thuyết phản biện; phản hồi AI chung chung làm tăng bất an, sau đó mất thời gian trao đổi với bạn. | “Mất oan gần 2 tiếng vật lộn lúc tranh luận và AI mà nộp xong thì trong đầu vẫn thấy rất là bất an.” |
| Lê Quang Huy (2A202603470) | Rà soát nhiều lần báo cáo Lab 14 nhưng chưa chắc phần kết quả chạy code/test thể hiện đủ độ sâu và yêu cầu. | “mình cũng kiểm tra mấy lần nhưng mà vẫn cứ phân vân là không biết là đã nộp thiếu cái phần nào, đã đủ cái yêu cầu mà bên lab đã đưa ra hay chưa.” |
| Đào Kiên Cường (2A202603396) | Khi làm bài game sát deadline, dùng AI hỗ trợ nhưng vẫn không rõ bài hoàn thiện tới đâu và có đạt yêu cầu không. | “mình không thực sự biết bài của mình đã hoàn thiện tới mức nào và cũng không thực sự biết được chính xác bài của mình có đạt được yêu cầu không.” |

**Ẩn số cần kiểm tra:** Khi AI chỉ ra mối liên hệ cụ thể giữa rubric và nội dung bài, người học có thể tự quyết định sửa/giữ bài hay vẫn cần xác nhận từ giảng viên/bạn học? Mức chủ động và lượng minh chứng nào giúp việc rà soát dễ hiểu mà vẫn giữ quyền kiểm soát của người học?

## 2. Comparison Contract

### Thành phần chung giữa A/B/C (70% invariants)

| Thành phần | Quyết định dùng chung |
| --- | --- |
| Người dùng mục tiêu | Sinh viên đại học thuộc khối kỹ thuật/lập trình đang chuẩn bị nộp bài tập hoặc bài lab. |
| Tình huống | Còn khoảng 2–3 tiếng trước deadline; bài cơ bản đã hoàn thành nhưng người học phân vân về một tiêu chí rubric định tính. |
| Nhiệm vụ | Rà soát cùng một tiêu chí bằng cùng một bài mẫu, xem căn cứ AI đưa ra, rồi quyết định sửa hay giữ nguyên. |
| Kết quả mong muốn | Người học xác định được bằng chứng nào trong bài đáp ứng/chưa đáp ứng tiêu chí và tự quyết định bước tiếp theo. Đây là mục tiêu của prototype, chưa phải kết quả đã được chứng minh. |
| Dữ liệu mẫu | Cùng một trích đoạn báo cáo giả lập và cùng rubric: “Giả thuyết có tính phản biện và có dẫn chứng kiểm thử cụ thể”. Nội dung mẫu cuối cùng cần được chốt trước khi dựng cả ba option. |

> Prototype dùng dữ liệu tổng hợp để bảo đảm ba phương án có đầu vào giống nhau. Không trình bày dữ liệu mẫu như trích đoạn thật của người được phỏng vấn. Không tự tạo kết quả kiểm thử thực tế cho bài mẫu; nếu cần minh họa, ghi rõ đây là dữ liệu giả lập.

### Ba phương án

| Tiêu chí | Option A — In-line Inspector | Option B — Interactive Rubric Workspace | Option C — Pre-flight Audit Agent |
| --- | --- | --- | --- |
| Cơ chế | Người dùng chọn đoạn và rubric cần soi; AI chỉ đối chiếu phần được chọn. | AI lập bản đồ giữa nội dung bài và các tiêu chí; người dùng chọn từng tiêu chí để kiểm tra, chỉnh sửa hoặc bỏ qua. | Khi người dùng đưa bài mẫu vào rà soát, AI quét toàn bài, phát hiện rủi ro và chuẩn bị bản nháp thay đổi để người dùng kiểm duyệt. |
| Người dùng làm | Chọn đoạn, chọn tiêu chí, đọc căn cứ, tự quyết định và tự sửa bài nếu muốn. | Chọn tiêu chí, kiểm tra đoạn được liên kết, tự sửa hoặc duyệt/từ chối gợi ý theo từng tiêu chí. | Xem danh sách phát hiện, xem từng thay đổi cạnh bản gốc, chấp nhận hoặc từ chối từng mục. |
| AI làm | Trích dẫn phần rubric liên quan, chỉ ra bằng chứng tìm thấy hoặc chưa tìm thấy trong đoạn được chọn; không sửa bài và không quét phần còn lại. | Liên kết đoạn văn với tiêu chí, giải thích căn cứ và đưa gợi ý sửa tùy chọn; không tự ghi đè bài. | Quét toàn bộ bài mẫu, gắn cờ phát hiện và tạo bản nháp sửa đổi có thể xem trước; không tự nộp bài hay tự ghi đè bản gốc. |
| Kích hoạt | Chỉ chạy khi người dùng chọn đoạn và yêu cầu đối chiếu. | Phân tích/lập bản đồ khi mở bài; hiện chi tiết khi người dùng chọn tiêu chí. | Bắt đầu rà soát sau khi người dùng đưa bài vào; kết quả luôn cần người dùng duyệt. |
| Đánh đổi chính | Kiểm soát cao, ít nguy cơ AI sửa sai; tốn thao tác và có thể bỏ sót phần người dùng không chọn. | Có cái nhìn theo rubric rõ hơn; cần người dùng đọc và điều hướng giữa tiêu chí với nội dung. | Nhanh và bao quát hơn; nguy cơ phụ thuộc vào AI hoặc bỏ sót lỗi nếu người dùng chỉ duyệt hời hợt. |

### Distance Check

- **A khác B:** A chỉ kiểm tra đoạn do người dùng chỉ định và không lập bản đồ toàn bài; B chủ động lập liên kết giữa nội dung và rubric để người dùng rà soát theo từng tiêu chí.
- **B khác C:** B để người dùng chọn từng tiêu chí và tự quyết định sửa; C quét toàn bài trước, đề xuất thay đổi theo danh sách để người dùng kiểm duyệt.
- **A khác C:** A là rà soát cục bộ do người dùng khởi xướng, AI không sửa bài; C là rà soát toàn cục do hệ thống khởi chạy, AI chuẩn bị bản nháp sửa nhưng không được tự áp dụng.

## 3. Human–AI Design Decision Table

| Trụ cột | Option A — In-line Inspector | Option B — Interactive Rubric Workspace | Option C — Pre-flight Audit Agent |
| --- | --- | --- | --- |
| **Expectation** | Hiển thị trước thao tác: “AI chỉ đối chiếu đoạn bạn chọn với tiêu chí đã chọn; không đánh giá toàn bài hoặc dự đoán điểm.” | Ghi rõ AI liên kết nội dung với rubric để tham khảo; kết quả không thay thế quyết định chấm của giảng viên. | Ghi rõ AI rà soát các rủi ro theo rubric, không bảo đảm điểm số và không tự nộp bài. |
| **Role & Agency** | **Act:** trích dẫn rubric và chỉ ra bằng chứng trong đoạn đã chọn. **Ask:** chỉ thực hiện đối chiếu sau khi người dùng yêu cầu. **Don’t Act:** không sửa nội dung, không tự chuyển đoạn. | **Act:** lập liên kết nội dung–tiêu chí và hiển thị phát hiện khi người dùng mở tiêu chí. **Ask:** yêu cầu người dùng duyệt trước khi dùng gợi ý sửa. **Don’t Act:** không tự ghi đè bài. | **Act:** quét và chuẩn bị danh sách phát hiện cùng bản nháp thay đổi. **Ask:** yêu cầu duyệt từng thay đổi. **Don’t Act:** không tự ghi đè, không tự nộp bài. |
| **Evidence & Uncertainty** | Hiển thị câu trong bài cạnh câu rubric liên quan. Khi chưa thấy căn cứ, nêu rõ “Chưa tìm thấy bằng chứng trong đoạn được chọn”; nhắc rằng AI chưa đọc phần còn lại. | Highlight đoạn được liên kết với tiêu chí. Dùng nhãn dễ hiểu như “Có căn cứ”, “Một phần” hoặc “Chưa tìm thấy”, kèm lý do; tránh phần trăm tự tin không có cơ sở. | Cho xem đoạn gốc, tiêu chí liên quan và lý do gắn cờ cạnh bản nháp sửa. Phân biệt rõ thiếu bằng chứng quan sát được với gợi ý diễn đạt mang tính chủ quan. |
| **Control & Recovery** | Có thể đóng kết quả, chọn đoạn/tiêu chí khác và tiếp tục sửa thủ công. Bản gốc không bị thay đổi. | Có thể sửa trực tiếp, bỏ qua tiêu chí, duyệt/từ chối gợi ý và hoàn tác; luôn có cách khôi phục bài gốc. | Có thể xem trước và duyệt/từ chối từng thay đổi, dừng rà soát và khôi phục bản gốc/phiên bản trước. Không dùng “Chấp thuận tất cả” làm đường duyệt duy nhất. |

### Giả định thiết kế cần giữ minh bạch

- Các câu trả lời AI trong prototype là **canned output** để mô phỏng cơ chế, không phải đánh giá thật của mô hình.
- Nhãn trạng thái như “Có căn cứ / Một phần / Chưa tìm thấy” mô tả kết quả đối chiếu trong prototype; không nên gọi là điểm tin cậy nếu không có cách tính được giải thích.
- Quy định về lưu trữ, xóa dữ liệu hoặc dùng dữ liệu để huấn luyện chưa được xác minh. Chỉ đưa vào prototype như một giả định/đề xuất thiết kế, không khẳng định đó là cam kết của một hệ thống đang vận hành.
- Option A được giữ đúng cơ chế user-led: AI cung cấp đối chiếu, người dùng tự sửa. Gợi ý viết lại nội dung thuộc Option B/C để tránh làm mờ khác biệt giữa các option.

## 4. Quy cách prototype đề xuất

Mỗi option dùng cùng ba trạng thái:

1. **Bối cảnh chung:** cùng bài mẫu, rubric, deadline giả lập và nhiệm vụ.
2. **Tương tác then chốt:** A cho chọn đoạn; B cho rà soát theo rubric; C cho xem kết quả quét toàn bài.
3. **Kết quả và quyết định:** cùng tiêu chí, bằng chứng và cơ hội quyết định; khác nhau ở quyền chủ động và cách kiểm soát.

Prototype được coi là sẵn sàng khi người thử tự bắt đầu, hoàn thành cùng nhiệm vụ trên cả A/B/C, nhận ra AI làm gì, tìm được minh chứng hoặc trạng thái chưa chắc, và có thể từ chối/sửa/khôi phục mà không cần người điều phối giải thích.

## 5. Cập nhật từ feedback và rà soát trước khi nộp

### Học được từ ba phiên prototype

- Hai tester (Hải Anh, Huy) chọn B; note ghi họ dùng/đọc đối chiếu rubric nhưng muốn tự tìm minh chứng và tự sửa, không nhận nguyên văn gợi ý AI.
- Tester của phiên Cường chọn C vì muốn quét toàn bài, đồng thời nêu giao diện nhiều chữ/rối và cần khả năng rà soát lại sau khi sửa.
- Các note đều gợi ra ma sát ở việc rà từng phần/tiêu chí trong A/B, nhưng mong muốn về mức bao quát khác nhau. Đây là tín hiệu định tính, không phải kết luận option nào tốt nhất.
- **Hướng iteration đề xuất:** thử một màn hình tổng quan trạng thái theo rubric, vẫn cho mở căn cứ từng tiêu chí và tự quyết định sửa; kiểm tra xem có giảm công rà soát mà không làm mất quyền kiểm soát hay không. Đây là đề xuất, chờ nhóm xác nhận trong `group-feedback-synthesis.md`.
- Các nhãn phụ trách được chuẩn hóa theo `TEAM.md`: **A — Nguyễn Hải Anh; B — Lê Quang Huy; C — Đào Kiên Cường.** Người phụ trách prototype khác với người điều phối từng phiên.



- Đối chiếu ba file HTML để xác nhận cùng dữ liệu mẫu, rubric, tình huống và nhiệm vụ như comparison contract; phần mô tả hiện nói dữ liệu mẫu cần được chốt, nên xác nhận đây là dữ liệu giả lập nhất quán.
- Mở từng URL trong `prototype-link.md` ở cửa sổ riêng tư hoặc tài khoản không đăng nhập để xác nhận quyền truy cập công khai.
- Đối chiếu báo cáo nhóm với ba file `prototype-feedback-*.md`; kiểm tra thứ tự thử A/B/C và đảm bảo các nhận định trong bản tổng hợp có căn cứ từ phiếu cá nhân.
- Chốt một Next Change và một Still Unproven trong `group-feedback-synthesis.md`, ghi nhận rõ quyết định của nhóm.
- Đối chiếu phân công nhóm trong `README.md` và các hoạt động AI cả nhóm cùng làm trong `ai-support-log.md`.
