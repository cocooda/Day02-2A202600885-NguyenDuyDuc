# 02 - GROUP PROBLEM STATEMENT

> Nhóm: 4  
> Thành viên: Nguyễn Duy Đức · Nguyễn Hải An · Lương Đình Bút · Đoàn Thị Thu Linh · Lê Văn Quang  
> Ngày: Day 02 Lab

## Chủ đề nhóm

**Chatbot AI hỗ trợ giải đáp quy chế đào tạo cho sinh viên UTEHY**

---

# Group Convergence

## Danh sách candidate problems của nhóm

| #  | Người đưa ra      | Candidate problem                                                                             | Người gặp vấn đề                                     | Điểm nghẽn                                                                    | Cảm nhận nhanh                                           |
| -- | ----------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------- |
| 1  | Nguyễn Duy Đức    | Người đang track macro/calories không thể quyết định bữa ăn phù hợp khi ăn ngoài tại Việt Nam | Gym goer, người bulk/cut/on diet                     | Thiếu dữ liệu dinh dưỡng đáng tin cậy cho món Việt ngoài hàng                 | Pain lặp lại hằng ngày, actor rõ, metric dễ đo           |
| 2  | Nguyễn Duy Đức    | Developer mất nhiều thời gian để hiểu codebase lạ trước khi sửa bug hoặc thêm tính năng       | Intern, junior developer                             | Không có mental model về luồng code, dependency và entry point                | Pain thật, workflow rõ, cần validate thêm                |
| 3  | Nguyễn Duy Đức    | Người không có kiến thức thời trang mất nhiều thời gian quyết định mặc gì                     | Nam 18–30 tuổi                                       | Không biết outfit nào phù hợp hoàn cảnh, màu sắc và hình ảnh cá nhân          | Dễ relate, metric rõ nhưng cần kiểm tra tần suất         |
| 4  | Nguyễn Hải An     | Người bận rộn khó nắm bắt thông tin cốt lõi từ lượng tin tức lớn                              | Người làm công nghệ, nhà đầu tư, nhân viên văn phòng | Không biết đâu là tin quan trọng và đáng đọc                                  | Thu thập tin dễ, chọn đúng tin và tóm tắt mới khó        |
| 5  | Lương Đình Bút    | TA mất nhiều thời gian chấm bài và viết feedback                                              | Teaching Assistant, Mentor, Reviewer                 | Đọc bài, đối chiếu rubric và viết feedback thủ công                           | Workflow rõ, impact lớn khoảng 15h/đợt                   |
| 6  | Đoàn Thị Thu Linh | Sinh viên UTEHY khó tra cứu và hiểu quy chế đào tạo                                           | Sinh viên UTEHY                                      | Khó tra cứu, hiểu đúng quy chế, thường phải hỏi bạn bè/cố vấn/phòng đào tạo   | Actor rõ, dữ liệu có sẵn, phù hợp RAG + LLM              |
| 7  | Đoàn Thị Thu Linh | Sinh viên khó tự học và giải bài tập Deep Learning                                            | Sinh viên ngành CS/CNTT                              | Kiến thức phức tạp, nhiều khái niệm trừu tượng và toán học                    | Pain rõ, nhu cầu hỗ trợ học tập thường xuyên             |
| 8  | Đoàn Thị Thu Linh | Sinh viên khó lựa chọn tài liệu học phù hợp cho từng môn chuyên ngành                         | Sinh viên khoa CNTT                                  | Quá nhiều tài liệu trên Internet, khó biết nguồn nào phù hợp                  | Dễ đồng cảm, pain lặp lại nhiều môn                      |
| 9  | Lê Văn Quang      | Bot theo dõi sức khỏe người cao tuổi                                                          | Người cao tuổi, người thân, caregiver                | Thiếu bot nhắc thuốc, ghi nhận chỉ số, hỏi triệu chứng và cảnh báo bất thường | Có giá trị nhưng rủi ro cao                              |
| 10 | Lê Văn Quang      | Tìm quyết định cũ trong chat nhóm                                                             | Thành viên nhóm, nhóm trưởng                         | Search trong Discord/Notion kém                                               | Có thể giải bằng tagging/convention hoặc workflow search |
| 11 | Lương Đình Bút    | Thí sinh và phụ huynh mất thời gian tra cứu tuyển sinh UTEHY                                  | Học sinh THPT, phụ huynh, thí sinh                   | Thông tin tuyển sinh phân tán ở nhiều nguồn                                   | Actor rõ, dữ liệu có sẵn, phù hợp RAG                    |

---

## Gom trùng / Cluster

