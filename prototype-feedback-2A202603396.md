### Feedback Note — Đào Kiên Cường

> Phiếu phản hồi do nhóm cung cấp cho phiên Đào Kiên Cường điều phối; tên nút và mô tả giao diện được đối chiếu với HTML hiện tại. Câu nói được ghi là nguyên văn và lựa chọn của người thử được giữ nguyên.

> Bài mẫu trong HTML hiện tại có **một tiêu chí rubric** và hai phần `Dự đoán` / `Kết quả thử`. Các nhận xét về việc rà nhiều tiêu chí là kỳ vọng khi dùng với bài dài, không phải số mục có trong fixture này.

#### Thông tin phiên
* **Mã người thử:** AC (Bạn học cùng lớp · Người tham gia phỏng vấn ngày 17)
* **Người điều phối:** Đào Kiên Cường (`2A202603396`)
* **Ngày/giờ và thời lượng:** 2026-12-03 · Khoảng 18 phút
* **Người thử có được phỏng vấn ngày 17 không?** Có
* **Thứ tự prototype:** A → B → C
* **Thiết bị hoặc sự cố ảnh hưởng phiên thử:** Không, kết nối mạng ổn định, tester tự thao tác trên máy tính
* **Người thử đồng ý ghi âm (nếu có):** Có (đã đồng ý phục vụ nghiên cứu)

---

#### Bối cảnh người thử
* **Câu hỏi xác thực bối cảnh đã hỏi:** “Gần đây khi chuẩn bị nộp bài tập lập trình hay bài lab thực hành sát hạn nộp, bạn có từng rơi vào tình huống không chắc bài làm của mình đã đáp ứng đúng và đủ yêu cầu đề bài chưa?”
* **Trả lời / tình huống người thử kể (kế thừa từ Day 17):** Từng gặp khi làm bài thực hành lập trình game “đảo đèn lồng” (gồm 4 yêu cầu chính). Người thử mất nhiều thời gian để hiểu yêu cầu đầu tiên, đến sát deadline mới làm đến Phase 2 và phải nhờ AI hỗ trợ giải thích các phase còn lại. Dù đã nộp bài, người thử vẫn hoang mang không biết bài đã đạt chuẩn hay chưa.  
  *Nguyên văn câu nói (ngày 17):* “Mình không thực sự biết bài của mình đã hoàn thiện tới mức nào và cũng không thực sự biết được chính xác bài của mình có đạt được yêu cầu không.”
* **Mức độ từng gặp tình huống:** Có (thường xuyên gặp áp lực kiểm tra độ hoàn thiện bài làm trước deadline).

---

#### Nhiệm vụ đã giao (Outcome Task)
“Hãy tưởng tượng bạn đang chuẩn bị nộp bài thực hành sát hạn chót. Bạn hãy sử dụng lần lượt từng phương án A, B, C để rà soát bài làm mẫu theo tiêu chí rubric. Sau khi xem kết quả và phản hồi của hệ thống, hãy quyết định bạn sẽ giữ nguyên hay chỉnh sửa bài làm, và chia sẻ cho mình biết căn cứ cho quyết định đó. Trong lúc làm, bạn cứ thoải mái nói to những suy nghĩ trong đầu nhé.”

---

> Nhật ký AI ghi nhận việc hỗ trợ sắp xếp phiếu này từ phản hồi và ghi chép nhóm cung cấp. Các mục **Observed** và **Interpreted** bên dưới được tách riêng để người đọc phân biệt ghi nhận phiên với diễn giải của nhóm.

#### Quan sát chi tiết theo từng Prototype

##### Option A (In-line Inspector · Hải Anh phụ trách)
*(Thử đầu tiên theo thứ tự A → B → C)*

