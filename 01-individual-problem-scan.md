# 01 — Individual Problem Scan

> Học viên: 2A202600885 - Nguyễn Duy Đức  
> Ngày: Day 02 Lab  
> Bối cảnh: Sinh viên CNTT tại HUST, từng thực tập Fullstack Developer, hiện theo chương trình AI Thực Chiến và tự rèn luyện AI Engineering.

---

## Bảng Scan Rộng — 10 Problems

> Tôi tự scan trước khi hỏi AI. Mỗi problem dưới đây đến từ trải nghiệm thật trong tuần gần nhất.

| # | Lăng kính | Problem quan sát được | Ai đang đau? | Dấu hiệu thật |
|---|---|---|---|---|
| 1 | Lặp lại | Mỗi khi set up môi trường AI mới (CUDA, PyTorch, GPU driver) phải tra lại cùng một bộ lệnh fix conflict vì version thay đổi liên tục | Bản thân + các bạn trong nhóm project | Đã xảy ra 5–6 lần trong 2 tháng; mỗi lần mất 30–90 phút |
| 2 | Tốn thời gian | Onboarding codebase legacy tại công ty: phải đọc hàng trăm file để hiểu một bug nhỏ vì không có documentation mô tả business logic | Intern mới, junior dev | Tuần đầu tại Sapo mất ~3 ngày chỉ để hiểu flow login/auth |
| 3 | Lặp lại | Viết unit test cho API endpoint theo cùng một cấu trúc, chỉ khác tên route và payload — lặp lại mỗi khi thêm module mới | Bản thân khi viết backend | Đã viết >10 bộ test theo cùng pattern trong 2 tháng thực tập |
| 4 | AI có thể tốt hơn | Khi dùng Cursor/Copilot để hỏi về codebase tại công ty, AI trả lời sai vì không biết schema database, business rule và cấu trúc service nội bộ → phải copy-paste context thủ công mỗi lần | Bản thân + các intern dùng AI coding tools | Xảy ra mỗi ngày; mỗi lần mất 5–15 phút chuẩn bị context |
| 5 | Tốn thời gian | Người đang track macro/calories (gym goer, on diet) không thể quyết định bữa ăn tiếp theo nhanh vì phải nhẩm tính macro còn lại rồi đối chiếu với đồ ăn thực tế gần đó — mà đồ ăn Việt Nam không có nhãn dinh dưỡng | Bản thân + bạn bè tập gym, người đang cut/bulk/on diet | Xảy ra 2–3 lần/ngày, mỗi lần mất 5–15 phút; thường bỏ plan tracking vì friction quyết định quá cao |
| 6 | Pain từ người khác | Trong nhóm project môn học, các thành viên code style khác nhau → review PR mất nhiều thời gian vì phải sửa format, không phải logic | Cả nhóm project | Có comment "nhức mắt" về indentation/naming lặp lại trong mọi sprint |
| 7 | Tốn thời gian | Khi có ý tưởng side project, không biết scope thật sự là bao nhiêu → hay ước lượng thiếu rồi bỏ giữa chừng vì project lớn hơn 1 ngày làm | Bản thân + bạn bè developer | Graveyard >5 project chưa hoàn thiện trong 1 năm |
| 8 | Pain từ người khác | Nhóm hardware–software trong IoT project: bên hardware đổi pin/sensor mà không thông báo rõ → bên firmware debug mãi không ra vì không biết lỗi là code hay dây lỏng | Cả nhóm project embedded + app | Xảy ra 3–4 lần trong project; mỗi lần mất 1–2 tiếng debug sai hướng |
| 9 | AI có thể tốt hơn | Thông tin quan trọng, yêu cầu thay đổi bị chôn sâu trong thread Discord/Zalo dài hàng trăm tin nhắn → không tìm lại được khi cần | Bản thân, bạn cùng nhóm | Mỗi tuần mất 10–20 phút lục lại chat |
| 10 | Tốn thời gian | Người không có kiến thức thời trang mất rất nhiều thời gian để quyết định mặc gì cho một dịp cụ thể dù trong tủ đã có đủ quần áo. | Bản thân + người không quan tâm fashion nhưng vẫn muốn ăn mặc đẹp khi đi chơi, hẹn hò hoặc tham dự sự kiện. | Mất khoảng 45–90 phút chuẩn bị trước mỗi buổi đi chơi; thường phải thử nhiều outfit, chụp ảnh gửi bạn bè hỏi ý kiến rồi vẫn không chắc lựa chọn. |