| Cluster                           | Candidates included                                                                                            | Pattern chung                                                      | Ghi chú                                             |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------- |
| A - Giáo dục / Học vụ UTEHY       | #6 Chatbot quy chế đào tạo, #11 Chatbot tuyển sinh UTEHY, #7 AI Tutor Deep Learning, #8 Gợi ý tài liệu học tập | Người học khó tìm, hiểu hoặc sử dụng thông tin phục vụ học tập     | Gần domain của nhóm, dễ kiểm chứng với sinh viên    |
| B - Productivity / Knowledge Work | #2 Developer hiểu codebase, #5 TA chấm bài, #10 Tìm quyết định cũ trong chat nhóm                              | Giảm thời gian đọc hiểu, tìm kiếm, đối chiếu và tổng hợp thông tin | Workflow rõ, dễ đo thời gian                        |
| C - Đời sống cá nhân              | #1 Track macro, #3 Chọn outfit                                                                                 | Hỗ trợ quyết định cá nhân hằng ngày                                | Có pain thật nhưng dữ liệu khó chuẩn hóa            |
| D - Tin tức / Thông tin nhanh     | #4 AI tóm tắt tin tức                                                                                          | Lọc, ưu tiên và tóm tắt thông tin từ nhiều nguồn                   | Phạm vi rộng, phụ thuộc dữ liệu ngoài               |
| E - Sức khỏe / Caregiving         | #9 Bot theo dõi sức khỏe người cao tuổi                                                                        | Hỗ trợ nhắc việc, ghi nhận chỉ số và cảnh báo                      | Có giá trị cao nhưng rủi ro cao, cần kiểm soát y tế |

---

## Shortlist

| Candidate                     | Vì sao vào shortlist                                                                 | Rủi ro / điều chưa rõ                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| Chatbot quy chế đào tạo UTEHY | Actor rõ, dữ liệu có sẵn, workflow rõ, pain thực tế, phù hợp RAG + LLM               | Cần kiểm soát AI trả lời sai, cần cập nhật dữ liệu khi quy chế thay đổi |
| Chatbot tuyển sinh UTEHY      | Actor rõ, dữ liệu tuyển sinh có thể thu thập từ website/đề án/thông báo, phù hợp RAG | Dữ liệu thay đổi theo năm, thông tin điểm chuẩn có tính thời vụ         |
| AI Feedback Assistant cho TA  | Workflow rõ, impact lớn, metric thời gian rõ: 15h xuống 6h/đợt                       | Cần dữ liệu bài nộp, rubric rõ, quyền truy cập repo sinh viên           |
| Developer hiểu codebase lạ    | Pain thật với intern/junior, workflow rõ, AI có thể hỗ trợ đọc code                  | Cần repo thật, có thể vướng bảo mật code                                |
| AI Tutor Deep Learning        | Pain rõ với sinh viên CNTT, nhu cầu học tập cao                                      | Phạm vi kiến thức rộng, khó đánh giá câu trả lời đúng/sai               |

---

## Score để đồng thuận

Chấm 1–5.

| Candidate                         | Actor rõ | Workflow rõ | Pain có evidence | Impact đo được | Làm trong lab | So sánh R/W/A được | Nhóm hiểu domain | Tổng |
| --------------------------------- | -------: | ----------: | ---------------: | -------------: | ------------: | -----------------: | ---------------: | ---: |
| Chatbot quy chế đào tạo UTEHY     |        5 |           5 |                5 |              5 |             5 |                  5 |                5 |   35 |
| Chatbot tuyển sinh UTEHY          |        5 |           5 |                4 |              5 |             4 |                  5 |                4 |   32 |
| AI Feedback Assistant cho TA      |        4 |           5 |                4 |              5 |             3 |                  5 |                4 |   30 |
| Developer hiểu codebase lạ        |        4 |           5 |                4 |              4 |             3 |                  5 |                4 |   29 |
| AI Tutor Deep Learning            |        4 |           4 |                4 |              3 |             3 |                  4 |                4 |   26 |
| Gợi ý tài liệu học tập            |        4 |           3 |                4 |              3 |             4 |                  3 |                4 |   25 |
| Track macro/calories              |        5 |           4 |                4 |              4 |             3 |                  4 |                2 |   26 |
| Tóm tắt tin tức                   |        4 |           3 |                3 |              3 |             3 |                  4 |                3 |   23 |
| Bot sức khỏe người cao tuổi       |        5 |           4 |                4 |              5 |             2 |                  4 |                2 |   26 |
| Tìm quyết định cũ trong chat nhóm |        4 |           4 |                4 |              4 |             4 |                  4 |                4 |   28 |
| Chọn outfit                       |        4 |           4 |                3 |              3 |             3 |                  3 |                2 |   22 |

---

## Candidate nhóm chọn

```text
Chatbot AI hỗ trợ giải đáp quy chế đào tạo cho sinh viên UTEHY
```

