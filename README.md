# K5-Track1-Day19-BaConSoc

> **Bộ file nộp bài:** Ba prototype, ba phiếu phản hồi cá nhân, bản thiết kế, bản tổng hợp nhóm và nhật ký AI. Ba link prototype trả HTTP 200 ngày 2026-12-04. Mô tả giao diện trong phiếu đã được đối chiếu với HTML hiện tại; giới hạn của dữ liệu thử được ghi trong bản tổng hợp.

## 1. Case của nhóm

**AI Tutor: Chấm nhanh bài nộp.** Nhóm tiếp tục case đã chọn từ ngày 17: hỗ trợ sinh viên rà soát bài tập kỹ thuật/lập trình theo rubric trước deadline.

Danh sách thành viên và mã học viên: xem [TEAM.md](TEAM.md).

## 2. Hypothesis Problem

Khi chuẩn bị nộp bài tập kỹ thuật/lập trình trước deadline khoảng 2–3 tiếng, sinh viên đại học gặp khó khi tự đánh giá bài làm để quyết định nên sửa tiếp, tìm trợ giúp hay nộp, vì các tiêu chí rubric định tính khó đối chiếu với sản phẩm cụ thể và công cụ AI chat thông thường có thể đưa nhận xét chung chung mà không chỉ ra bằng chứng. Điều này có thể khiến người học mất thời gian thử các cách xử lý tạm thời và nộp bài trong trạng thái bất an.

Bằng chứng và ẩn số cần kiểm tra được trình bày trong [three-option-design-sheet.md](three-option-design-sheet.md).

## 3. Three Solution Options

- **A — In-line Inspector:** người học chọn đoạn và tiêu chí; AI đối chiếu tại chỗ, người học tự sửa.
- **B — Interactive Rubric Workspace (nhóm chọn):** AI liên kết nội dung với rubric; người học rà soát từng tiêu chí và quyết định có dùng gợi ý.
- **C — Pre-flight Audit Agent:** AI quét toàn bài và chuẩn bị bản nháp thay đổi; người học duyệt/từ chối từng mục.