---

## Chọn Top 3

Tiêu chí lọc: actor rõ, workflow có thể vẽ, bottleneck cụ thể, impact đo được, phân biệt được No AI / Rule / Workflow / Agent.

| Rank | Problem | Vì sao chọn | Điều còn chưa chắc |
|---|---|---|---|
| 1 | **Meal Decision cho người track nutrition** (#5) | Pain hàng ngày, không phân biệt tuổi hay nghề nghiệp — ai đang track macro mà ăn đồ Việt đều gặp; metric rõ (thời gian quyết định); AI có vai trò thật vì bài toán là fuzzy matching trên data không có label | Dữ liệu macro đồ ăn Việt Nam (cơm bình dân, bún, bánh mì) không có nguồn chuẩn — cần estimation strategy |
| 2 | **Codebase Mental Model Builder** (#4b) | Pain xảy ra với cả developer explore repo GitHub lạ lẫn intern onboarding codebase công ty; GPT không làm được vì thiếu static analysis thật; metric rõ (thời gian đến "biết cần sửa/đọc file nào") | Cần validate thêm với developer không phải intern: liệu pain ở GitHub use case có thật nặng bằng company use case không |
| 3 | **Personal Wardrobe Decision Assistant** (#10) | Pain xảy ra với nam giới bất kỳ tuổi nào không theo dõi thời trang; metric rõ (thời gian chuẩn bị); bottleneck dễ isolate (đánh giá outfit phù hợp hoàn cảnh); không overlap với Card #1 và #2 | Người dùng có chịu bỏ thời gian khai báo tủ đồ một lần không, hay friction onboarding quá cao |

---

## Problem Card #1 — Meal Decision Engine cho Người Track Nutrition

```
┌──────────────────────────────────────────────────────────────┐
│ PROBLEM CARD #1                                              │
│                                                              │
│ Problem 1 câu:                                               │
│ Người đang track macro (gym goer, on diet) không thể        │
│ quyết định bữa ăn tiếp theo trong dưới 1 phút vì            │
│ đồ ăn Việt Nam ngoài hàng không có nhãn dinh dưỡng —        │
│ buộc phải Google từng món và ước lượng thủ công.             │
│                                                              │
│ Ai đang đau?                                                 │
│ Gym goer và người on diet đang track macro/calories,         │
│ ăn chủ yếu từ quán cơm, bún, bánh mì, hoặc Grab Food.      │
│                                                              │
│ Workflow hiện tại:                                           │
│ 1. Kiểm macro còn lại (app hoặc nhẩm)                       │
│ → 2. Nhìn options gần đó                                     │
│ → 3. Google macro từng món (5–8 phút)                        │
│ → 4. Ước lượng khẩu phần thủ công, thường sai              │
│ → 5. Chọn bừa hoặc bỏ tracking hôm đó                      │
│                                                              │
│ Bước nghẽn nhất: Bước 3–4 (5–15 phút/bữa)                 │
│                                                              │
│ Đo thành công bằng gì?                                       │
│ Thời gian quyết định: từ 5–15 phút → dưới 60 giây          │
│ Tỉ lệ ngày hit >80% macro target (secondary)                │
│                                                              │
│ Quick gut: □ No AI  □ Rule  ■ Workflow  □ Agent             │
└──────────────────────────────────────────────────────────────┘
```

**Problem 1 câu:**  
Người đang track macro (gym goer bulk/cut, người on diet) không thể đưa ra quyết định bữa ăn phù hợp trong dưới 1 phút khi ăn ngoài tại Việt Nam — vì đồ ăn thực tế (cơm bình dân, bún, bánh mì, Grab) không có nhãn dinh dưỡng, buộc phải Google và ước lượng thủ công mỗi bữa, dẫn đến bỏ plan giữa chừng.

**Actor:**  
Người đang chủ động track macro hoặc calories với mục tiêu cụ thể (tăng cơ, giảm mỡ, on diet theo chỉ định) — không phân biệt tuổi hay nghề nghiệp. Ăn chủ yếu từ đồ ăn ngoài hàng, không meal prep hàng ngày. Ngân sách là một constraint thực tế nhưng không phải core pain.

**Thời điểm / bối cảnh:**  
Trước mỗi bữa ăn trong ngày — 2–3 lần/ngày. Đặc biệt nặng vào bữa sau tập gym khi cần nạp protein nhanh nhưng macro budget còn lại trong ngày đã không đều.

**Current workflow:**

```
1. Mở app tracking (MyFitnessPal / MacroFactor / nhẩm): còn bao nhiêu protein/carb/fat?
2. Nhìn xung quanh hoặc mở Grab để thấy options thực tế gần đó
3. Google từng món: "protein trong cơm gà", "calo bún bò"  ← bắt đầu mất thời gian
4. Kết quả Google cho số trung bình — khẩu phần thực tế khác, ước lượng sai
5. Tính nhẩm: nếu chọn món A thì macro còn lại bữa tối có hợp không?
6. Quyết định sau 5–15 phút, hoặc bỏ tracking luôn hôm đó vì quá mệt
```

**Bottleneck:**  
Bước 3–5: không có database macro thực tế cho đồ ăn Việt Nam theo khẩu phần thật → mọi ước lượng đều thủ công và không tin cậy. Đây là lý do tại sao MyFitnessPal hoặc MacroFactor không giải được bài toán này — chúng track cái đã ăn, không giúp quyết định ăn gì tiếp theo với đồ ăn không có label.

**Impact:**  
- 2–3 lần/ngày × 5–15 phút = 10–45 phút/ngày mất vào quyết định ăn uống  
- Friction cao → người dùng bỏ tracking sau vài ngày dù có motivation ban đầu  
- Không có app nào trên thị trường giải đúng bài toán này cho đồ ăn Việt Nam

**Success metric:**  
- **Primary:** Thời gian từ "cần quyết định ăn gì" đến "có lựa chọn cụ thể": từ 5–15 phút → dưới 60 giây  
- **Secondary:** Số ngày/tuần người dùng hit >80% macro target sau 2 tuần dùng tool so với 2 tuần trước

**Non-AI alternative:**  
Meal prep cuối tuần với fixed macro. Giải được ~60% case nhưng mất hoàn toàn tính linh hoạt, không adapt được khi ăn ngoài hoặc thay đổi lịch tập. Không scalable cho người bận.

**AI hypothesis:**  
AI nhận input tự nhiên ("còn 40g protein, đang gần Lê Văn Lương, budget 70k") → tra Vietnamese food macro database (ước lượng từ ingredients nếu không có nhãn) → rank top 3 options theo macro fit × budget × khoảng cách. Người dùng chọn và tự đặt/đi ăn. AI không tự order. Macro estimate được hiển thị kèm confidence level ("ước lượng ±15%") để người dùng biết độ tin cậy.

**Quick gut:** Workflow

---

### Draft Workflow — Card #1

```
CURRENT STATE — 5–15 phút/bữa

[Kiểm macro còn lại trong ngày: 1–2']
→ [Xem options gần đó (Grab / nhìn xung quanh): 1–2']
→ [Google macro từng món: 3–8']            ← BOTTLENECK
→ [Ước lượng khẩu phần thủ công (hay sai): 2–3']
→ [Tính nhẩm: có fit macro plan không?: 1–2']
→ [Quyết định / bỏ tracking hôm đó]

Kết quả thường: ước lượng sai ±30% hoặc bỏ plan vì quá mệt.

─────────────────────────────────────────────────

FUTURE STATE — dưới 60 giây/bữa

[Kiểm macro còn lại: 10"]
→ [Nhập vào tool: "còn 40g protein, gần Lê Văn Lương, 70k": 10"]
→ [AI tra VN food database + ước lượng macro theo khẩu phần thật: 15"]
→ [AI trả về top 3 options xếp theo macro fit × budget × khoảng cách: 5"]
   Ví dụ: "Cơm gà (quán X, 300m): ~38g protein, 55k ✓
           Bún bò (Grab): ~22g protein, 65k △ protein thấp
           Cơm tấm sườn: ~30g protein, 60k △ fat cao"
→ [User chọn, tự đặt/đi ăn: 10"]
→ [Log vào app tracking: 10"]

Fallback:
Nếu không tìm được option đủ macro → gợi ý add-on
(ví dụ: "chọn bún bò + thêm 2 quả trứng để đủ protein").
Nếu database thiếu món → user nhập macro thủ công,
hệ thống lưu lại để improve.
Nếu AI estimate sai rõ ràng → user flag, hệ thống update.
```

---

## Problem Card #2 — Codebase Mental Model Builder

```
┌──────────────────────────────────────────────────────────────┐
│ PROBLEM CARD #2                                              │
│                                                              │
│ Problem 1 câu:                                               │
│ Developer mất 30–90 phút để hiểu đủ một codebase lạ         │
│ (GitHub repo mới nổi hoặc codebase công ty) để biết         │
│ mình cần đọc/sửa file nào — vì không có công cụ nào         │
│ tạo mental model từ code thật, chỉ từ README.               │
│                                                              │
│ Ai đang đau?                                                 │
│ Developer explore repo GitHub trending; intern/junior        │
│ onboarding codebase công ty lần đầu.                        │
│                                                              │
│ Workflow hiện tại:                                           │
│ 1. Mở repo / nhận task mới                                   │
│ → 2. Đọc README (viết cho người đã biết context)            │
│ → 3. Clone, mở folder — không rõ entry point                │
│ → 4. Hỏi GPT — GPT đọc README, không biết call graph thật  │
│ → 5. Mò code file đến khi tìm được điểm cần sửa            │
│                                                              │
│ Bước nghẽn nhất: Bước 3–5 (30–90 phút/codebase lạ)        │
│                                                              │
│ Đo thành công bằng gì?                                       │
│ Thời gian đến "biết cần đọc/sửa file nào":                  │
│ từ 30–90 phút → dưới 5 phút                                 │
│                                                              │
│ Quick gut: □ No AI  □ Rule  ■ Workflow  □ Agent             │
└──────────────────────────────────────────────────────────────┘
```

**Problem 1 câu:**  
Developer mất 30–90 phút để xây dựng mental model đủ dùng về một codebase lạ — dù là GitHub repo hot mới nổi hay codebase công ty khi onboarding — vì không có công cụ nào tạo mental model từ code thật (call graph, dependency, entry point thực tế). GPT chỉ đọc README và text, không chạy static analysis để biết file nào thực sự gọi file nào.

**Actor:**  
Hai use case, cùng một underlying pain:
- **Developer/AI learner** thấy repo GitHub trending và muốn evaluate trong 5 phút thay vì 1 tiếng
- **Intern/junior dev** nhận task đầu tiên tại công ty và cần biết mình phải đụng vào phần nào của codebase

Bản thân gặp cả hai: mỗi tuần có 4–5 repo mới phục vụ cho phát triển AI, và mất nhiều ngày trên công ty chỉ để hiểu flow cơ bản.

**Thời điểm / bối cảnh:**  
- GitHub: khi thấy repo trên GitHub Trending, Hacker News, hoặc bạn share Discord — xảy ra 3–5 lần/tuần  
- Company: khi nhận task mới liên quan đến module chưa từng đụng — xảy ra 2–3 lần/tuần với intern

**Current workflow:**

```
1. Mở GitHub repo / nhận task với codebase lạ
2. Đọc README — thường viết cho người đã biết context, thiếu "file này nối với file kia như thế nào"
3. Clone về máy, mở folder: 20–50 file, không rõ bắt đầu từ đâu
4. Hỏi GPT: "repo này hoạt động thế nào?"
   → GPT chỉ đọc được README và file bạn paste — không biết call graph thật
   → Trả lời đúng về concept nhưng sai về structure thực tế
5. Mò code: đọc file này → thấy import → tìm file kia → lặp lại
6. Sau 30–90 phút mới biết mình cần đụng vào file nào
```

**Bottleneck:**  
Bước 3–5: không có lớp trung gian nào chạy static analysis thật để extract call graph, dependency tree, entry point thực tế — rồi dùng LLM giải thích dựa trên graph đó. GPT đọc text, không đọc được structure của code đang chạy.

**Impact:**  
- GitHub use case: 30–90 phút/repo × 4–5 repo/tuần = 2–7 tiếng/tuần evaluate tool mới  
- Company use case: 3 ngày đầu onboarding mất phần lớn vào việc này  
- Nhiều repo đáng dùng bị bỏ qua vì "đọc không hiểu structure" — không phải vì concept khó

**Success metric:**  
- **Primary:** Thời gian từ "mở repo lạ" đến "biết cần đọc/sửa file nào": từ 30–90 phút → dưới 5 phút  
- **Secondary (company):** Số lần interrupt senior dev để hỏi "file này ở đâu, service này do ai quản" trong tuần đầu: giảm >60%

**Non-AI alternative:**  
Đọc kỹ README + tìm blog giải thích (GitHub) / viết ADR + onboarding doc (company). Đều có vấn đề: README viết cho người đã biết, blog không luôn tồn tại, doc nội bộ lỗi thời nhanh.

**AI hypothesis:**  
Tool clone repo (public URL) hoặc nhận local folder upload → chạy static analysis (tree-sitter/ast-grep) để extract call graph thật, dependency tree, entry points → LLM giải thích dựa trên graph thực tế, không phải README. Output: "file A gọi B gọi C, entry point là X, nếu bạn muốn thêm feature Y thì chỉ cần đụng vào 3 file này." Người dùng đọc và navigate. Tool không tự sửa code.

Khác GPT ở điểm cốt lõi: **chạy static analysis thật** thay vì chỉ đọc text — nên biết được call graph, dependency thực tế, không phải những gì tác giả chọn viết vào README.

**Quick gut:** Workflow (static analysis = Rule, LLM giải thích graph = Workflow)

---

### Draft Workflow — Card #2

```
CURRENT STATE — 30–90 phút/codebase lạ

[Mở repo / nhận task mới]
→ [Đọc README: 10–20'] — viết cho người đã biết, thiếu call graph
→ [Clone, mở folder, không rõ entry point: 5–10']
→ [Hỏi GPT → GPT đọc README, trả lời sai structure: 5']
→ [Mò code thủ công: đọc file → import → file khác: 20–60']  ← BOTTLENECK
→ [Cuối cùng tìm được điểm cần đọc/sửa]

Kết quả: mất 30–90 phút, nhiều lần đi sai hướng.

─────────────────────────────────────────────────

FUTURE STATE — dưới 5 phút/codebase lạ

[Mở repo / nhận task mới]
→ [Paste GitHub URL hoặc upload local folder vào tool: 10"]
→ [Tool clone + chạy static analysis (tree-sitter): 30–60"]
→ [LLM nhận call graph thật + giải thích theo mục đích người hỏi: 1–2']
   Output: "Entry point: main.py → router.py → auth_service.py
            Nếu bạn muốn sửa login flow: chỉ cần đọc auth_service + user_model"
→ [Developer đọc, navigate đúng file ngay: 1–2']
→ [Hỏi thêm nếu cần: "file X làm gì cụ thể?": 1']

Fallback:
Nếu repo quá lớn (>500 file) → tool chỉ analyze top-level modules,
báo rõ scope và để user chọn module cần drill down.
Nếu static analysis không parse được (ngôn ngữ lạ) → fallback về
README + file tree, báo rõ "partial context, độ tin cậy thấp hơn".
Nếu call graph sai → user flag file cụ thể, tool re-analyze.
```

---

## Problem Card #3 — Personal Wardrobe Decision Assistant

```
┌──────────────────────────────────────────────────────────────┐
│ PROBLEM CARD #3                                              │
│                                                              │
│ Problem 1 câu:                                               │
│ Người không có kiến thức thời trang mất 45–90 phút để       │
│ quyết định mặc gì cho một dịp cụ thể dù trong tủ đã có      │
│ đủ quần áo, vì họ không biết outfit nào phù hợp với         │
│ hoàn cảnh, màu sắc và hình ảnh bản thân.                    │
│                                                              │
│ Ai đang đau?                                                 │
│ Nam 18–30 tuổi, không theo dõi thời trang, muốn ăn          │
│ mặc ổn khi đi chơi/hẹn hò/sự kiện.                         │
│                                                              │
│ Workflow hiện tại:                                           │
│ 1. Có lịch đi chơi hoặc sự kiện                             │
│ → 2. Mở tủ đồ                                               │
│ → 3. Thử outfit A — không chắc đẹp không                   │
│ → 4. Đổi sang outfit B                                      │
│ → 5. Chụp ảnh gửi bạn bè hỏi ý kiến                        │
│ → 6. Vẫn phân vân                                           │
│ → 7. Chọn đại hoặc đi muộn                                  │
│                                                              │
│ Bước nghẽn nhất: Bước 3–6 (45–90 phút/lần chuẩn bị)       │
│                                                              │
│ Đo thành công bằng gì?                                       │
│ Thời gian quyết định outfit: từ 45–90 phút → dưới 5 phút   │
│ Số lần thay outfit trong một lần chuẩn bị (secondary)       │
│                                                              │
│ Quick gut: □ No AI  □ Rule  ■ Workflow  □ Agent             │
└──────────────────────────────────────────────────────────────┘
```

**Problem 1 câu:**  
Người không có kiến thức thời trang mất 45–90 phút để quyết định mặc gì cho một dịp cụ thể dù trong tủ đã có đủ quần áo, vì họ không biết outfit nào phù hợp với hoàn cảnh, màu sắc và hình ảnh bản thân — dẫn đến decision fatigue, đi muộn, và phụ thuộc vào bạn bè để xác nhận lựa chọn.

**Actor:**  
Nam 18–30 tuổi. Không theo dõi thời trang, không có kiến thức về phối màu hay phối form. Muốn ăn mặc ổn khi đi chơi, hẹn hò, cafe, du lịch hoặc tham dự sự kiện. Đã có sẵn quần áo cơ bản trong tủ nhưng không biết phối chúng lại với nhau.

**Thời điểm / bối cảnh:**  
Trước khi đi chơi, hẹn hò hoặc tham dự sự kiện — không phải quyết định hằng ngày, mà là các dịp có yếu tố xã hội khiến người dùng muốn "trông ổn".

**Current workflow:**

```
1. Có kế hoạch đi chơi hoặc sự kiện
2. Mở tủ đồ
3. Chọn thử một outfit
4. Không chắc có đẹp hay phù hợp không
5. Đổi sang outfit khác
6. Chụp ảnh gửi bạn bè hỏi ý kiến    ← bắt đầu phụ thuộc ngoại lực
7. Vẫn phân vân
8. Chọn đại hoặc đi muộn
```

**Bottleneck:**  
Bước 3–7: không có framework để tự đánh giá — không biết phối màu, phối form, và không biết mức độ trang trọng của outfit có phù hợp với địa điểm/dịp hay không. Vì thiếu tiêu chí đánh giá, mọi lần chọn đều là trial and error và phụ thuộc vào cảm nhận chủ quan hoặc xác nhận từ bên ngoài.

**Impact:**  
- 45–90 phút mỗi lần chuẩn bị trước dịp có yếu tố xã hội  
- Tạo decision fatigue ngay trước khi đi ra ngoài — ảnh hưởng tâm trạng  
- Giảm sự tự tin khi tham gia hoạt động xã hội vì vẫn không chắc lựa chọn  
- Phụ thuộc vào bạn bè để xác nhận, tạo friction cho cả hai phía

**Success metric:**  
- **Primary:** Thời gian từ "mở tủ đồ" đến "chốt outfit": từ 45–90 phút → dưới 5 phút  
- **Secondary:** Số lần thay outfit trong một lần chuẩn bị: giảm về 1–2 lần thay vì 4–6 lần

**Non-AI alternative:**  
Capsule wardrobe (chỉ giữ đồ có thể phối được với nhau), Pinterest moodboard, preset outfit templates chụp sẵn, hoặc học kiến thức phối đồ cơ bản. Những cách này giúp một phần nhưng đều có vấn đề chung: vẫn yêu cầu người dùng tự đánh giá outfit trong context cụ thể của từng dịp — chính xác là bước họ không làm được.

**AI hypothesis:**  
Người dùng khai báo tủ đồ một lần (upload ảnh hoặc liệt kê các món đồ đang sở hữu). Trước mỗi dịp, nhập context ngắn (địa điểm, thời tiết, thời gian trong ngày, dress code nếu có). AI chọn các outfit khả thi từ tủ đồ thật của người dùng, đề xuất top 3, và giải thích lý do cụ thể: màu sắc phù hợp ra sao, mức độ trang trọng có match dịp không, item nào là điểm nhấn. Người dùng đọc giải thích, nhìn vào tủ đồ, và tự quyết định chọn cái nào. AI không tự mua thêm, không tự chụp ảnh, không tự chốt outfit.

Khác Pinterest hay app phối đồ generic ở điểm cốt lõi: **làm việc trên tủ đồ thật của người dùng**, không phải template outfit lý tưởng — nên gợi ý có thể thực hiện ngay, không cần mua thêm gì.

**Quick gut:** Workflow (khai báo tủ đồ = Rule một lần, AI đề xuất + giải thích = Workflow, người dùng chọn = Human boundary)

---

### Draft Workflow — Card #3

```
CURRENT STATE — 45–90 phút/lần chuẩn bị

[Có lịch đi chơi hoặc sự kiện]
→ [Mở tủ đồ]
→ [Thử outfit A — không chắc đẹp không: 10–15']
→ [Đổi sang outfit B: 10–15']
→ [Chụp ảnh gửi bạn bè hỏi ý kiến]          ← BOTTLENECK
→ [Chờ phản hồi, vẫn phân vân: 15–30']
→ [Tiếp tục đổi hoặc chọn đại]
→ [Đi muộn hoặc xuất phát với tâm trạng không chắc]

Kết quả thường: đi muộn, hoặc đi nhưng vẫn không tự tin với lựa chọn.

─────────────────────────────────────────────────

FUTURE STATE — dưới 5 phút/lần chuẩn bị

[Có lịch đi chơi hoặc sự kiện]
→ [Nhập context: "cafe buổi trưa, bình thường": 30"]
→ [AI đề xuất 3 outfit từ tủ đồ cá nhân + giải thích lý do: 1']
   Ví dụ: "Áo trắng + quần kaki nâu: màu trung tính dễ phối,
            phù hợp cafe ngày thường, không quá formal ✓
            Áo polo xanh navy + quần jeans: casual-smart,
            phù hợp nếu muốn trông chỉn chu hơn chút △"
→ [Người dùng đọc giải thích, nhìn vào tủ, chọn outfit: 2']
→ [Mặc và đi chơi: 2']

Fallback:
Nếu AI gợi ý outfit người dùng không thích hoặc thấy không phù hợp:
→ người dùng tự chọn outfit khác
→ có thể flag lý do ("không phù hợp thời tiết", "đã giặt")
→ hệ thống ghi nhận để cải thiện gợi ý lần sau
Nếu tủ đồ chưa đủ để phối → gợi ý bổ sung 1 item còn thiếu,
không phải ép mua thêm cả bộ.
```

---

## Card Muốn Pitch Nhất

Card tôi muốn pitch nhất:

```
Problem Card #1 — Meal Decision Engine cho Người Track Nutrition
```

Vì sao:

```
1. Đây là pain tôi sống với mỗi ngày — không phải pain tôi quan sát ở người khác.
   Có thể kể workflow cực kỳ cụ thể và đáng tin.

2. Metric rõ nhất trong 3 card: thời gian quyết định bữa ăn đo được bằng đồng hồ,
   không cần proxy metric phức tạp.

3. Actor đủ hẹp để defend (người có thói quen nutrition tracking tại Hà Nội) nhưng đủ rộng để thuyết phục (pattern mở rộng sang office worker, gia đình).

4. AI intervention point rõ và honest: AI làm bước fuzzy matching
   (đồ ăn thật + macro ước lượng + budget + vị trí),
   con người vẫn chọn và tự đặt hàng.

5. Có thể validate nhanh ngay trong lab: hỏi 5 bạn xung quanh
   "bạn mất bao lâu để quyết định ăn gì khi đang track macro?"
```

Câu hỏi tôi muốn trao đổi với nhóm:

```
1. Database macro đồ ăn Việt Nam không có sẵn — nhóm nghĩ đây là blocker hay có thể dùng estimation model từ ingredients để bypass?

2. Người dùng có thật sự mở app mỗi bữa không, hay sau 3 ngày họ sẽ bỏ? Làm sao thiết kế để friction dưới 10 giây?

3. Nếu AI ước lượng sai macro 20% — người dùng có chịu không, hay đây là deal-breaker với người đang track nghiêm túc?
```


---

## Problem Cards #2 và #3 — Tóm tắt

| Card | Actor | Bottleneck | Metric | Quick gut | Vì sao chưa chọn làm #1 |
|---|---|---|---|---|---|
| #2 — Codebase Mental Model Builder | Intern, junior developer, người explore GitHub repo mới | Phải tự lần theo call graph và dependency để hiểu codebase | Thời gian từ mở repo đến biết cần đọc/sửa file nào: **30–90 phút → dưới 5 phút** | Workflow | Việc đo chất lượng hiểu đúng codebase khó hơn đo thời gian. Cần validate thêm với developer ngoài phạm vi intern. |
| #3 — Personal Wardrobe Decision Assistant | Người không có kiến thức thời trang nhưng muốn ăn mặc phù hợp khi đi chơi, hẹn hò, sự kiện | Không biết đánh giá outfit nào phù hợp với hoàn cảnh, màu sắc và mức độ trang trọng | Thời gian chọn outfit: **45–90 phút → dưới 5 phút** | Workflow | Pain dễ đồng cảm nhưng tần suất thấp hơn Card #1. Friction onboarding cao vì người dùng phải khai báo hoặc chụp toàn bộ tủ đồ trước khi nhận được giá trị. |

---
*01 — Individual Problem Scan | Day 02 Lab*