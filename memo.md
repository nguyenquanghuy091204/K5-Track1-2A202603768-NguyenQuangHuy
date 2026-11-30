# Teardown · [Duolingo]

Họ tên: Nguyễn Quang Huy · Mã học viên: 2A202603768 · Vì sao chọn sản phẩm này: Duolingo là ứng dụng học ngoại ngữ phổ biến hàng đầu, tích hợp sâu cả AI tự xây lẫn model nền bên ngoài vào trải nghiệm học. Đây là trường hợp điển hình để kiểm chứng xem thói quen học hằng ngày, gamification và dữ liệu người học có đủ giữ chân khách khi các chatbot AI ngày càng giỏi dạy ngoại ngữ hay không.

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
| :--- | :--- | :--- | :--- | :--- |
| 10/2020 | Ra mắt **Birdbrain** - hệ thống AI tự cá nhân hóa độ khó bài học | Duolingo đã có lượng bài tập và lượt học rất lớn, nhưng lộ trình học chủ yếu vẫn dùng chung một khung; AI điều chỉnh độ khó theo thời gian thực chưa phổ biến trên các app học ngôn ngữ đại chúng. | Biến dữ liệu học tập khổng lồ thành hệ thống tự chọn bài đúng “vùng thử thách vừa sức” cho từng người, đặt nền móng AI cốt lõi trước cả làn sóng Generative AI. | [Duolingo Blog - Introducing Birdbrain](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain/) |
| 03/2023 | Ra mắt gói thuê bao **Duolingo Max** dùng GPT-4 (gồm *Roleplay* và *Explain My Answer*) | OpenAI vừa công bố GPT-4 (14/03/2023); ChatGPT đang khiến thị trường đặt câu hỏi liệu các app học ngoại ngữ truyền thống có bị chatbot AI thay thế hay không. | Tạo hẳn một bậc thu phí cao hơn Super Duolingo để thương mại hóa trực tiếp Generative AI, mở rộng trải nghiệm từ bài tập cố định sang hội thoại nhập vai và giải thích lỗi sai theo ngữ cảnh. | [Duolingo Blog - Introducing Duolingo Max](https://blog.duolingo.com/duolingo-max/) |
| 09/2024 | Công bố tính năng **Video Call with Lily** tại Duocon 2024 | Các model đa phương thức thoại thời gian thực (như GPT-4o) vừa bùng nổ, đẩy cuộc đua luyện nói ngoại ngữ với AI sang giao tiếp trực tiếp độ trễ thấp. | Đánh thẳng vào điểm yếu lớn nhất lâu nay của Duolingo (học lâu nhưng ngại nói thật) bằng cách gắn hội thoại AI thích ứng theo trình độ CEFR vào nhân vật thương hiệu Lily trong gói Max. | [Duolingo Blog - Video Call with Lily](https://blog.duolingo.com/video-call/) |
| 04/2025 | Ra mắt đồng loạt **148 khóa học ngôn ngữ mới** nhờ Generative AI và hệ thống nội dung dùng chung | Duolingo chuyển sang chiến lược vận hành “AI-first”; trước đó công ty mất khoảng 12 năm để xây thủ công 100 khóa học đầu tiên, trong khi các đối thủ AI mới có thể tạo nội dung rất nhanh. | Đổi tận gốc quy trình sản xuất nội dung (từ làm thủ công sang AI sinh khóa học và chuyên gia kiểm duyệt), tăng hơn gấp đôi tổng số khóa học chỉ trong chưa đầy 1 năm. | [Duolingo IR - 148 New Language Courses](https://investors.duolingo.com/news-releases/news-release-details/duolingo-launches-148-new-language-courses) |

## §2. JTBD và bốn lực

### JTBD chính
> “Khi có 10-15 phút rảnh rỗi mỗi ngày, tôi muốn học thêm vài từ vựng, mẫu câu và luyện phản xạ ngắn một cách nhẹ nhàng mà không bỏ cuộc giữa chừng, để duy trì thói quen và tích lũy nền tảng ngoại ngữ đều đặn.”

**Cách cũ người dùng từng làm:**
- Đăng ký lớp học ngoại ngữ tại trung tâm hoặc thuê gia sư 1-1 theo lịch cố định (học phí cao và tốn thời gian di chuyển).
- Tự học qua sách giáo trình, xem video YouTube - nhưng phải tự soạn kế hoạch học nên rất dễ nản và bỏ dở sau 1-2 tuần (giả định từ hành vi tự học phổ biến).

### Bốn lực

| Lực | Phân tích cho Duolingo |
| :--- | :--- |
| **Đẩy** | Học trung tâm hay gia sư tốn chi phí cao và bó buộc khung giờ cố định, bận đột xuất là mất buổi; còn tự học bằng sách giáo trình hay video lại khô khan, không có lộ trình chia nhỏ và không có cơ chế nhắc học hằng ngày nên rất dễ bỏ cuộc. |
| **Kéo** | Bắt đầu miễn phí, mỗi bài học chỉ mất 3-5 phút ngay trên điện thoại. Cơ chế game hóa (chuỗi ngày học *Streak*, bảng xếp hạng *League*, điểm XP, thông báo nhắc học) tạo cảm giác tiến bộ tức thì và giữ nhịp học đều - Duolingo ghi nhận người dùng đạt chuỗi 7 ngày có tỷ lệ gắn bó cao hơn rõ rệt ([Duolingo Blog - Improving the Streak](https://blog.duolingo.com/improving-the-streak/)). Ngoài ra, gói Max bổ sung luyện hội thoại nhập vai và gọi video với nhân vật AI mà không ngại nói sai trước người thật ([Duolingo Blog - Video Call](https://blog.duolingo.com/video-call/)). |
| **Thói quen** | Người đã quen học kiểu trường lớp (ghi chép vở, học bảng ngữ pháp có hệ thống, có giáo viên sửa phát âm trực tiếp) thường cảm thấy việc bấm chọn trên app giống “chơi game” hơn là học bài bản. Người ôn thi chứng chỉ học thuật (IELTS, JLPT, TOPIK) cũng quen dùng giáo trình và bộ đề chuẩn theo khung thi. |
| **Nỗi lo**  | **Lo học lâu vẫn không giao tiếp được thật và hổng ngữ pháp:** nhiều đánh giá 1-2 sao trên [Trustpilot](https://www.trustpilot.com/review/duolingo.com) phàn nàn Duolingo thiên về dịch câu lặp lại, thiếu giải thích ngữ pháp bài bản ở bản miễn phí và có nhiều câu ví dụ ít dùng ngoài đời. **Lo bị ép trả phí và gián đoạn việc học:** bản miễn phí bị giới hạn lượt sai (hệ thống tim/năng lượng), nhiều quảng cáo và liên tục nhắc nâng cấp lên Super hoặc gói Duolingo Max có giá cao. **Lo chỉ mở app để “giữ streak”** cho khỏi mất chuỗi thay vì thực sự tiến bộ. |

**Lực mạnh nhất:** **Lực kéo** là lực mạnh nhất, vì Duolingo hạ rào cản bắt đầu (miễn phí, bài học 3-5 phút trên điện thoại) đồng thời biến việc học ngoại ngữ vốn khó duy trì thành trải nghiệm giữ chuỗi hằng ngày, đủ sức kéo người dùng vượt qua cả thói quen học sách vở lẫn nỗi lo thiếu ngữ pháp ở giai đoạn bắt đầu.

## §3. Wrapper hay moat

### Bậc 1 & Bậc 2 · Bóc lớp và thử “model ngày mai”

| Lớp | Có? | Bằng chứng | Thử “model ngày mai” (Nhãn & lý do) |
| :--- | :--- | :--- | :--- |
| **Model nền** | Có (kết hợp) | Tự xây AI cá nhân hóa *Birdbrain* ([Duolingo Blog](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain/)) và thuê GPT-4 của OpenAI cho gói Max ([Duolingo Blog](https://blog.duolingo.com/duolingo-max/)). | **Bù model yếu** *(với phần thuê LLM)*: Khi model nền mạnh lên, năng lực dịch và hội thoại trở thành hàng phổ thông ai cũng dùng được. |
| **Giao diện và prompt** | Có | Giao diện *Explain My Answer*, *Roleplay* và *Video Call with Lily* ràng buộc ngữ cảnh và trình độ ([Duolingo Blog](https://blog.duolingo.com/video-call/)). | **Bù model yếu**: Chatbot và thoại trực tiếp của hãng model đã tự giải thích ngữ pháp và đóng vai hội thoại được. |
| **Quy trình** | Có | Chu trình học 3-5 phút/ngày theo lộ trình chia nhỏ, giữ *Streak* và thi đua bảng *League* ([Duolingo Blog](https://blog.duolingo.com/improving-the-streak/)). | **Bền**: Model giỏi trả lời nhưng không tự tạo được vòng lặp thói quen khiến người học quay lại mỗi ngày. |
| **Tích hợp vào việc hằng ngày** | Không | Là app học độc lập trên điện thoại, không nhúng vào lịch, email hay kho tài liệu làm việc. | *(Không có)* |
| **Dữ liệu riêng của khách** | Có | Lịch sử hàng tỷ lượt trả lời đúng/sai và mức độ quên từ của từng người dùng nuôi *Birdbrain* ([Duolingo Blog](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain/)). | **Bền**: Model nền không sở hữu dữ liệu chi tiết từng lỗi sai và tiến độ học kéo dài nhiều tháng của từng người dùng. |
| **Cách đánh giá chất lượng** | Có | Đội ngũ chuyên gia ngôn ngữ và khoa học học tập thiết kế, kiểm duyệt khóa học theo chuẩn **CEFR** ([Duolingo Blog](https://blog.duolingo.com/how-are-duolingo-courses-evolving/)). | **Bền**: Model sinh bài học nhanh nhưng cần chuẩn sư phạm CEFR và kiểm chứng học thuật để bảo đảm người học tiến bộ thật. |
| **Kênh và lòng tin** | Có | Thương hiệu cú xanh Duo viral mạnh, lượng người dùng tự nhiên lớn với hơn 200 khóa học toàn cầu ([Duolingo IR](https://investors.duolingo.com/news-releases/news-release-details/duolingo-launches-148-new-language-courses)). | **Bền**: Thói quen tìm đến thương hiệu và cộng đồng người học được tích lũy nhiều năm, không tự mất khi model mới ra mắt. |
| **Phụ thuộc model** | Thấp-vừa (giả định) | Các tính năng Max gọi API LLM có thể đổi sang model hãng khác; lõi học tập và cá nhân hóa chạy nội bộ. | Chỉ báo rủi ro kỹ thuật: ít bị khóa chặt vào một hãng model duy nhất |

- **Nối với Bước 2:** Lớp **Quy trình** (bài học ngắn + Streak) và **Dữ liệu riêng** (*Birdbrain*) giúp người dùng hoàn thành JTBD 10-15 phút/ngày tốt hơn mà không nản; lớp **Quy trình** ghép với **Kênh và lòng tin** tạo lực giữ mạnh nhất.

### Bậc 3 · Thử “chép trong 6 tháng”
- **Để chép các lớp bền cần gì:** Đối thủ hoặc hãng model phải có **hàng tỷ lượt làm bài thực tế** để huấn luyện độ khó cá nhân hóa (*Dữ liệu riêng*), **đội ngũ chuyên gia ngôn ngữ chuẩn CEFR** (*Cách đánh giá chất lượng*), cùng **nhiều năm thử nghiệm A/B tối ưu giữ chân và xây dựng thương hiệu** (*Quy trình & Kênh/lòng tin*).
- **Hãng model đã bước vào mảng này chưa?** **Rồi.** OpenAI ra mắt **Study Mode** trên ChatGPT để hướng dẫn học từng bước ([OpenAI Help - Study Mode](https://help.openai.com/en/articles/11780217-using-study-mode-in-chatgpt)), còn Google tích hợp Gemini vào **Google Translate** với tính năng luyện nghe-nói theo tình huống ([Google Blog - Translation Upgrades](https://blog.google/products-and-platforms/products/search/gemini-capabilities-translation-upgrades/)).
- **Các lớp bền có ghép khớp không?** **Có.** Dữ liệu *Birdbrain* chọn bài đúng độ khó → giúp người học hoàn thành bài ngắn để giữ *Streak* (*Quy trình*) → tạo thêm dữ liệu mới và gắn chặt với nhân vật thương hiệu (*Kênh & lòng tin*) theo chuẩn *CEFR*. Chép rời tính năng luyện nói AI thì dễ, nhưng chép cả vòng lặp ghép khớp này trong 6 tháng rất khó.

### Bậc 4 · Kết luận độ dày lớp bọc
- **Độ dày:** **Dày**
- **Kết luận:** “Lớp bọc của **Duolingo** **dày**, vì dù phần giải thích lỗi sai hay luyện nói AI dễ bị model nền làm thay, Duolingo đứng trên bốn lớp bền ghép khớp chặt với nhau là dữ liệu học tập riêng (*Birdbrain*), quy trình giữ thói quen (*Streak*), chuẩn đánh giá CEFR và thương hiệu đại chúng. Kết luận này sai nếu các hãng model như OpenAI hoặc Google xây được lộ trình học cá nhân hóa kèm cơ chế giữ thói quen hằng ngày ngay trong ChatGPT hoặc Google Translate và kéo tỷ lệ người học quay lại mỗi ngày vượt Duolingo.”

## §4. Dự đoán

### Dự đoán 1 · Điều chỉnh gói thu tiền và gắn sâu luyện nói AI vào dữ liệu cá nhân
- **Dự đoán:** Trong 6-12 tháng tới, Duolingo sẽ hạ rào cản cho tính năng giải thích lỗi sai (*Explain My Answer*, đưa một phần xuống gói Super hoặc mở giới hạn dùng thử cho bản miễn phí), đồng thời tập trung định giá gói **Duolingo Max** quanh trải nghiệm luyện nói cá nhân hóa dài hạn (nhân vật Lily ghi nhớ lỗi sai cũ, từ vựng hay quên và bám sát lộ trình từng ngày của người học).
- **Dựa trên lớp ở §3:** Giảm dựa vào lớp **Giao diện và prompt** (đã là *bù model yếu* vì ChatGPT/Google Translate tự giải thích và hội thoại được) để đầu tư vào điểm ghép khớp giữa hai lớp bền là **Dữ liệu riêng (*Birdbrain*)** và **Quy trình (*Streak*/lộ trình)**.
- **Lập luận:** Trỏ về nước đi `03/2023` (ra mắt Duolingo Max) và `09/2024` (*Video Call with Lily*) ở `§1`, cùng lực **Nỗi lo** ở `§2` (người dùng phàn nàn bản miễn phí thiếu giải thích ngữ pháp và gói Max giá cao) - khi hãng model đã cung cấp giải thích ngữ pháp miễn phí, Duolingo khó thu phí cao chỉ cho giải thích lỗi sai mà phải biến lịch sử học riêng thành lợi thế của gói trả phí.

### Dự đoán 2 · Mở rộng nhanh các khóa học trình độ trung cấp (CEFR B1-B2) cho nhiều ngôn ngữ hơn
- **Dự đoán:** Trong 6-12 tháng tới, Duolingo sẽ đẩy mạnh phủ khóa học trình độ trung-cao cấp (CEFR B1-B2) sang các ngôn ngữ phổ biến ngoài nhóm cốt lõi và gắn điểm năng lực (*Duolingo Score*) sâu hơn vào mục tiêu học thuật/công việc.
- **Dựa trên lớp ở §3:** Đầu tư thêm vào lớp bền **Cách đánh giá chất lượng (chuẩn CEFR)** ghép với **Dữ liệu riêng**.
- **Lập luận:** Trỏ về nước đi `04/2025` ở `§1` (dùng GenAI ra mắt 148 khóa học cơ bản trong chưa đầy 1 năm cho thấy năng lực nhân bản nội dung đã thông suốt) và lực **Nỗi lo** + **Thói quen** ở `§2` (người học lo dùng app lâu vẫn dừng ở mức cơ bản, chưa đủ chuẩn để dùng thật hay quy đổi trình độ).

## §5. AI log

| Việc | AI hay tôi? | Kiểm lại thế nào |
| :--- | :--- | :--- |
| Chọn sản phẩm Duolingo và đối chiếu 3 tiêu chí đề bài | Tôi | Tự kiểm tra Duolingo không thuộc hãng model nền, có đủ nguồn công khai và trải nghiệm thực tế. |
| Tìm và tổng hợp 4 nước đi lớn + link nguồn cho `§1. Timeline` | AI | Mở trực tiếp cả 4 link gốc trên trình duyệt để xác nhận mốc thời gian và nội dung thật. |
| Tổng hợp dẫn chứng cơ chế *Streak* và review 1-2 sao Trustpilot cho `§2` | AI | Mở trực tiếp bài blog về *Streak* và trang đánh giá Trustpilot để đối chiếu phàn nàn thực tế của người dùng. |
| Chốt câu JTBD, cách cũ và lực mạnh nhất ở `§2` | Tôi | Tự đối chiếu theo mẫu “Khi …, tôi muốn …, để …”, bảo đảm viết theo việc cần làm thay vì tính năng. |
| Bóc 8 lớp, tìm dẫn chứng CEFR và nước đi của OpenAI / Google ở `§3` | AI | Mở trực tiếp 3 link gốc (`blog.duolingo.com`, `help.openai.com`, `blog.google`) để kiểm chứng thông tin, không có link bịa. |
| Gắn nhãn *Bù model yếu* hay *Bền*, chốt độ dày **Dày** và vế “sai nếu” ở `§3` | Tôi | Tự hỏi câu “model ngày mai” cho từng lớp để không gắn “bền” tất cả và kiểm tra vế “sai nếu” có thể chứng minh được. |
| Đề xuất 2 dự đoán 6-12 tháng tới ở `§4` | AI | Tự kiểm tra mỗi dự đoán đều trỏ rõ về một lớp ở `§3` và mốc/lực cụ thể ở `§1-§2`, chỉnh lại diễn đạt cho sát ý. |
