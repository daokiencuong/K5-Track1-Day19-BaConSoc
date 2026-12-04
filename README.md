# K5-Track1-Day19-BaConSoc

> **Trạng thái:** Đã có ba prototype, ba file phản hồi cá nhân và bản tổng hợp nhóm. Ba link prototype trả HTTP 200 ngày 2026-12-04. Trước khi nộp, nhóm cần chốt Next Change và kiểm tra khác biệt giữa mô tả phiên thử với HTML hiện tại.

## 1. Case của nhóm

**AI Tutor: Chấm nhanh bài nộp.** Nhóm tiếp tục case đã chọn từ ngày 17: hỗ trợ sinh viên rà soát bài tập kỹ thuật/lập trình theo rubric trước deadline.

Danh sách thành viên và mã học viên: xem [TEAM.md](TEAM.md).

## 2. Hypothesis Problem

Khi chuẩn bị nộp bài tập kỹ thuật/lập trình trước deadline khoảng 2–3 tiếng, sinh viên đại học gặp khó khi tự đánh giá bài làm để quyết định nên sửa tiếp, tìm trợ giúp hay nộp, vì các tiêu chí rubric định tính khó đối chiếu với sản phẩm cụ thể và công cụ AI chat thông thường có thể đưa nhận xét chung chung mà không chỉ ra bằng chứng. Điều này có thể khiến người học mất thời gian thử các cách xử lý tạm thời và nộp bài trong trạng thái bất an.

Bằng chứng và ẩn số cần kiểm tra được trình bày trong [three-option-design-sheet.md](three-option-design-sheet.md).

## 3. Three Solution Options

- **A — In-line Inspector:** người học chọn đoạn và tiêu chí; AI đối chiếu tại chỗ, người học tự sửa.
- **B — Interactive Rubric Workspace:** AI liên kết nội dung với rubric; người học rà soát từng tiêu chí và quyết định có dùng gợi ý.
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
| Huy điều phối | B | Tester đọc phần gap của B và muốn tự tìm minh chứng; dè chừng việc AI viết hộ. Note ghi phiên khoảng 15 phút. |
| Cường điều phối | C | Tester muốn quét toàn bài để thấy điểm mù nhưng vẫn tự quyết định bản cuối; note ghi phiên khoảng 18 phút. |

**Quy luật và điểm đối lập:** Hai note chọn B vì khả năng kiểm tra căn cứ theo rubric và tự viết lại; note chọn C ưu tiên cái nhìn toàn bài. Cả ba đều cho thấy quyền kiểm soát nội dung cuối là yếu tố cần giữ. Những dữ kiện này chỉ là tín hiệu định tính từ ba phiên, không chứng minh phương án nào thắng. Nhãn “người phụ trách” trong các note là người dựng option, không phải người điều phối phiên; phân công theo [TEAM.md](TEAM.md).

**Next Change đề xuất cho vòng sau:** thử một biến thể của B có tóm tắt trạng thái rubric ở đầu màn hình, rồi cho mở từng tiêu chí để xem căn cứ và tự sửa. Bản [tổng hợp nhóm](group-feedback-synthesis.md) giải thích căn cứ và ghi rõ đề xuất này chưa được cả nhóm xác nhận là quyết định chung.

**Still Unproven:** chưa biết phần tóm tắt có giúp tìm đúng thiếu sót nhanh hơn trên bài thật mà vẫn giữ khả năng kiểm tra căn cứ hay không. Prototype dùng phản hồi dựng sẵn nên chưa đo được độ chính xác của AI hoặc hiệu quả thời gian thực tế.

Một số tên nút và hành vi được mô tả trong phiếu khác với HTML hiện tại của A/C; [bản tổng hợp nhóm](group-feedback-synthesis.md) ghi rõ các điểm cần đối chiếu phiên bản prototype đã đem thử.

Không bổ sung hành vi chưa ghi nhận bằng suy đoán. Không kết luận prototype đã được xác thực hoặc sản phẩm có nhu cầu thị trường chỉ từ ba lượt thử.

## 6. AI Support Log

Theo xác nhận của nhóm, cả ba thành viên cùng thực hiện các hoạt động dùng AI được ghi trong [ai-support-log.md](ai-support-log.md). Nhóm kiểm tra phần AI hỗ trợ và phần tự chỉnh sửa trước khi nộp.