## Vì sao chọn candidate này?

Nhóm chọn candidate này vì:

* Actor cụ thể: sinh viên UTEHY.
* Pain rõ: sinh viên khó tra cứu và hiểu quy chế đào tạo.
* Workflow hiện tại mô tả được rõ ràng.
* Dữ liệu có sẵn: quy chế đào tạo, sổ tay sinh viên, thông báo học vụ.
* Có thể làm MVP trong phạm vi nhỏ.
* Có thể đo hiệu quả bằng thời gian tra cứu, độ chính xác và mức độ hài lòng.
* Có thể so sánh rõ giữa Rule, Workflow và Agent.
* Rủi ro có thể kiểm soát bằng RAG, trích dẫn nguồn, fallback và human review.

---

## Vì sao không chọn các candidate còn lại?

### Chatbot tuyển sinh UTEHY

Đây là candidate mạnh, có actor rõ và phù hợp RAG. Tuy nhiên, dữ liệu tuyển sinh thay đổi theo từng năm, có tính mùa vụ và cần cập nhật điểm chuẩn, phương thức xét tuyển, chỉ tiêu, ngành học. Nhóm ưu tiên chatbot quy chế đào tạo vì dữ liệu ổn định hơn và gần với trải nghiệm hiện tại của sinh viên.

### AI Feedback Assistant cho TA

Workflow rõ và impact lớn, nhưng cần dữ liệu bài nộp, rubric, quyền truy cập repo và cơ chế kiểm soát chất lượng feedback. Nếu AI nhận xét sai, sinh viên có thể bị ảnh hưởng trực tiếp đến điểm hoặc cách sửa bài.

### Developer hiểu codebase lạ

Pain thật với intern/junior developer, nhưng cần repo thật và có thể vướng vấn đề bảo mật mã nguồn. Ngoài ra, việc phân tích codebase có thể phức tạp hơn phạm vi lab.

### AI Tutor Deep Learning

Pain rõ, nhưng phạm vi kiến thức rộng. Để trả lời tốt cần slide, giáo trình, bài tập, code mẫu và tiêu chí đánh giá. Nếu AI giải thích sai kiến thức, sinh viên dễ học sai.

### Gợi ý tài liệu học tập

Có ích nhưng khó đánh giá "tài liệu phù hợp". Cần tiêu chí về trình độ, môn học, chất lượng nguồn và mục tiêu học tập.

### Track macro/calories

Pain lặp lại hằng ngày và metric rõ, nhưng dữ liệu dinh dưỡng món Việt ngoài hàng không đáng tin cậy. AI có thể phải ước lượng nhiều, dễ sai.

### Bot sức khỏe người cao tuổi

Có giá trị xã hội cao nhưng rủi ro lớn vì liên quan sức khỏe. Nếu bot cảnh báo sai hoặc bỏ sót bất thường, hậu quả nghiêm trọng hơn các bài toán học vụ.

---

# Quick Validation + Research

## Quick Validation

Nhóm chọn validation bằng khảo sát nhỏ và phỏng vấn nhanh sinh viên.

### Câu hỏi validation

1. Bạn đã từng gặp khó khăn khi tìm thông tin trong quy chế đào tạo chưa?
2. Khi có thắc mắc học vụ, bạn thường hỏi ai?
3. Bạn thường mất bao lâu để tìm được câu trả lời?
4. Nội dung nào bạn hay thắc mắc nhất?
5. Bạn có muốn dùng chatbot để hỏi quy chế đào tạo không?
6. Bạn có cần chatbot hiển thị nguồn trích dẫn không?
7. Nếu chatbot không chắc chắn, bạn muốn hệ thống xử lý thế nào?

---

## Kết quả validation giả định

| Nguồn             |                Số người / số mẫu | Tín hiệu xác nhận                                    | Tín hiệu phản bác                             | Nhóm sửa problem thế nào                                                    |
| ----------------- | -------------------------------: | ---------------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------------------- |
| Quick interview   |                      5 sinh viên | 4/5 sinh viên từng hỏi bạn bè hoặc cố vấn về quy chế | 1 sinh viên nói thường tự tìm PDF             | Nhóm nhấn mạnh pain không phải thiếu thông tin mà là khó tìm đúng thông tin |
| Mini survey       |                     20 sinh viên | 16/20 muốn có chatbot hỏi đáp học vụ                 | Một số sinh viên lo chatbot trả lời sai       | Bổ sung yêu cầu trích dẫn nguồn và fallback                                 |
| Quan sát nhóm lớp | Nhiều câu hỏi lặp lại mỗi học kỳ | Hay hỏi về đăng ký học phần, học lại, tốt nghiệp     | Không phải câu hỏi nào cũng nằm trong quy chế | Giới hạn scope: chỉ trả lời dựa trên tài liệu có sẵn                        |

