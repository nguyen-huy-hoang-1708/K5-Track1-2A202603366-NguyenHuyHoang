# Teardown · Cursor (Anysphere)

-Họ tên: Nguyễn Huy Hoàng 


-Mã học viên: 2A202603366 


-Vì sao chọn sản phẩm này: Cursor khởi đầu là một bản fork VS Code chạy trên model của OpenAI và Anthropic, tức là đúng kiểu "wrapper", vậy mà lại tăng trưởng nhanh nhất ngành và được một hãng model mua với giá 60 tỷ USD. Trong khi đó, chính các hãng model mà Cursor phụ thuộc (Claude Code, Codex) lại đang cạnh tranh trực tiếp với nó, nên đây là chỗ thử câu "model làm được thì model sẽ làm" rất rõ.

> Lưu ý phạm vi: từ 08/2026, Cursor thuộc SpaceX (công ty sở hữu Grok). Memo phân tích Cursor như sản phẩm chủ yếu chạy trên model của hãng khác (Claude, GPT, Gemini), và coi việc bị mua lại là một nước đi trong timeline.

---

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 10/2023 | Gọi vốn seed 8 triệu USD do OpenAI Startup Fund dẫn đầu. Cursor là bản fork VS Code, tích hợp model OpenAI | GPT-4 vừa ra (03/2023). GitHub Copilot đang thống trị mảng gợi ý code. VS Code là IDE phổ biến nhất (~73% dev theo khảo sát StackOverflow 2023) | Chọn chiến lược "fork cả editor" thay vì làm plugin: Cursor kiểm soát toàn bộ giao diện, còn người dùng VS Code chuyển sang gần như không mất gì | [TechCrunch](https://techcrunch.com/2023/10/11/anysphere-raises-8m-from-openai-to-build-an-ai-powered-ide), [Cursor blog](https://cursor.com/blog/openai-fund), [Maginative (fork VS Code)](https://www.maginative.com/article/anysphere-secures-8m-for-its-ai-powered-ide-cursor/) |
| 11/2024 | Mua Supermaven (công cụ gợi ý code tốc độ cao) để làm model Tab riêng | Cursor có doanh thu khoảng 4 triệu USD/tháng và đang được nhiều quỹ hỏi mua. Supermaven từng định tự làm editor vì API extension giới hạn | Bước đầu tiên Cursor tự làm model, ở đúng chỗ model lớn làm kém: gợi ý nhanh, độ trễ thấp, gắn chặt với giao diện | [Cursor blog](https://cursor.com/blog/supermaven), [TechCrunch](https://techcrunch.com/2024/11/12/anysphere-acquires-supermaven-to-beef-up-cursor) |
| 06–07/2025 | Đổi giá gói Pro: từ "500 request nhanh" sang "20 USD usage theo giá API" + Auto không giới hạn. Ra mắt gói Ultra 200 USD. Sau phản ứng gay gắt, CEO xin lỗi và hoàn tiền | ARR vượt 500 triệu USD. Agent nhiều bước đốt token rất nhiều, và Cursor đang phải gánh chi phí này cho hãng model | Lộ ra điểm yếu cốt lõi: biên lợi nhuận của Cursor phụ thuộc vào giá model của hãng khác. Đây cũng là lần lòng tin của người dùng bị sứt nặng | [Cursor blog](https://cursor.com/en/blog/june-2025-pricing), [TechCrunch](https://techcrunch.com/2025/07/07/cursor-apologizes-for-unclear-pricing-changes-that-upset-users/) |
| 10/2025 | Cursor 2.0: ra model riêng Composer, giao diện chạy nhiều agent song song (tối đa 8), thêm admin control và audit log cho doanh nghiệp | Claude Code của Anthropic tăng nhanh. TechCrunch ghi nhận Cursor "phụ thuộc nhiều" vào model Anthropic, trong khi Anthropic lại là đối thủ | Cursor chuyển từ "editor có AI" sang "nơi quản lý agent", và bắt đầu giảm phụ thuộc vào model thuê | [Cursor blog](https://cursor.com/blog/2-0), [The Decoder](https://the-decoder.com/cursor-2-0-shifts-to-in-house-ai-with-composer-model-and-parallel-agents/), [TechCrunch (phụ thuộc Anthropic)](https://techcrunch.com/2025/07/18/cursor-snaps-up-enterprise-startup-koala-in-challenge-to-github-copilot/) |
| 12/2025 | Mua Graphite, công cụ review code và merge pull request (khách gồm Shopify, Snowflake, Figma) | Cursor được định giá 29,3 tỷ USD. Ngành bắt đầu thấy nút thắt đã chuyển từ viết code sang review và merge code | Mở rộng sang khâu sau khi viết code: từ công cụ của một dev thành quy trình của cả đội | [TechCrunch](https://techcrunch.com/2025/12/19/cursor-continues-acquisition-spree-with-graphite-deal), [Fortune](https://fortune.com/2025/12/19/cursor-ai-coding-startup-graphite-competition-heats-up/) |
| 03/2026 | Composer 2: giá 0,5/1,5 USD mỗi triệu token, rẻ hơn nhiều so với Claude Opus 4.6 và GPT-5.4. Sau đó Cursor thừa nhận model xây trên nền Kimi K2.5 mã nguồn mở | ARR đạt 2 tỷ USD (02/2026). Anthropic và OpenAI đều bán gói giá cố định cho công cụ code của riêng họ | Cursor cạnh tranh bằng giá model của chính mình. Nhưng việc dùng nền mã nguồn mở cho thấy "model riêng" chủ yếu là lớp tinh chỉnh | [The Decoder](https://the-decoder.com/?p=33391), [VentureBeat](https://venturebeat.com/technology/cursors-new-coding-model-composer-2-is-here-it-beats-claude-opus-4-6-but) |
| 04–08/2026 | Hợp tác với xAI (dùng hạ tầng Colossus), rồi SpaceX mua Anysphere với giá 60 tỷ USD bằng cổ phiếu. Thương vụ hoàn tất ngày 14/08/2026 | xAI đã sáp nhập vào SpaceX (02/2026). Grok yếu hơn đối thủ ở mảng code. Cursor bị "nghẽn compute" khi train model | Lời đáp cực đoan nhất cho câu "model làm được thì model sẽ làm": hãng model không tự làm lại, mà mua luôn lớp bọc, tức mua kênh phân phối và dữ liệu | [The Decoder](https://the-decoder.com/spacex-bets-60-billion-on-cursor-to-catch-openai-and-anthropic/), [Bloomberg Gov](https://news.bgov.com/mergers-and-acquisitions/spacex-completes-its-60-billion-cursor-acquisition), [AI Magazine](https://aimagazine.com/news/cursor-the-ai-coding-agent-spacex-bought-in-a-us-60bn-deal) |

---

## §2. JTBD và bốn lực

**Nhóm người dùng chính:** kỹ sư phần mềm chuyên nghiệp đang làm trên một codebase có sẵn (thường là repo lớn của công ty), quen dùng VS Code. Không phải người mới tập code hay người muốn dựng app từ con số 0 (nhóm đó hợp với Lovable, v0 hơn).

**JTBD chính:**
> "Khi tôi phải sửa lỗi hoặc thêm tính năng vào một codebase lớn có sẵn, tôi muốn AI hiểu ngữ cảnh của cả repo và đề xuất thay đổi ngay trong editor theo cách tôi duyệt được từng dòng, để ship nhanh hơn mà vẫn kiểm soát được chất lượng code."

**Trước đây người dùng làm bằng cách nào:**
- Tự đọc code, tra Stack Overflow, hỏi đồng nghiệp.
- Dùng VS Code + GitHub Copilot, chủ yếu để gợi ý từng dòng.
- Copy đoạn code sang ChatGPT, hỏi, rồi copy kết quả về editor.

**Bốn lực:**

| Lực | Cụ thể với Cursor | Bằng chứng |
|---|---|---|
| **Đẩy** (cách cũ phiền gì) | Copy qua lại giữa ChatGPT và editor làm mất ngữ cảnh repo và dễ dán nhầm. Copilot thời đầu chỉ gợi ý từng dòng, không sửa được nhiều file cùng lúc | Giả định, dựa trên mô tả sản phẩm Cursor 2023 ([TechCrunch](https://techcrunch.com/2023/10/11/anysphere-raises-8m-from-openai-to-build-an-ai-powered-ide)) |
| **Kéo** (Cursor hút ở đâu) | (1) Là fork VS Code nên chuyển gần như không tốn công: giữ extension, phím tắt, giao diện. (2) Tab dự đoán cả chỉnh sửa tiếp theo, không chỉ dòng tiếp theo. (3) Chọn được nhiều model (Claude, GPT, Gemini, Composer) trong cùng một chỗ. (4) Chạy nhiều agent song song | [Maginative](https://www.maginative.com/article/anysphere-secures-8m-for-its-ai-powered-ide-cursor/), [Cursor 2.0](https://cursor.com/blog/2-0), [AI Magazine (đa model)](https://aimagazine.com/news/cursor-the-ai-coding-agent-spacex-bought-in-a-us-60bn-deal) |
| **Thói quen** (điều giữ ở cách cũ) | Công ty đã chuẩn hoá trên GitHub Copilot (gói doanh nghiệp, đã qua bảo mật). Người dùng JetBrains không muốn đổi IDE. Năm 2026 xuất hiện thói quen mới: power user quen làm việc trong terminal với Claude Code | Copilot chiếm khoảng 42% thị phần công cụ code AI trả phí theo [GCN](https://gcn.com/?p=21427). Trên [forum Cursor](https://forum.cursor.com/t/stick-with-cursor-or-switch-to-claude-code/156673.md), người dùng cân nhắc chuyển sang Claude Code |
| **Nỗi lo** (lo gì khi đổi) | (1) Chi phí khó đoán, nhất là từ đợt đổi giá 06/2025. (2) Code AI sinh ra sai hoặc rối, phải review kỹ. (3) Code của công ty bị gửi ra ngoài. (4) Mới từ 2026: lo Cursor không còn trung lập về model khi chủ sở hữu là hãng làm Grok | [TechCrunch (giá)](https://techcrunch.com/2025/07/07/cursor-apologizes-for-unclear-pricing-changes-that-upset-users/), [G2 review](https://www.g2.com/products/cursor/reviews/cursor-review-11241275), [AI Magazine (trung lập)](https://aimagazine.com/news/cursor-the-ai-coding-agent-spacex-bought-in-a-us-60bn-deal) |

**Lực mạnh nhất:** Lực **kéo**. Vì Cursor là fork VS Code, chi phí chuyển gần như bằng không, còn trải nghiệm AI thì vượt hẳn Copilot thời đó. Nhờ vậy Cursor đạt 100 triệu USD ARR vào 01/2025 mà gần như không cần đội bán hàng ([The Next Web](https://thenextweb.com/news/cursor-anysphere-2-billion-funding-50-billion-valuation-ai-coding)). Nhưng cũng chính lý do đó khiến lực giữ yếu: chuyển vào dễ thì chuyển ra cũng dễ. Sang 2026, **nỗi lo về giá** cộng với lực kéo ngược từ Claude Code là lực đang lớn dần. Theo Enterpret (dữ liệu 08–10/2026), Cursor xếp 10/12 về "giá trị nhận được so với tiền trả", còn Claude Code xếp 3 ([Enterpret](https://www.enterpret.com/guides/cursor-vs-claude-code-vs-windsurf-the-6-differences-users-report-in-2026)).

---

## §3. Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Có? | Bằng chứng |
|---|---|---|
| **Model nền** | Có, hỗn hợp. Model mạnh nhất vẫn thuê (Claude, GPT, Gemini). Model riêng gồm Tab (từ Supermaven) và Composer (Composer 2 tinh chỉnh từ Kimi K2.5 mã nguồn mở) | [Supermaven](https://cursor.com/blog/supermaven), [The Decoder (Kimi K2.5)](https://the-decoder.com/?p=33391) |
| **Giao diện và prompt** | Có. Fork VS Code, chat, giao diện agent dạng hộp thư, browser trong editor | [Cursor 2.0](https://cursor.com/blog/2-0), [VentureBeat](https://venturebeat.com/technology/vibe-coding-platform-cursor-releases-first-in-house-llm-composer-promising) |
| **Quy trình** | Có, và đang mở rộng. Agent song song dùng git worktree, Bugbot review code, Graphite (stacked PR, merge queue), rule dùng chung cho cả team | [Cursor 2.0](https://cursor.com/blog/2-0), [The Decoder](https://the-decoder.com/?p=28525), [TechCrunch (Graphite, Bugbot)](https://techcrunch.com/2025/12/19/cursor-continues-acquisition-spree-with-graphite-deal) |
| **Tích hợp vào việc hằng ngày** | Có, rất mạnh. Cursor chính là editor, nơi dev ngồi cả ngày. Graphite nối thêm vào GitHub, nơi team review code | [Contrary (Graphite chạy trên API GitHub)](https://research.contrary.com/company/graphite) |
| **Dữ liệu riêng của khách** | Có một phần. Codebase index của từng khách thì không độc quyền, vì repo là của khách và đối thủ cũng index được. Dữ liệu mạnh hơn là dữ liệu tương tác tổng hợp: dev nhận hay từ chối chỉnh sửa nào | [Webull/Benzinga (dữ liệu tương tác giúp cải thiện model)](https://www.webull.ca/news-detail/15401891983598592), [Sacra](https://sacra.com/chat/h/12844e4a-3702-4115-8b6c-77b177734bc0/) |
| **Cách đánh giá chất lượng** | Có, nhưng tự định nghĩa. CursorBench là benchmark nội bộ đo trên tác vụ thật trong Cursor. Việc dùng tín hiệu accept/reject để train lại Tab và Composer là giả định, chưa tìm được nguồn trực tiếp | [VentureBeat](https://venturebeat.com/technology/cursors-new-coding-model-composer-2-is-here-it-beats-claude-opus-4-6-but) |
| **Kênh và lòng tin** | Có. Khách đến từ truyền miệng giữa các dev (bottom-up), sau đó là bán cho doanh nghiệp: hơn một nửa Fortune 500, có SOC 2. Lòng tin từng bị sứt ở đợt đổi giá 2025 | [TechCrunch](https://techcrunch.com/2025/07/18/cursor-snaps-up-enterprise-startup-koala-in-challenge-to-github-copilot/), [Cursor (SOC 2)](https://cursor.com/blog/supermaven) |
| **Phụ thuộc model** | Cao, nhưng đang giảm. Trước đây "phụ thuộc nhiều" vào Anthropic. Bây giờ có Composer, compute của SpaceX, và chế độ Auto tự định tuyến giữa các model. Kỹ thuật thì đổi model dễ (đã hỗ trợ nhiều hãng), nhưng về kinh tế thì khó: người dùng vẫn đòi model tốt nhất, mà model tốt nhất thường là của đối thủ | [TechCrunch](https://techcrunch.com/2025/07/18/cursor-snaps-up-enterprise-startup-koala-in-challenge-to-github-copilot/), [Cursor (Auto)](https://cursor.com/en/blog/june-2025-pricing) |

**Nối với Bước 2:**
- Lớp giúp người dùng làm JTBD tốt hơn: **tích hợp editor + quy trình review**. JTBD có vế "duyệt được từng dòng", và Enterpret ghi nhận Cursor mạnh ở khâu review, còn Claude Code mạnh ở khâu tự làm việc.
- Lớp tạo lực giữ mạnh nhất: **quy trình của team** (rule chung, Graphite, admin control). Một dev có thể bỏ Cursor trong một buổi chiều, nhưng một team đã dựng quy trình review và merge trên Cursor + Graphite thì bỏ khó hơn nhiều.

### Bậc 2 · Thử "model ngày mai"

Câu hỏi: *Nếu model nền ngày mai tự làm được tính năng chính (viết và sửa code nhiều file), lớp này còn giúp khách tốt hơn ở điểm nào?*

| Lớp | Nhãn | Vì sao |
|---|---|---|
| Model thuê (Claude, GPT, Gemini) | **Bù model yếu** (thực ra là "không phải giá trị của Cursor") | Model tốt lên thì hãng model hưởng. Cursor chỉ là người bán lại, và còn bị ép biên lợi nhuận (bài học đổi giá 06/2025) |
| Model riêng (Tab, Composer) | **Bù model yếu**, bền một phần | Lợi thế hiện tại là nhanh và rẻ. Khi model frontier rẻ và nhanh hơn, khoảng cách này co lại. Phần bền nhỏ hơn: model được tinh chỉnh riêng cho harness của Cursor |
| Giao diện chat, agent UI | **Bù model yếu** | Model càng tự làm được nhiều thì càng cần ít giao diện "dắt tay". Antigravity của Google và Windsurf đều là fork VS Code có AI, nên phần này không còn khác biệt |
| Quy trình review, merge (Bugbot, Graphite, rule team) | **Bền** | Model viết code giỏi hơn thì càng sinh ra nhiều code cần review. Nút thắt dịch sang review, phân quyền và merge, là những thứ thuộc tổ chức chứ không thuộc model |
| Tích hợp editor | **Bền**, nhưng đang bị thử thách | Dev vẫn cần nơi đọc, so sánh và sửa tay. Nhưng nếu agent tự làm hết thì người dùng có thể không cần mở editor nữa (xu hướng terminal agent, agent chạy nền) |
| Dữ liệu tương tác tổng hợp | **Bền** | Model ngày mai không tự có dữ liệu "dev thật nhận hay từ chối chỉnh sửa nào, trong repo thật". Đây là thứ SpaceX được cho là muốn mua |
| Kênh doanh nghiệp, lòng tin | **Bền** | Hợp đồng, bảo mật, SOC 2, admin control không phụ thuộc model mạnh hay yếu |

### Bậc 3 · Thử "chép trong 6 tháng"

| Lớp bền | Muốn chép cần gì | Hãng model đã bước vào chưa | Có ghép với lớp khác không |
|---|---|---|---|
| Quy trình review, merge | Đội sản phẩm hiểu workflow team, tích hợp GitHub, và thời gian để team khách tin dùng. Graphite mất từ 2020 để có khoảng 100 nghìn người dùng ([Contrary](https://research.contrary.com/company/graphite)) | Có, một phần. Anthropic và OpenAI đều có agent code riêng (Claude Code, Codex) và đang thêm tính năng cho team. OpenAI từng định mua Windsurf để có sẵn lớp này ([Dataconomy](https://dataconomy.com/?p=70846)) | Có: review gắn với editor (nơi sinh ra code) và với rule chung của team |
| Tích hợp editor | Fork VS Code thì dễ (vài tháng). Cái khó là làm cho editor, Tab và agent chạy mượt cùng nhau | Có. Google ra IDE Antigravity cũng là fork VS Code ([dev.to](https://dev.to/rikuq/cursor-review-2026-honest-not-for-me-take-from-a-vscode-user-931)) | Có: Supermaven vào Cursor chính vì muốn thiết kế UI cùng với model ([TechCrunch](https://techcrunch.com/2024/11/12/anysphere-acquires-supermaven-to-beef-up-cursor)) |
| Dữ liệu tương tác | Hàng triệu dev dùng hằng ngày. Không chép được trong 6 tháng, chỉ có thể "mua" (như SpaceX) hoặc tự có kênh riêng (như Claude Code) | Có. Claude Code giúp Anthropic có luồng dữ liệu tương tự ([Sacra](https://sacra.com/chat/h/12844e4a-3702-4115-8b6c-77b177734bc0/)) | Có: dữ liệu → train Tab và Composer → trải nghiệm tốt hơn → thêm người dùng |
| Kênh doanh nghiệp | Đội bán hàng doanh nghiệp, chứng chỉ bảo mật, quan hệ khách hàng: 1–2 năm | Có. Anthropic và OpenAI đều bán gói doanh nghiệp | Có: gắn với admin control và quy trình team |

**Nhận xét:** Từng lớp riêng lẻ của Cursor đều đã bị ít nhất một hãng model chép hoặc tiếp cận. Cái khó chép là cách các lớp ghép với nhau: editor sinh ra code → Tab và Composer học từ dữ liệu accept/reject → Graphite review → rule và admin của team. Nhưng vòng này mới hình thành từ cuối 2025 và chưa có bằng chứng công khai rằng nó giữ chân được khách tốt hơn đối thủ. Dữ liệu feedback năm 2026 cho thấy người dùng vẫn đang chuyển sang Claude Code.

### Bậc 4 · Kết luận

**Độ dày: Vừa.**

- Có các lớp bền: quy trình review của team, vị trí trong editor, dữ liệu tương tác, kênh doanh nghiệp.
- Nhưng phần giá trị lớn nhất người dùng trả tiền, tức chất lượng code, vẫn đến từ model thuê, mà chủ của các model đó đang bán sản phẩm cạnh tranh.
- Model riêng của Cursor được xây trên nền mã nguồn mở, nên đối thủ khác cũng làm được.
- Việc SpaceX mua Cursor với giá 60 tỷ USD cho thấy lớp bọc đủ dày để đáng mua. Nhưng thứ được mua là kênh và dữ liệu (giá trị loại hai), không phải giao diện.

> **"Lớp bọc của Cursor vừa, vì phần viết code là của model thuê, còn phần bền (quy trình review của team, dữ liệu tương tác, kênh doanh nghiệp) có thật nhưng mới ghép với nhau từ cuối 2025 và từng lớp đều đang bị hãng model tiếp cận. Kết luận này sai nếu trong 12 tháng tới Cursor giữ được phần lớn khách doanh nghiệp ngay cả khi model Claude/GPT trong Cursor đắt hơn hoặc kém hơn so với dùng trực tiếp qua Claude Code/Codex (khi đó lớp bọc là dày)."**

---

## §4. Dự đoán (6–12 tháng tới, tức đến khoảng 11/2027)

**Dự đoán 1: Đặt model nhà (Composer/Grok) làm mặc định và dùng giá để kéo người dùng về đó.**
- **Dự đoán:** Cursor sẽ đặt Composer hoặc model chung với SpaceXAI làm mặc định trong chế độ Auto, kèm hạn mức rộng hoặc gần như không giới hạn. Claude và GPT vẫn có, nhưng tính phí cao hơn và nằm trong hạn mức hẹp hơn. Tôi dự đoán Cursor **sẽ không bỏ hẳn** model Claude/GPT trong khung thời gian này, vì khách doanh nghiệp coi việc trung lập về model là điều kiện.
- **Dựa trên lớp:** Model nền và phụ thuộc model. Cursor đầu tư vào model riêng để thoát khỏi lớp "bán lại model".
- **Lập luận:** Nước đi 06/2025 (Auto không giới hạn, frontier tính theo giá API) và 03/2026 (Composer 2 rẻ hơn Opus khoảng 10 lần ở input) cho thấy Cursor đã đi hướng này. Từ 08/2026, compute của SpaceX làm chi phí model nhà rẻ hơn nữa. Hướng này cũng nhắm thẳng vào lực **nỗi lo về giá** ở §2.
- **Dự đoán sai nếu:** Đến 11/2027, Claude/GPT vẫn là mặc định trong Cursor với giá ngang model nhà.

**Dự đoán 2: Bán theo team thay vì theo dev, dựa trên Graphite.**
- **Dự đoán:** Cursor sẽ gộp Graphite vào Cursor thành một luồng "viết → review → merge", và đẩy gói team/enterprise tính tiền theo agent hoặc theo pull request, thay vì chỉ theo ghế dev.
- **Dựa trên lớp:** Quy trình, lớp bền có lực giữ mạnh nhất ở §3.
- **Lập luận:** Nước đi 12/2025 (mua Graphite, CEO nói sẽ nối hai sản phẩm trong năm 2026) và 10/2025 (admin control, rule chung cho team). Khi lực kéo ở cấp cá nhân đang yếu đi vì Claude Code, giữ khách ở cấp team là lối ra hợp lý.

---

## §5. AI log

Công cụ: Claude (có tìm kiếm web). Cách tôi dùng: tôi đặt khung và yêu cầu, AI tìm nguồn, viết nháp và đưa ra lập luận cho các phán đoán. Tôi đọc lại và quyết định giữ hay sửa.

| Việc | AI hay tôi? | Kiểm lại thế nào |
|---|---|---|
| Đặt yêu cầu: dùng đúng template của lớp, mọi khẳng định phải có link hoặc ghi "giả định" | Tôi | Đối chiếu memo với từng mục trong `memo-template.md` |
| Chọn Cursor, tìm nguồn, tổng hợp 7 nước đi | AI tìm nguồn, tôi duyệt | Yêu cầu AI mở lại link gốc của từng mốc và đối chiếu ngày đăng: seed 11/10/2023 (TechCrunch), Supermaven 12/11/2024 (blog Cursor), đổi giá 16/06/2025 và bài xin lỗi 04/07/2025 (blog Cursor), Cursor 2.0 29/10/2025 (blog Cursor), Graphite 19/12/2025 (TechCrunch), Composer 2 21/03/2026 (The Decoder), SpaceX công bố 16/06/2026 (The Decoder) và hoàn tất 14/08/2026 (Bloomberg Gov). Tất cả đều khớp, không mốc nào bị loại.  |
| Viết JTBD và bốn lực | AI viết nháp, tôi duyệt | Soát theo lỗi mà đề cảnh báo: JTBD viết theo việc ("sửa/thêm tính năng trong codebase có sẵn"), không theo tính năng. Nhóm khách được thu hẹp thành "kỹ sư làm trên repo có sẵn", không để chung chung là "dev". Mỗi lực trong bảng đều có link hoặc ghi "giả định" (lực đẩy). |
| Gắn nhãn bền / bù model yếu cho từng lớp | AI | Hỏi câu "model ngày mai" cho từng lớp. Có 3 lớp nhận nhãn bù model yếu (model thuê, model riêng, giao diện) và 4 lớp nhận nhãn bền, nên không rơi vào lỗi "lớp nào cũng bền". Model riêng (Composer) ban đầu được cân nhắc là bền, nhưng chuyển sang bù model yếu vì Composer 2 xây trên nền Kimi K2.5 mã nguồn mở, đối thủ cũng làm được. |
| Chọn độ dày "vừa" và viết vế "sai nếu" | Tôi phán đoán | Tôi đoán mức "dày", vì SpaceX trả 60 tỷ USD cho thấy lớp bọc có giá trị. Nhưng cuối cùng tôi chọn "vừa", vì thứ được mua là kênh và dữ liệu chứ không phải bằng chứng là khách bị giữ chân. Dữ liệu feedback 2026 lại cho thấy người dùng vẫn đang chuyển sang Claude Code. Vế "sai nếu" được viết thành điều quan sát được trong 12 tháng (khách doanh nghiệp có ở lại khi model Claude/GPT trong Cursor kém hơn hay không). |
| Dự đoán §4 | AI nháp, tôi duyệt | Kiểm xem mỗi dự đoán có trỏ về một lớp ở §3 và một nước đi ở §1 không |


Những điểm tôi lưu ý:
- "Cursor dùng dữ liệu accept/reject để train lại model" để ở dạng giả định, vì chưa có nguồn trực tiếp.
- Con số 42% thị phần của Copilot lấy từ nguồn thứ cấp (GCN).
- Xếp hạng của Enterpret dựa trên bài đăng mạng xã hội, không phải khảo sát.
- Ý "SpaceX mua Cursor chủ yếu để lấy dữ liệu" là nhận định của báo chí, không phải tuyên bố của công ty.