| Tiêu điểm quan sát hành vi | Ghi chép khách quan: thao tác, thời điểm, lời nói nguyên văn |
| :--- | :--- |
| **Hành động đầu tiên: nhìn/bấm vào đâu?** | Sau `Bắt đầu kiểm tra`, nhìn cột tiêu chí rubric và hai phần bài mẫu `Dự đoán` / `Kết quả thử`; phiếu không ghi rõ phần nào được chọn trước. |
| **Do dự: dừng ở đâu, khoảng bao lâu?** | Dừng khoảng 12 giây khi phải phối hợp chọn phần bài và tiêu chí duy nhất; con trỏ di qua lại giữa bài mẫu và cột kiểm tra. |
| **Căn cứ: có mở/đọc phần tiêu chí hoặc kết quả không?** | Đọc tiêu chí bên phải. Phiếu không ghi rõ người thử đã bấm `Kiểm tra phần này` để xem khung `Kết quả kiểm tra` hay chưa. |
| **Hiểu nhầm: mong đợi gì, prototype thực sự làm gì?** | Ban đầu mong chọn tiêu chí là thấy ngay lỗi hoặc bản sửa. Trong HTML hiện tại, A cần thêm thao tác `Kiểm tra phần này` mới hiện bằng chứng và phần còn thiếu; A không tự sửa nội dung. |
| **Cần trợ giúp: hỏi gì, ở bước nào?** | Quay sang hỏi người điều phối: “Ủa cái này là mình phải tự click từng tiêu chí rồi tự dò từng đoạn vậy hả Cường?” |
| **Sửa và phục hồi: có dùng, sửa, bỏ qua gợi ý hoặc hoàn tác không?** | Không ghi nhận việc gõ sửa nội dung ở A; phiếu chỉ ghi người thử rời bước kiểm tra để chuyển sang B. |
| **Kết quả: hoàn thành nhiệm vụ chưa; định giữ hay sửa; dựa vào đâu?** | Hoàn thành lượt trải nghiệm nhưng không chọn sửa ở A; nhận xét việc phải tự chọn và kiểm tra từng tiêu chí rất mất thời gian khi sắp đến hạn nộp. |

* **Nhận xét của người thử về A:** “Việc phải chọn và kiểm tra từng tiêu chí như A khá mất thời gian.”

---

##### Option B (Interactive Rubric Workspace · Huy phụ trách)
*(Thử thứ hai theo thứ tự A → B → C)*

| Tiêu điểm quan sát hành vi | Ghi chép khách quan: thao tác, thời điểm, lời nói nguyên văn |
| :--- | :--- |
| **Hành động đầu tiên: nhìn/bấm vào đâu?** | Bấm `Bắt đầu kiểm tra`, rồi mở tiêu chí duy nhất ở cột phải để xem lý do `Đáp ứng một phần`. |
| **Do dự: dừng ở đâu, khoảng bao lâu?** | Dừng khoảng 8–10 giây đọc phần giải thích bài mẫu chưa ghi số lần thử hay thời gian tải. |
| **Căn cứ: có mở/đọc phần tiêu chí hoặc kết quả không?** | Đọc tiêu chí, câu nêu khi nào dự đoán sai và cảnh báo `Chưa đủ số liệu` cạnh đoạn kết quả thử. |
| **Hiểu nhầm: mong đợi gì, prototype thực sự làm gì?** | Hiểu giao diện hai cột, nhưng nêu lo ngại rằng trên bài có nhiều tiêu chí sẽ phải mở từng mục để rà soát. |
| **Cần trợ giúp: hỏi gì, ở bước nào?** | Không ghi nhận câu hỏi trợ giúp thao tác; phiếu ghi người thử muốn xem tiếp C trước khi sửa bài. |
| **Sửa và phục hồi: có dùng, sửa, bỏ qua gợi ý hoặc hoàn tác không?** | Không ghi nhận việc gõ sửa ở B; trong HTML hiện tại, ô nhập chỉ mở sau khi chọn `Tự sửa phần kết quả` hoặc `Sửa gợi ý trước`. |
| **Kết quả: hoàn thành nhiệm vụ chưa; định giữ hay sửa; dựa vào đâu?** | Hoàn thành lượt trải nghiệm; đánh giá B rõ ràng hơn A nhưng vẫn tốn công rà soát từng tiêu chí một. |

* **Nhận xét của người thử về B:** “Cũng giống A ở chỗ vẫn phải đi qua từng tiêu chí, nếu bài dài thì check từng cái một cũng lâu.”

---

##### Option C (Pre-flight Audit Agent · Cường phụ trách)
*(Thử thứ ba theo thứ tự A → B → C)*