---

## Insight sau validation

Pain chính không phải là "không có thông tin".

Pain chính là:

```text
Sinh viên khó tìm đúng thông tin trong quy chế đào tạo và không chắc mình đã hiểu đúng quy định.
```

Vì vậy chatbot không nên chỉ là FAQ cố định. Hệ thống cần:

* Hiểu câu hỏi tự nhiên.
* Tìm đúng đoạn quy chế liên quan.
* Trả lời ngắn gọn, dễ hiểu.
* Có nguồn trích dẫn.
* Từ chối trả lời nếu không tìm thấy thông tin chắc chắn.

---

## Research giải pháp đã có

| Nguồn / Tool / Pattern            | Họ giải quyết phần nào?             | Điểm mạnh                       | Khoảng trống / rủi ro                     | Bài học cho nhóm                       |
| --------------------------------- | ----------------------------------- | ------------------------------- | ----------------------------------------- | -------------------------------------- |
| FAQ truyền thống                  | Trả lời câu hỏi cố định             | Dễ làm, ít rủi ro               | Không hiểu cách hỏi đa dạng của sinh viên | Có thể dùng làm baseline hoặc fallback |
| Search trong PDF / website        | Tìm từ khóa trong tài liệu          | Đơn giản, không cần AI          | Phụ thuộc keyword, không hiểu ngữ nghĩa   | Chưa đủ tốt với câu hỏi tự nhiên       |
| ChatGPT / Gemini hỏi đáp tài liệu | Có thể đọc và trả lời theo tài liệu | Hiểu ngôn ngữ tự nhiên tốt      | Khó kiểm soát nguồn, có thể hallucination | Cần RAG và trích dẫn nguồn             |
| RAG Chatbot                       | Truy xuất dữ liệu rồi mới trả lời   | Phù hợp dữ liệu văn bản dài     | Cần xử lý chunking, embedding, retrieval  | Đây là pattern phù hợp nhất            |
| Agent                             | Có thể gọi tool, xử lý nhiều bước   | Mạnh khi cần hành động phức tạp | Quá phức tạp, rủi ro cao                  | Không cần cho scope hiện tại           |

---

## Research Takeaway

Nhóm không nên xây Agent phức tạp ngay từ đầu.

Hướng phù hợp nhất là:

```text
Workflow: RAG + LLM + Human Review
```

Trong đó:

* RAG giúp chatbot trả lời dựa trên tài liệu chính thức.
* LLM giúp diễn giải câu trả lời bằng ngôn ngữ tự nhiên.
* Human review giúp kiểm tra, cập nhật và giám sát chất lượng dữ liệu.

---

# Workflow + Problem Statement

## Current Workflow bản nhóm
Link ảnh workflow:
https://excalidraw.com/#json=JLNyNnx-NvCcsgtn3WeKl,ldCXIqCNz5I1AO3D1fN7ug
```text
CURRENT STATE

[Sinh viên phát sinh câu hỏi học vụ]
        ↓
[Tìm file quy chế đào tạo / hỏi bạn bè]
        ↓
[Mở PDF hoặc website liên quan]
        ↓
[Tìm kiếm thủ công bằng từ khóa]
        ↓
[Đọc điều khoản liên quan]
        ↓
[Tự diễn giải nội dung]
        ↓
[Hỏi lại lớp trưởng / cố vấn / phòng đào tạo]
        ↓
[Đưa ra quyết định]
```

---

## Chi tiết workflow hiện tại

| Bước | Actor           | Input                       | Output                 | Thời gian / tần suất | Ghi chú                             |
| ---- | --------------- | --------------------------- | ---------------------- | -------------------- | ----------------------------------- |
| 1    | Sinh viên       | Câu hỏi học vụ              | Nhu cầu tra cứu        | Xảy ra trong học kỳ  | Ví dụ: học lại, tín chỉ, tốt nghiệp |
| 2    | Sinh viên       | Website, nhóm lớp, file PDF | Nguồn tài liệu         | 2–5 phút             | Có thể không biết file nào mới nhất |
| 3    | Sinh viên       | File quy chế                | Các trang liên quan    | 5–10 phút            | PDF dài, nhiều chương               |
| 4    | Sinh viên       | Điều khoản                  | Cách hiểu cá nhân      | 5 phút               | Dễ hiểu thiếu hoặc sai              |
| 5    | Sinh viên       | Thông tin chưa chắc chắn    | Câu hỏi gửi bạn/cố vấn | 5–30 phút chờ        | Phụ thuộc người trả lời             |
| 6    | Cố vấn / bạn bè | Câu hỏi của sinh viên       | Câu trả lời            | Không cố định        | Có thể không thống nhất             |
| 7    | Sinh viên       | Câu trả lời                 | Quyết định hành động   | Không cố định        | Có rủi ro nếu hiểu sai              |

