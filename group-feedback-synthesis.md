# Group Feedback Synthesis — BaConSoc

> **Nguồn tổng hợp:** ba file `prototype-feedback-*.md` do nhóm cung cấp. Đây là tín hiệu định tính từ ba phiên được ghi trong các phiếu; chưa đủ để kết luận độ chính xác AI hay nhu cầu thị trường.

## Nguồn dữ liệu và giới hạn

- **Nguyễn Hải Anh (`2A202603484`):** note ghi ngày 2026-12-03, thứ tự B → C → A; có mô tả thao tác trên cả ba prototype và lựa chọn B.
- **Lê Quang Huy (`2A202603470`):** note ghi ngày 2026-12-03, khoảng 15 phút, thứ tự B → C → A; có mô tả thao tác trên cả ba prototype và lựa chọn B. Thời lượng ngắn hơn mốc 20 phút trong hướng dẫn.
- **Đào Kiên Cường (`2A202603396`):** note ghi ngày 2026-12-03, khoảng 18 phút, thứ tự A → B → C; có mô tả thao tác trên cả ba prototype và lựa chọn C. Nhật ký AI ghi nhận việc hỗ trợ sắp xếp phiếu này.
- Ba note ghi các phiên vào 2026-12-03, trong khi tài liệu nộp bài ghi hạn 23:59 ngày 3/12; nhóm nên xác nhận mốc thời gian và tình trạng nộp theo thực tế.

**Khác biệt với HTML hiện tại:** Một số mô tả trong phiếu chưa khớp với giao diện đang lưu trong repo. Phiếu Huy/Cường mô tả A chỉ tô sáng mà chưa đưa giải thích; `option-a.html` hiện có nút **Kiểm tra phần này** và khung kết quả đối chiếu. Phiếu Huy gọi bước mở đầu C là **Nộp bài**; `option-c.html` hiện dùng **Kiểm tra toàn bộ bài mẫu**. Nhóm cần xác nhận các phiếu phản ánh phiên bản prototype đã đem thử hay chỉnh lại mô tả nếu ghi nhầm; không tự sửa lời tester theo giao diện hiện tại.

## Bảng đối chiếu ba phiên

| Nội dung | Hải Anh | Huy | Cường |
| --- | --- | --- | --- |
| Điểm chạm/hành vi đáng chú ý trong note | Ở B mở tiêu chí, xem đoạn tô sáng và tự viết lại; ở C dừng 20–30 giây so sánh bản gốc/đề xuất, không dùng đoạn viết sẵn; ở A do dự 10–15 giây khi chọn phần. | Ở B đọc phần gap và muốn tự tìm minh chứng; ở C dừng khoảng 15 giây trước đề xuất; ở A hỏi có phải tự bấm từng tiêu chí. | Note mô tả A phải chọn từng tiêu chí; ở B đọc gap; ở C dừng khoảng 20 giây ở khung so sánh và không dùng nguyên văn AI. |
| Lựa chọn được nêu | B | B | C |
| Trade-off được nêu | Tự sửa để giữ quyền kiểm soát, dù tốn thêm thời gian. | Giao AI rà soát theo tiêu chí, tự tìm minh chứng và tự viết; dè chừng AI viết hộ. | Muốn quét toàn bài để thấy điểm mù, nhưng tự đánh giá và quyết định bản cuối. |
| Điểm chưa yên tâm | B có thể thiếu tổng quan nhanh khi bài dài/nhiều tiêu chí; C có nguy cơ thêm nội dung không có trong bài gốc. | Chưa chắc minh chứng tự bổ sung đủ chuẩn; C có đoạn viết dài; A tốn thao tác. | C nhiều chữ/rối; chưa rõ độ chính xác trên bài thật; muốn rà soát lại sau sửa và căn cứ cho nhận xét ngoài rubric. |
| Thời lượng ghi trong note | Chưa ghi | Khoảng 15 phút | Khoảng 18 phút |