| Tiêu điểm quan sát hành vi | Ghi chép khách quan: thao tác, thời điểm, lời nói nguyên văn |
| :--- | :--- |
| **Hành động đầu tiên: nhìn/bấm vào đâu?** | Bấm `Kiểm tra toàn bộ bài mẫu`, rồi nhìn hai phần kiểm tra: phần dự đoán `Đã nêu rõ` và phần kết quả thử thiếu số liệu. |
| **Do dự: dừng ở đâu, khoảng bao lâu?** | Dừng khoảng 20 giây ở hai khung `Nội dung hiện tại` và `Gợi ý của AI`; phiếu ghi người thử thấy màn hình nhiều khối chữ. |
| **Căn cứ: có mở/đọc phần tiêu chí hoặc kết quả không?** | Đọc phần giải thích về số lần thử và thời gian tải còn thiếu, rồi so sánh nội dung hiện tại với gợi ý của AI. |
| **Hiểu nhầm: mong đợi gì, prototype thực sự làm gì?** | Ban đầu tưởng AI sẽ tự thay văn bản. HTML hiện tại có ba lựa chọn `Dùng gợi ý này`, `Bỏ qua gợi ý`, `Tự sửa phần này` và chỉ giữ bản cuối khi người dùng xác nhận. |
| **Cần trợ giúp: hỏi gì, ở bước nào?** | Hỏi người điều phối: “Sau khi mình bấm sửa xong rồi thì có nút nào bấm để AI quét lại lần nữa xem đạt chưa không?” |
| **Sửa và phục hồi: có dùng, sửa, bỏ qua gợi ý hoặc hoàn tác không?** | Không bấm áp dụng nguyên văn bản đề xuất viết sẵn của AI; chọn chế độ tự chỉnh sửa nội dung theo ý mình dựa trên gợi ý phát hiện lỗi của AI. |
| **Kết quả: hoàn thành nhiệm vụ chưa; định giữ hay sửa; dựa vào đâu?** | Hoàn thành trọn vẹn nhiệm vụ; quyết định chọn C vì muốn AI rà soát tổng thể toàn bài để chỉ ra các điểm mù mà bản thân chưa nhận ra. |

* **Nhận xét của người thử về C:** “Giao diện hiện tại nhiều chữ, hơi rối và khó sử dụng một chút, nhưng quét được hết toàn bài nên đỡ sót.”

---

#### So sánh sau khi thử cả ba phương án

1. **Đặt trong tình huống vừa thử, bạn sẽ chọn A, B hay C? Vì sao?**  
   *Nguyên văn câu nói của anh AC:* “Anh sẽ chọn C vì khi chuẩn bị nộp bài, anh muốn biết tổng thể bài của mình còn thiếu sót ở đâu, kể cả những vấn đề mà bản thân chưa nhận ra. Việc phải chọn và kiểm tra từng tiêu chí như A và B khá mất thời gian.”
2. **Ở phương án bạn chọn, phần nào bạn muốn tự làm, phần nào bạn sẵn lòng giao cho AI?**  
   *Nguyên văn câu nói của anh AC:* “Anh muốn AI chủ động rà soát toàn bộ bài, đối chiếu với yêu cầu, chỉ ra những phần còn thiếu và gợi ý hướng cải thiện. Còn việc đánh giá gợi ý có phù hợp không, chỉnh sửa nội dung và quyết định bản cuối cùng thì anh muốn tự làm.”
3. **Có điểm nào khiến bạn còn do dự hoặc chưa yên tâm không?**  
   * Các điểm băn khoăn cụ thể:
     * Giao diện Option C hiện tại nhiều chữ, hơi rối và khó sử dụng.
     * Vì prototype mới ở mức mô phỏng, người thử chưa đánh giá được độ chính xác khi dùng với bài lab thực tế.
     * Người thử muốn có tính năng chạy rà soát lại (Re-run/Re-audit) sau khi sửa bài để biết bản mới đã thực sự đạt chuẩn hay chưa.
     * Với các nhận xét nằm ngoài tiêu chí của Lab Coach/Rubric, người thử muốn biết rõ AI dựa vào nguồn căn cứ nào.
4. **Bạn đã dựa vào thông tin nào trên màn hình để quyết định giữ hay sửa bài?**  
   *Nguyên văn câu nói của anh AC:* “Anh dựa vào tiêu chí đánh giá, nội dung bài hiện tại, lý do AI đưa ra và sự khác biệt giữa nội dung gốc với nội dung được gợi ý. Nếu AI chỉ ra được vấn đề cụ thể và có lý do hợp lý thì anh sẽ cân nhắc sửa, chứ không nhất thiết sửa chỉ vì AI đề xuất.”