---

## Bottleneck chính

```text
Bottleneck chính nằm ở bước tìm đúng điều khoản và hiểu đúng nội dung quy chế.
```

Lý do:

* Quy chế đào tạo dài.
* Sinh viên không nhớ điều khoản nằm ở đâu.
* Cùng một nội dung có thể liên quan nhiều điều.
* Sinh viên thường hỏi bằng ngôn ngữ đời thường, không trùng keyword trong văn bản.
* Nếu hiểu sai, có thể ảnh hưởng tới đăng ký môn, học lại, cảnh báo học tập hoặc tốt nghiệp.

---

## Future Workflow bản nhóm
Link ảnh workflow: https://excalidraw.com/#json=BCPEPJAMSRAUZ8-OU4BgS,AjRDSQuV6pSDWPEedZtKHw

```text
FUTURE STATE

[Sinh viên nhập câu hỏi]
        ↓
[Chatbot nhận câu hỏi]
        ↓
[Tiền xử lý câu hỏi]
        ↓
[Retriever tìm đoạn quy chế liên quan]
        ↓
[LLM sinh câu trả lời dựa trên ngữ cảnh]
        ↓
[Hiển thị câu trả lời + nguồn trích dẫn]
        ↓
[Sinh viên đọc và quyết định]
        ↓
[Nếu không chắc → liên hệ phòng đào tạo]
```

---

## Chi tiết future workflow

| Bước | Actor / System | Input            | Output                       | Ghi chú                                         |
| ---- | -------------- | ---------------- | ---------------------------- | ----------------------------------------------- |
| 1    | Sinh viên      | Câu hỏi tự nhiên | Query                        | Ví dụ: "Em nợ 25 tín chỉ có bị cảnh báo không?" |
| 2    | Chatbot UI     | Query            | Request tới backend          | Web hoặc app                                    |
| 3    | Backend        | Query            | Embedding query              | Chuyển câu hỏi thành vector                     |
| 4    | Retriever      | Embedding        | Top-k đoạn quy chế liên quan | Tìm kiếm trong vector database                  |
| 5    | LLM            | Query + context  | Draft answer                 | Chỉ trả lời dựa trên context                    |
| 6    | System         | Draft answer     | Final answer + citation      | Có điều khoản/trang/tài liệu                    |
| 7    | Sinh viên      | Câu trả lời      | Hiểu quy định                | Có thể kiểm tra nguồn                           |
| 8    | Fallback       | Không đủ context | Từ chối trả lời chắc chắn    | Hướng dẫn liên hệ phòng đào tạo                 |

---

## Before / After Impact

| Metric                   |                          Trước |                  Sau kỳ vọng | Ghi chú                                      |
| ------------------------ | -----------------------------: | ---------------------------: | -------------------------------------------- |
| Số bước chính            |                              7 |                            5 | Giảm thao tác tìm kiếm thủ công              |
| Thời gian tra cứu        |                     10–20 phút |                     < 1 phút | Với câu hỏi phổ biến                         |
| Số bước thủ công         |                            6–7 |                          1–2 | Sinh viên chỉ cần đặt câu hỏi và đọc kết quả |
| Độ nhất quán câu trả lời | Thấp / phụ thuộc người trả lời |                      Cao hơn | Dựa trên cùng một nguồn quy chế              |
| Tỷ lệ hỏi lại cố vấn     |                            Cao |                         Giảm | Chatbot xử lý câu hỏi phổ biến               |
| Risk mới                 |          Hiểu sai do người đọc | AI trả lời sai/hallucination | Cần RAG, trích dẫn, fallback                 |

---

# Boundary

Chatbot **được phép**:

* Trả lời câu hỏi dựa trên quy chế đào tạo.
* Tóm tắt điều khoản bằng ngôn ngữ dễ hiểu.
* Trích dẫn nguồn liên quan.
* Gợi ý người dùng kiểm tra lại với Phòng Đào tạo nếu câu hỏi nằm ngoài dữ liệu.

Chatbot **không được phép**:

* Tự đăng ký học phần.
* Tự hủy học phần.
* Tự sửa điểm.
* Tự quyết định sinh viên có tốt nghiệp hay không nếu thiếu dữ liệu cá nhân.
* Trả lời các câu hỏi không có trong tài liệu.
* Thay thế quyết định chính thức của nhà trường.

---

## Problem Statement v0