Thiết kế, hợp đồng so sánh và Human–AI Decision Table: [three-option-design-sheet.md](three-option-design-sheet.md). Các file prototype và link trải nghiệm công khai: [prototype-link.md](prototype-link.md) ([A](https://daokiencuong.github.io/K5-Track1-Day19-BaConSoc/option-a.html) · [B](https://daokiencuong.github.io/K5-Track1-Day19-BaConSoc/option-b.html) · [C](https://daokiencuong.github.io/K5-Track1-Day19-BaConSoc/option-c.html)).

## 4. Đóng góp của từng thành viên

Theo phân công nhóm xác nhận, mỗi người phụ trách một prototype và điều phối phiên thử của mình; trong mỗi phiên, tester trải nghiệm đủ A/B/C. Cả ba cùng xây dựng Human–AI Decision Table và các tài liệu chung, qua đó hỗ trợ nhau đối chiếu cơ chế, bằng chứng và quyền kiểm soát giữa các option.

**Nguyễn Hải Anh (`2A202603484`)** phụ trách Option A — In-line Inspector và điều phối phiên thử được ghi trong [feedback của Hải Anh](prototype-feedback-2A202603484.md). Hải Anh cùng nhóm xây dựng Human–AI Decision Table, kịch bản thử và tài liệu tổng hợp; phần việc chung giúp đối chiếu A với B/C.

**Lê Quang Huy (`2A202603470`)** phụ trách Option B — Interactive Rubric Workspace và điều phối phiên thử được ghi trong [feedback của Huy](prototype-feedback-2A202603470.md). Huy cùng nhóm xây dựng Human–AI Decision Table, kịch bản thử và tài liệu tổng hợp; phần việc chung giúp đối chiếu B với A/C.

**Đào Kiên Cường (`2A202603396`)** phụ trách Option C — Pre-flight Audit Agent và điều phối phiên thử được ghi trong [feedback của Cường](prototype-feedback-2A202603396.md). Cường cùng nhóm xây dựng Human–AI Decision Table, kịch bản thử và tài liệu tổng hợp; phần việc chung giúp đối chiếu C với A/B.

## 5. Dữ liệu kiểm thử & Bài học

Ba file phản hồi cá nhân: [Nguyễn Hải Anh — 2A202603484](prototype-feedback-2A202603484.md), [Lê Quang Huy — 2A202603470](prototype-feedback-2A202603470.md), [Đào Kiên Cường — 2A202603396](prototype-feedback-2A202603396.md). Mỗi file trình bày một phiên do thành viên tương ứng điều phối, trong đó tester thử cả A/B/C. Bảng dưới đây tổng hợp đúng nội dung các phiếu nhóm đã cung cấp.

| Phiên do | Lựa chọn ghi trong note | Dữ kiện và đánh đổi được ghi nhận |
| --- | --- | --- |
| Hải Anh điều phối | B | Tester mở tiêu chí và xem đoạn được tô sáng ở B, muốn tự sửa để giữ quyền kiểm soát; ở C không dùng nguyên văn đoạn AI viết sẵn. |
| Huy điều phối | B | Tester đọc phần B báo thiếu số liệu và muốn tự tìm minh chứng; khi quyết định giữ bài lại nói AI đã rà soát “đủ”, khác với nhãn `Đáp ứng một phần` trên màn hình. Phiếu ghi phiên khoảng 15 phút. |
| Cường điều phối | C | Tester muốn quét toàn bài để thấy điểm mù nhưng vẫn tự quyết định bản cuối; note ghi phiên khoảng 18 phút. |

**Quy luật và điểm đối lập:** Hai note chọn B vì có thể kiểm tra căn cứ theo rubric và tự viết lại; note chọn C ưu tiên cái nhìn toàn bài. Cả ba đều muốn giữ quyền quyết định nội dung cuối. Nhãn “người phụ trách” trong các note là người dựng option, không phải người điều phối phiên; phân công theo [TEAM.md](TEAM.md).

**Lựa chọn của nhóm: Option B — Interactive Rubric Workspace.** B giữ được phần AI đối chiếu tiêu chí với bằng chứng mà hai tester dùng để tự sửa, đồng thời tránh áp dụng nguyên văn bản viết sẵn. Nhóm ghi nhận lý do chọn C của tester thứ ba là nhu cầu nhìn tổng quan, không xem lựa chọn B là kết luận thống kê hay bằng chứng rằng B phù hợp với mọi bài tập.

**Next Change cho vòng sau:** thêm tóm tắt trạng thái các tiêu chí rubric ở đầu Option B, rồi cho mở từng tiêu chí để xem căn cứ và tự sửa. [Bản tổng hợp nhóm](group-feedback-synthesis.md) giải thích căn cứ và đánh đổi của đúng một thay đổi này.

**Still Unproven:** chưa biết phần tóm tắt có giúp tìm đúng thiếu sót nhanh hơn trên bài thật mà vẫn giữ khả năng kiểm tra căn cứ hay không. Prototype dùng phản hồi dựng sẵn nên chưa đo được độ chính xác của AI hoặc hiệu quả thời gian thực tế.

Các mô tả về nút và luồng A/B/C trong phiếu đã được chuẩn hóa theo HTML hiện tại; câu nói được ghi là nguyên văn giữ nguyên. [Bản tổng hợp nhóm](group-feedback-synthesis.md) phân tích điểm người thử Huy hiểu kết quả B khác với nhãn hiển thị.

Không bổ sung hành vi chưa ghi nhận bằng suy đoán. Không kết luận prototype đã được xác thực hoặc sản phẩm có nhu cầu thị trường chỉ từ ba lượt thử.

## 6. AI Support Log

Theo xác nhận của nhóm, cả ba thành viên cùng thực hiện các hoạt động dùng AI được ghi trong [ai-support-log.md](ai-support-log.md). AI hỗ trợ soạn cấu trúc, kịch bản thử và tổng hợp tài liệu; nhóm đối chiếu nội dung với yêu cầu lab, sửa cơ chế A cho nhất quán và giữ dữ liệu mẫu là giả lập.