* **Sự đánh đổi thể hiện qua phản hồi:** Người thử sẵn sàng đối mặt với giao diện nhiều chữ và phức tạp hơn của Option C để đổi lấy sự bao quát toàn bài và phát hiện điểm mù, thay vì phải tốn thời gian lặp đi lặp lại thao tác chọn từng tiêu chí ở Option A/B.

---

#### Tách dữ kiện khỏi diễn giải (The 4 Cognitive Layers)

##### 1. Observed — Quan sát khách quan
* Người thử chọn Option C sau khi trải nghiệm cả 3 phương án với lý do muốn thấy tổng thể thiếu sót trên toàn bài và tiết kiệm thời gian chọn từng tiêu chí.
* Khi thao tác ở Option C, người thử dừng khoảng 20 giây trước hai khung `Nội dung hiện tại` và `Gợi ý của AI`, từ chối áp dụng bản viết sẵn và chọn tự tay sửa nội dung.
* Ở Option A, người thử khựng lại khoảng 12 giây ở bước chọn phần bài và tiêu chí, rồi hỏi người điều phối về việc phải bấm thủ công.
* Người thử chủ động hỏi về cơ chế kiểm tra lại sau khi sửa (Re-audit) và nêu rõ 4 điểm băn khoăn về độ rối giao diện, độ chính xác thực tế, việc rà soát lại và căn cứ của các nhận xét ngoài tiêu chí.

##### 2. Interpreted — Diễn giải nhận định của người làm sản phẩm
* *(Diễn giải)* Nhu cầu cốt lõi của người học sát deadline là **độ bao quát và phát hiện điểm mù** (Coverage & Blindspot Detection): họ sợ nhất là nộp thiếu phần mà mình không hay biết.
* *(Diễn giải)* Việc người thử chọn Option C không đồng nghĩa với việc họ phó mặc cho AI: họ chọn C vì khả năng "quét tổng thể", nhưng kiên quyết giữ quyền kiểm soát khâu đánh giá và viết lại nội dung để đảm bảo tính xác thực của bài làm.
* *(Diễn giải)* Khối lượng chữ lớn và các khối cảnh báo dày đặc ở Option C đang tạo ra ma sát nhận thức (cognitive overload), cần được tinh gọn lại.

##### Counter-evidence — Dữ kiện trái với kỳ vọng ban đầu
* Nhóm từng giả định rằng cơ chế quét tự động của Option C sẽ tạo ra sự tin tưởng tuyệt đối ngay lập tức. Tuy nhiên, dữ kiện thực tế cho thấy: người thử vẫn nghi ngại về độ chính xác thực tế, từ chối dùng bản viết sẵn của AI và yêu cầu phải có cơ chế xác minh lại (Re-audit) thì mới thực sự an tâm nộp bài.

##### 3. Decided — Thay đổi đáng cân nhắc sau phiên này
* **Về mặt giao diện:** Cắt giảm mật độ chữ ở Option C, gom các phát hiện lỗi thành danh sách thẻ ngắn gọn có phân cấp rõ ràng (Lỗi nghiêm trọng / Điểm cần lưu ý) để giảm cảm giác rối mắt.
* **Về mặt tính năng:** Bổ sung nút **"Quét lại sau khi sửa (Re-scan / Re-audit)"** để người dùng kiểm chứng ngay xem đoạn văn mình vừa tự sửa đã khắc phục được lỗi hay chưa.
* **Về căn cứ minh chứng:** Chỉ hiển thị các nhận xét bám sát trực tiếp vào từng dòng của rubric, loại bỏ các góp ý ngoài lề gây hoang mang.

##### 4. Still Unproven — Điều phiên này chưa thể chứng minh
* Liệu khi áp dụng vào bài tập lab thực tế với mã nguồn hoặc dữ liệu phức tạp, AI có phát hiện chính xác các lỗi logic hay sẽ đưa ra cảnh báo giả (false positives)?
* Tính năng "Quét lại sau khi sửa" có thực sự giúp người dùng tự tin bấm nộp bài hay lại kéo dài thêm vòng lặp loay hoay trước deadline?
* Liệu một giao diện kết hợp giữa khả năng quét toàn bài của C với không gian tự sửa phản biện của B có giải quyết được cả bài toán bao quát lẫn bài toán quá tải thông tin hay không?