| Field          | Nội dung                                                                                  |
| -------------- | ----------------------------------------------------------------------------------------- |
| Actor          | Sinh viên UTEHY                                                                           |
| Workflow       | Sinh viên có câu hỏi học vụ → tìm PDF → đọc quy chế → tìm điều khoản → hỏi lại người khác |
| Bottleneck     | Khó tìm đúng điều khoản và hiểu đúng nội dung quy chế                                     |
| Impact         | Mất thời gian, dễ hiểu sai, tăng tải cho cố vấn và phòng đào tạo                          |
| Success Metric | Giảm thời gian tra cứu xuống dưới 1 phút, accuracy ≥ 85%                                  |
| Boundary       | Chỉ trả lời dựa trên tài liệu quy chế đào tạo                                             |

---

## Problem Statement v1

| Field                        | Nội dung                                                                                                                                                  |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Actor                        | Sinh viên UTEHY, đặc biệt là sinh viên cần tra cứu thông tin về đăng ký học phần, học lại, cảnh báo học tập và tốt nghiệp                                 |
| Workflow                     | Sinh viên phát sinh câu hỏi học vụ → tìm tài liệu quy chế → đọc và tìm điều khoản → tự diễn giải → hỏi lại bạn bè/cố vấn/phòng đào tạo                    |
| Bottleneck                   | Bước tìm đúng điều khoản và hiểu đúng nội dung quy chế mất thời gian, vì tài liệu dài và câu hỏi của sinh viên thường không trùng từ khóa trong văn bản   |
| Impact                       | Mỗi lần tra cứu mất 10–20 phút; câu trả lời từ nhiều nguồn có thể không thống nhất; cố vấn học tập và phòng đào tạo phải trả lời nhiều câu hỏi lặp lại    |
| Success Metric               | Response time < 5 giây; thời gian người dùng nhận câu trả lời < 1 phút; accuracy ≥ 85% trên bộ 50–100 câu hỏi kiểm thử; satisfaction ≥ 4/5                |
| Boundary                     | Chatbot chỉ trả lời dựa trên tài liệu được cung cấp, không thay thế quyết định chính thức của nhà trường, không thực hiện hành động học vụ thay sinh viên |
| AI intervention point        | Sau khi sinh viên nhập câu hỏi, AI hỗ trợ truy xuất nội dung liên quan và sinh câu trả lời có trích dẫn                                                   |
| Mức chọn                     | Workflow                                                                                                                                                  |
| Rủi ro & người thật kiểm tra | Rủi ro hallucination, trả lời thiếu ngữ cảnh hoặc dùng tài liệu cũ. Admin/cán bộ phụ trách cần cập nhật dữ liệu và kiểm tra câu hỏi có phản hồi xấu       |

---

# Rule / Workflow / Agent + Decision

## Ma trận độ phù hợp với AI

| Tiêu chí                                   | Đánh giá                                                                          |
| ------------------------------------------ | --------------------------------------------------------------------------------- |
| Độ mơ hồ                                   | Trung bình. Câu hỏi của sinh viên đa dạng nhưng câu trả lời phải dựa trên quy chế |
| Độ phức tạp                                | Trung bình. Có các bước truy xuất, tổng hợp và trả lời                            |
| Có cần tự quyết định bước tiếp theo không? | Không                                                                             |
| Có cần gọi nhiều công cụ phức tạp không?   | Không ở MVP                                                                       |
| Có cần human review không?                 | Có, ở bước cập nhật dữ liệu và kiểm tra chất lượng                                |

Bài toán nằm ở ô:

```text
Workflow có AI hỗ trợ một bước quan trọng
```

---

## So sánh Rule / Workflow / Agent

| Mức      | Phương án cho bài toán nhóm                                                      | Khi nào đủ                                                                           | Rủi ro                                                         | Chọn?                          |
| -------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------- | ------------------------------ |
| Rule     | FAQ cố định, keyword matching, menu chọn chủ đề                                  | Đủ nếu câu hỏi ít, cố định và người dùng hỏi đúng từ khóa                            | Không hiểu cách hỏi tự nhiên, khó bao phủ nhiều cách diễn đạt  | Không chọn làm giải pháp chính |
| Workflow | RAG + LLM: nhận câu hỏi → truy xuất quy chế → sinh câu trả lời → trích dẫn nguồn | Phù hợp khi dữ liệu là văn bản dài, câu hỏi đa dạng nhưng cần trả lời dựa trên nguồn | Có thể retrieve sai đoạn hoặc LLM diễn giải sai nếu prompt kém | Chọn                           |
| Agent    | Agent tự gọi API, kiểm tra dữ liệu cá nhân, thực hiện thủ tục học vụ             | Phù hợp nếu hệ thống cần đăng ký môn, kiểm tra điểm cá nhân, gửi yêu cầu hành chính  | Quá phức tạp, rủi ro cao, cần quyền truy cập hệ thống trường   | Không chọn ở MVP               |

---

## Vì sao chọn Workflow?