> **Quy tắc gán người phụ trách:** Nhãn phụ trách trong feedback chỉ ra người dựng option (A — Hải Anh, B — Huy, C — Cường), không phải người điều phối phiên. Đã sửa nhãn bị gán nhầm ở feedback của Huy và Cường.

## Pattern và điểm đối lập

1. **Hai note có lựa chọn B (Hải Anh, Huy) mô tả người thử không chấp nhận nguyên văn nội dung AI viết sẵn ở C.** Họ tự sửa hoặc muốn tự tìm minh chứng; Cả hai đều có lưu ý về quyền tác giả/độ phù hợp của nội dung đề xuất.
2. **Lựa chọn không đồng nhất:** Hải Anh và Huy chọn B; Cường chọn C. Lý do được ghi là cân bằng giữa đối chiếu theo rubric và quyền tự sửa (B), so với độ bao quát/phát hiện điểm mù (C). Không nên kết luận có một option tốt nhất cho mọi người.
3. **Có ma sát do thao tác và tải thông tin:** note của Hải Anh và Huy ghi việc phải chọn từng phần/tiêu chí ở A; Cường cũng nêu A/B tốn công rà từng tiêu chí và C nhiều chữ/rối.
4. **Chưa kiểm tra được độ chính xác hay hiệu quả thời gian thực tế:** prototype dùng phản hồi dựng sẵn; không có đo lường chuẩn hóa thời gian hoặc chấm độ chính xác trên bài thật. Ba phiên chỉ tạo tín hiệu định tính để định hướng vòng tiếp theo.

## Next Change — đề xuất hành động cho vòng tiếp theo

**Thử một biến thể duy nhất của B: thêm đầu màn hình một bản tóm tắt trạng thái rubric ngắn gọn (ví dụ: “Có căn cứ / Cần bổ sung / Chưa tìm thấy”), cho phép mở từng tiêu chí để xem đoạn bằng chứng và tự sửa; không tự động áp dụng nội dung AI viết.** Đây là **đề xuất dựa trên các note**, chưa được ghi nhận là quyết định đã được cả nhóm biểu quyết/xác nhận.

**Căn cứ:** Hai người chọn B và note của họ ghi nhận việc xem liên kết tiêu chí–đoạn bài/căn cứ rồi tự viết hoặc muốn tự tìm minh chứng. Hải Anh lo thiếu tổng quan khi nhiều tiêu chí; Huy còn băn khoăn về chất lượng minh chứng. Cường chọn C vì muốn bao quát toàn bài, nên đề xuất tóm tắt là giả thuyết có thể giúp giảm thao tác rà từng mục, nhưng chưa được kiểm chứng.

## Still Unproven

**Chưa chứng minh được tóm tắt trạng thái rubric giúp người học phát hiện đúng thiếu sót nhanh hơn mà vẫn kiểm tra được căn cứ và tự tin về tính chính xác trên bài lab thật hay không**, nhất là với bài dài, nhiều tiêu chí hoặc sát deadline. Cần thử tiếp bằng bài thật/fixture nhất quán, ghi thời gian và kiểm tra kết quả độc lập; không suy rộng từ ba phiên này.

## Việc nhóm cần xác nhận trước khi nộp

- Xác nhận ngày/giờ, thời lượng và thứ tự phiên trong cả ba phiếu; lý do phiên Huy/Cường ngắn hơn mốc 20 phút.
- Rà soát `ai-support-log.md` để bảo đảm các hoạt động AI và phần nhóm tự chỉnh sửa được ghi đầy đủ.
- Xác nhận phiên bản prototype được dùng trong ba phiên và giải thích khác biệt với HTML hiện tại nêu ở trên.
- Cả nhóm xác nhận hoặc thay Next Change và Still Unproven; cập nhật câu chữ thành quyết định chung chỉ sau khi thống nhất.
- Kiểm tra tester thực sự là những người đã phỏng vấn ngày 17, các prototype và link đã mở được công khai.