Nhóm chọn Workflow vì:

* Bài toán có quy trình rõ: hỏi → tìm → trả lời.
* Dữ liệu đầu vào là tài liệu văn bản chính thức.
* LLM hữu ích ở bước hiểu câu hỏi và diễn giải câu trả lời.
* Retriever hữu ích ở bước tìm đúng đoạn quy chế.
* Không cần agent tự ra quyết định hoặc thực hiện hành động.
* Human review có thể kiểm soát rủi ro.

---

## Vì sao không chọn Rule đơn thuần?

Rule có thể xử lý một số FAQ phổ biến, nhưng không đủ vì sinh viên có nhiều cách hỏi khác nhau.

Ví dụ cùng một ý:

* "Khi nào bị cảnh báo học tập?"
* "Em nợ 25 tín chỉ thì có sao không?"
* "Học yếu quá có bị đuổi học không?"
* "Tín chỉ nợ nhiều có bị cảnh báo không?"

Nếu dùng rule/keyword đơn thuần, hệ thống cần viết rất nhiều luật và vẫn dễ bỏ sót.

---

## Vì sao không chọn Agent?

Agent chỉ cần thiết nếu chatbot phải:

* Kiểm tra điểm cá nhân.
* Kiểm tra học phí.
* Đăng ký hoặc hủy học phần.
* Gửi email cho phòng đào tạo.
* Tạo yêu cầu hành chính.

Trong scope hiện tại, chatbot chỉ cần giải đáp dựa trên quy chế, nên Agent là quá mức cần thiết.

---

# Final Decision Checklist

| Câu hỏi                                      | Yes / Not Yet / No   | Ghi chú                                                  |
| -------------------------------------------- | -------------------- | -------------------------------------------------------- |
| Actor và workflow đã rõ chưa?                | Yes                  | Actor là sinh viên UTEHY, workflow hiện tại rõ           |
| Baseline và success metric đã đo được chưa?  | Yes                  | Có thể đo thời gian tra cứu, accuracy, satisfaction      |
| Có data/input đủ dùng chưa?                  | Yes                  | Có quy chế đào tạo và có thể bổ sung tài liệu học vụ     |
| Nếu AI sai, hậu quả có chấp nhận được không? | Yes, nếu có boundary | Chatbot chỉ tư vấn, không thay thế quyết định chính thức |
| Có người review/owner vận hành không?        | Not Yet              | Cần admin/cán bộ phụ trách cập nhật tài liệu             |
| Có cách non-AI đơn giản hơn không?           | Yes                  | FAQ, website tra cứu, nhưng kém linh hoạt hơn            |

---

## Decision

```text
GO với scope nhỏ
```

## Pilot nhỏ nhất

* Chỉ sử dụng 1 bộ tài liệu quy chế đào tạo hiện hành của UTEHY.
* Chỉ hỗ trợ các câu hỏi về:
  - điều kiện học vụ;
  - cảnh báo học tập;
  - số tín chỉ;
  - điều kiện tốt nghiệp.
* Chạy thử với khoảng 20–30 câu hỏi thực tế từ sinh viên.
* Đo:
  - thời gian tìm câu trả lời;
  - độ chính xác;
  - mức độ hài lòng của người dùng.

## Exit / Rollback

* Nếu độ chính xác dưới 80% sau giai đoạn pilot, quay về giải pháp FAQ + search theo từ khóa.
* Nếu chatbot thường xuyên trả lời không có nguồn hoặc trích dẫn sai tài liệu, không cho phép sử dụng như công cụ tư vấn.
* Nếu thời gian tìm câu trả lời không cải thiện đáng kể so với cách hiện tại, dừng mở rộng phạm vi.

## Decision Rationale

* Problem rõ ràng và có người dùng thực tế.
* Workflow hiện tại có bottleneck ở bước đọc tài liệu dài và đối chiếu nhiều điều khoản.
* Dữ liệu đầu vào có sẵn và tương đối ổn định.
* AI chỉ giải quyết một bước cụ thể trong workflow: truy xuất và tổng hợp thông tin từ tài liệu.
* Có cơ chế kiểm soát bằng RAG, trích dẫn nguồn và human review.
* MVP có thể triển khai với phạm vi nhỏ trước khi mở rộng sang toàn bộ quy chế và tài liệu học vụ.

---

# MVP / Pilot nhỏ nhất

## Scope MVP

MVP chỉ tập trung vào 5 nhóm câu hỏi phổ biến:

1. Đăng ký học phần.
2. Học lại và cải thiện điểm.
3. Cảnh báo học tập.
4. Điều kiện tốt nghiệp.
5. Khóa luận tốt nghiệp.

---

## Dữ liệu dùng trong MVP

* Quy chế đào tạo trình độ đại học của UTEHY.
* Một số FAQ học vụ do nhóm tự xây dựng.
* Bộ câu hỏi kiểm thử 50–100 câu.

---

## Workflow kỹ thuật MVP

```text
PDF Quy chế
    ↓
Tách text
    ↓
Chunking theo điều/khoản
    ↓
Embedding
    ↓
Vector Database
    ↓
Retriever
    ↓
LLM
    ↓
Câu trả lời + trích dẫn
```

---

## Công nghệ đề xuất

| Thành phần      | Công nghệ đề xuất                    |
| --------------- | ------------------------------------ |
| Frontend        | Streamlit hoặc React                 |
| Backend         | Python FastAPI                       |
| RAG framework   | LangChain hoặc LlamaIndex            |
| Vector Database | FAISS hoặc ChromaDB                  |
| LLM             | Gemini / GPT / Llama                 |
| Evaluation      | Bộ câu hỏi test + khảo sát sinh viên |

---

# Evaluation Plan

## Bộ câu hỏi kiểm thử

Ví dụ câu hỏi:

1. Một học kỳ được đăng ký tối đa bao nhiêu tín chỉ?
2. Học kỳ hè được đăng ký tối đa bao nhiêu tín chỉ?
3. Khi nào sinh viên bị cảnh báo học tập?
4. Bị cảnh báo mấy lần thì buộc thôi học?
5. Điều kiện làm khóa luận tốt nghiệp là gì?
6. Học cải thiện điểm có được lấy điểm cao nhất không?
7. Sinh viên có IELTS 4.5 có được miễn tiếng Anh không?
8. Khi nào được rút học phần?
9. Học phần tự chọn không đạt thì xử lý như thế nào?
10. Thời gian tối đa hoàn thành chương trình là bao lâu?

---

## Tiêu chí đánh giá

| Tiêu chí          | Cách đo                                                |
| ----------------- | ------------------------------------------------------ |
| Accuracy          | So sánh câu trả lời với đáp án chuẩn                   |
| Retrieval Quality | Kiểm tra đoạn quy chế được truy xuất có đúng không     |
| Response Time     | Đo thời gian từ lúc hỏi đến lúc trả lời                |
| Citation Quality  | Câu trả lời có trích dẫn đúng nguồn không              |
| User Satisfaction | Khảo sát sinh viên sau khi dùng thử                    |
| Fallback Rate     | Tỷ lệ câu hỏi chatbot từ chối trả lời vì thiếu dữ liệu |

---

## Ngưỡng thành công

| Metric             |                 Target |
| ------------------ | ---------------------: |
| Accuracy           |                  ≥ 85% |
| Response Time      |               < 5 giây |
| Satisfaction       |                  ≥ 4/5 |
| Coverage           | ≥ 80% câu hỏi phổ biến |
| Hallucination Rate |                  < 10% |

---

# Risk & Mitigation

| Rủi ro                    | Ảnh hưởng                            | Cách giảm thiểu                    |
| ------------------------- | ------------------------------------ | ---------------------------------- |
| AI trả lời sai            | Sinh viên hiểu sai quy định          | RAG, trích dẫn nguồn, fallback     |
| Dữ liệu cũ                | Trả lời theo quy chế hết hiệu lực    | Có quy trình cập nhật tài liệu     |
| Câu hỏi ngoài phạm vi     | Chatbot trả lời bừa                  | Từ chối trả lời nếu không có nguồn |
| Trích dẫn sai             | Mất niềm tin người dùng              | Kiểm thử citation                  |
| Sinh viên quá tin chatbot | Dùng sai trong quyết định quan trọng | Disclaimer: chỉ mang tính hỗ trợ   |

---

# Kết luận nhóm

Nhóm lựa chọn bài toán **Chatbot AI hỗ trợ giải đáp quy chế đào tạo cho sinh viên UTEHY** vì đây là bài toán có actor rõ, workflow rõ, dữ liệu sẵn có và có giá trị thực tế.

Bài toán không cần Agent ở giai đoạn đầu, vì hệ thống không thực hiện hành động thay người dùng mà chỉ hỗ trợ truy xuất và giải thích thông tin.

Giải pháp phù hợp nhất là:

```text
Workflow sử dụng RAG + LLM
```

Trong đó AI được đặt đúng vào bottleneck: giúp sinh viên tìm đúng điều khoản và hiểu đúng nội dung quy chế nhanh hơn.

Quyết định cuối cùng của nhóm là:

```text
GO với scope nhỏ
```

Pilot đầu tiên sẽ tập trung vào các câu hỏi phổ biến về đăng ký học phần, học lại, cảnh báo học tập, tốt nghiệp và khóa luận.

---

*Day 02 Lab — Group Problem Statement*