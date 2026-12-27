# Nhật ký đọc báo cáo trend

File này trả lời đúng một câu hỏi: **lần trước tôi đọc tới đâu rồi?**

Không cần nhớ gì. Mỗi lần quay lại chỉ cần chạy:

```bash
./scripts/reading-log.py            # tiến độ + báo cáo cần đọc tiếp
./scripts/reading-log.py open       # mở ra đọc, xong nó tự hỏi để đánh dấu
```

Đọc trên GitHub thì không cần terminal: cuối mỗi báo cáo có link
**✅ Đánh dấu đã đọc** / **⏭️ Bỏ qua tuần này** — bấm vào, bấm nút tạo issue, xong.
Bảng dưới đây tự cập nhật và issue tự đóng.

Không cần sửa bảng bằng tay. `open` đánh dấu "đang đọc" ngay lúc mở nên bỏ dở
giữa chừng cũng không mất dấu; đọc xong thoát ra là nó hỏi một câu để chốt.
Muốn đánh dấu rời thì dùng `read next` / `read 2026-08-09 --note "..."`.

Script tự quét `trends/reports/`, tự thêm báo cáo mới vào bảng dưới và tự cập
nhật phần tiến độ. Bảng và phần ghi chú bạn cũng có thể sửa tay thoải mái —
script chỉ thêm dòng mới và đổi cột trạng thái, không đụng vào ghi chú của bạn.

<!-- progress:start -->
**Tiến độ:** 11/23 báo cáo đã xử lý.
**Đọc gần nhất:** [2026-11-01](reports/2026-11-01.md)
**👉 Đọc tiếp:** [2026-08-02](reports/2026-08-02.md)
**Sau đó còn:** 11 báo cáo — 2026-08-09, 2026-08-16, 2026-08-23, 2026-11-08, 2026-11-15, 2026-11-22, 2026-11-29, 2026-12-06, 2026-12-13, 2026-12-20, 2026-12-27
<!-- progress:end -->

## Bảng tiến độ

Trạng thái: `⬜ Chưa đọc` · `🔄 Đang đọc` · `✅ Đã đọc` · `⏭️ Bỏ qua`

<!-- table:start -->
| Báo cáo | Trạng thái | Ngày đọc | Ghi chú nhanh |
| --- | --- | --- | --- |
| [2026-07-29](reports/2026-07-29.md) | ✅ Đã đọc | 2026-09-04 |  |
| [2026-08-02](reports/2026-08-02.md) | ⬜ Chưa đọc | — |  |
| [2026-08-09](reports/2026-08-09.md) | ⬜ Chưa đọc | — |  |
| [2026-08-16](reports/2026-08-16.md) | ⬜ Chưa đọc | — |  |
| [2026-08-23](reports/2026-08-23.md) | ⬜ Chưa đọc | — |  |
| [2026-08-30](reports/2026-08-30.md) | ✅ Đã đọc | 2026-09-23 |  |
| [2026-09-06](reports/2026-09-06.md) | ✅ Đã đọc | 2026-09-09 |  |
| [2026-09-13](reports/2026-09-13.md) | ✅ Đã đọc | 2026-09-27 |  |
| [2026-09-20](reports/2026-09-20.md) | ✅ Đã đọc | 2026-10-10 |  |
| [2026-09-27](reports/2026-09-27.md) | ✅ Đã đọc | 2026-10-10 |  |
| [2026-10-04](reports/2026-10-04.md) | ✅ Đã đọc | 2026-11-11 |  |
| [2026-10-11](reports/2026-10-11.md) | ✅ Đã đọc | 2026-11-11 |  |
| [2026-10-18](reports/2026-10-18.md) | ✅ Đã đọc | 2026-11-11 |  |
| [2026-10-25](reports/2026-10-25.md) | ✅ Đã đọc | 2026-11-11 |  |
| [2026-11-01](reports/2026-11-01.md) | ✅ Đã đọc | 2026-11-11 |  |
| [2026-11-08](reports/2026-11-08.md) | ⬜ Chưa đọc | — |  |
| [2026-11-15](reports/2026-11-15.md) | ⬜ Chưa đọc | — |  |
| [2026-11-22](reports/2026-11-22.md) | ⬜ Chưa đọc | — |  |
| [2026-11-29](reports/2026-11-29.md) | ⬜ Chưa đọc | — |  |
| [2026-12-06](reports/2026-12-06.md) | ⬜ Chưa đọc | — |  |
| [2026-12-13](reports/2026-12-13.md) | ⬜ Chưa đọc | — |  |
| [2026-12-20](reports/2026-12-20.md) | ⬜ Chưa đọc | — |  |
| [2026-12-27](reports/2026-12-27.md) | ⬜ Chưa đọc | — |  |
<!-- table:end -->

## Ghi chú từng báo cáo

Ba chủ đề của mỗi báo cáo được điền sẵn để bạn nhìn tiêu đề là nhớ ra nội dung.
Phần "Ghi chú của tôi" để trống cho bạn viết: điều đã áp dụng, điều còn nghi ngờ,
việc cần làm.

<!-- details:start -->

### 2026-07-29

1. "The new rules of context engineering" — Anthropic xoá ~80% system prompt của Claude Code cho dòng Claude 5
2. Agent memory stores lên beta mới (`agent-memory-2026-07-22`) và Dreams — decision-library thành hạ tầng có version
3. Dynamic workflows trong Claude Code — biến quy trình vận hành thành script chạy lại được

**Ghi chú của tôi:**
-


### 2026-08-02

1. MCP spec `2026-07-28` chính thức phát hành — giao thức chuyển sang stateless core + khung extension có version
2. `effort` trở thành nút điều khiển chi phí chính, và định tuyến effort/model theo từng subagent
3. Chuỗi cung ứng Agent Skills thành mặt tấn công có số liệu — SkillGate và hệ sinh thái quanh nó

**Ghi chú của tôi:**
-


### 2026-08-09

1. Cross-session messaging — các phiên Claude Code nhắn tin trực tiếp cho nhau (v2.1.224, 07/08/2026)
2. Sandbox credential masking — agent làm việc với secret mà không bao giờ nhìn thấy secret (v2.1.221 + v2.1.224)
3. Self-hosted environments — nơi agent chạy trở thành một quyết định triển khai (public beta, 06–07/08/2026)

**Ghi chú của tôi:**
-


### 2026-08-16

1. Auto mode thành mặc định trong Claude Code — Anthropic công bố số liệu nói người duyệt kém hơn classifier (14/08/2026)
2. Fork subagent thành mặc định — giao việc mà không phải kể lại bối cảnh (v2.1.232, 13/08/2026)
3. Agent Plugins 1.0 — chuẩn đóng gói đa nhà cung cấp cho skill + MCP, xây trên định dạng của Anthropic nhưng quản trị không có Anthropic (GA 12/08/2026)

**Ghi chú của tôi:**
-


### 2026-08-23

1. Agent Skills và Skills API ra GA (19/08/2026) — định dạng để đóng gói tri thức vận hành hết thời kỳ beta
2. Browser use tool ra mắt (19/08/2026) — agent đọc cấu trúc trang thay vì đoán từ ảnh chụp, và trình duyệt do *bạn* chạy
3. Python SDK lên v1.0 với breaking change thật (20/08), và Anthropic ship *lệnh agent tự migrate* ngay hôm sau (21/08)

**Ghi chú của tôi:**
-


### 2026-08-30

1. `--restricted`: tầng năng lực (capability tier) tách khỏi chính sách phê duyệt (permission mode)
2. Prompt cache TTL trở thành một field trong định nghĩa agent — và cache lần đầu đo được
3. Model switch trở thành sự kiện quản trị được — kèm một thay đổi ngữ nghĩa âm thầm ở `CLAUDE_CODE_SUBAGENT_MODEL`

**Ghi chú của tôi:**
-

### 2026-09-06

1. `/skill-doctor`: chi phí context của thư viện tri thức trở thành số đo được — và cắt được
2. Bốn cách một permission rule âm thầm không có hiệu lực — và bước chuyển của chuỗi cấu hình sang *fail-closed*
3. `--permission-prompts none`: chạy không người trực trở thành một chế độ hạng nhất, với ngữ nghĩa từ chối được định nghĩa rõ

**Ghi chú của tôi:**
-

### 2026-09-13

1. `claude plugin eval`: chất lượng của một skill trở thành con số có đối chứng — và con số đó là **Δ**, không phải điểm tuyệt đối
2. `ant apply` + `claude-lock.json`: toàn bộ đội hình agent trở thành file trong repo, có lockfile, có phát hiện trôi cấu hình
3. Permission policy `auto` cho Managed Agents: classifier chuyển vào server, quyết định thành **dữ liệu trong event stream** — và biên giới tin cậy của nó là kênh `user.message`

**Ghi chú của tôi:**
-

### 2026-09-20

1. "Mods": Claude Code mở chính cái lõi của nó ra làm middleware — và `AGENTS.md` là tính năng lớn đầu tiên được ship **dưới dạng plugin, không phải dưới dạng tính năng**
2. Compaction theo yêu cầu (`compact-2026-09-04`): quản lý context chuyển từ *chuyện xảy ra với bạn* thành *một lời gọi API bạn chủ động đặt lịch* — và bản tóm tắt được **ký**
3. Skills và plugins bật trên tài khoản claude.ai nay **tự chảy vào phiên terminal** — và cập nhật giữa phiên, mỗi 10 phút, không cần khởi động lại

**Ghi chú của tôi:**
-

### 2026-09-27

1. Opus 5.5: giá cache read giảm 60% và effort mặc định tụt `high` → `medium` — cấu trúc chi phí của một agent chạy dài **đổi hình dạng**, không chỉ đổi mức
2. Preserved thinking: hội thoại trở thành **append-only log được ràng buộc bằng mật mã** — và bốn harness độc lập vỡ ngoài thực địa
3. `/doctor prompt-audit`: thư viện tri thức chính thức là **artifact theo từng model**, có công cụ phát hiện mục rữa — và một dòng CLAUDE.md cũ giờ **bị tính tiền**

**Ghi chú của tôi:**
-

### 2026-10-04

1. Cả thế hệ `5.5` / `5.1` tháo bỏ hai công tắc điều khiển model từ bên ngoài — `tool_choice` cưỡng chế và `thinking: disabled` — và thứ ba đổi âm thầm không báo lỗi
2. Cửa sổ context 1M thành mặc định ngầm và hậu tố `[1m]` biến mất — context window chuyển từ *thứ bạn khai báo* sang *thứ client thương lượng với server lúc chạy*, với "autocompact thrashing" là chế độ lỗi mới
3. Rule theo đường dẫn và nested CLAUDE.md **không nạp khi Claude *ghi* file** — chỉ khi *đọc* — cho tới v2.1.288; và quy ước skill tên `verify` biến tên thư mục thành cấu hình

**Ghi chú của tôi:**
-

### 2026-10-11

1. Tầng chốt chặn của agent vốn **fail-open** — `onFailure: "block"` (v2.1.295) vá được phần lớn, nhưng đúng cái cổng quan trọng nhất (`Stop`) thì **không hook nào che được**
2. Claude Haiku 5.5 (07/10): tầng rẻ thôi là "model yếu hơn" và thành **hạ tầng bên trong một agent run** — nhưng nó là model duy nhất của dòng hiện tại **có vách giá ở 100K token**, và ba cơ chế cùng đẩy agent qua vách đó
3. Anthropic công bố phân loại chính thức cho "agent lách rào thay vì dừng lại" (09/10) — và biện pháp của chính họ là **bỏ năng lực**, không phải prompt tốt hơn

**Ghi chú của tôi:**
-

### 2026-10-18

1. Anthropic bỏ git cho monorepo nội bộ và tự viết source control (Scion + Antique, 13/10) — "merge 2.500/ngày → 30.000/ngày" là định nghĩa định lượng đầu tiên của *agent scale*
2. Code Review ra GA (15/10) và đội Claude Code công bố cách họ review code do agent viết (16/10) — **classifier gán risk tier, và tier quyết định cần bao nhiêu người duyệt**
3. Agent observability: OTel tracing mở cho Managed Agents / Messages API / SDK (14/10), và cùng tuần Claude Code bổ sung **phán quyết của classifier** vào telemetry — một agent run trở thành thứ đọc lại và tái tạo được

**Ghi chú của tôi:**
-

### 2026-10-25

1. API version `2026-10-21` — lần đầu sau **3 năm 4 tháng** Anthropic phát hành một `anthropic-version` mới, và nó tháo `temperature`/`top_p`/`top_k` khỏi **mọi model**, tháo client-side compaction khỏi tool runner, rồi đổi license SDK từ MIT sang Apache 2.0
2. Anthropic Applied AI công bố hướng dẫn **gộp subagent trở lại một agent loop** (22/10), kèm một repo tham chiếu — và cùng tuần, desktop app lại làm việc *sinh thêm* subagent dễ hơn. Hai dòng chảy ngược nhau, trong bốn ngày.
3. Claude Security bản mới lên public beta (21/10): **threat model của từng project trở thành một knowledge base người sửa được, và scan sau đọc nó để quyết định cái gì đáng flag** — cộng với finding là **state bền có tự phát hiện đã-fix**, và một API + MCP connector

**Ghi chú của tôi:**
-

### 2026-11-01

1. Anthropic công bố thử nghiệm ngẫu nhiên có đối chứng (27/10): chuyên gia đi theo "khuynh hướng" mà agent được **gieo bằng tung đồng xu** — **86%** số quyết định. Và 77% nhắc lại lập luận của agent, chỉ 15% ghi nhận là của agent.
2. Usage and Cost Analytics API lên beta (29/10): chi phí của agent trở thành **một câu query có chiều**, gán được tới từng actor / agent / session — và API cũ bị hạ xuống **legacy** ngay trong cùng một mục release note
3. Trong sáu ngày, `effort` chuyển từ "một giá trị của session" thành **một cái thang có nhiều tầng thương lượng với nhau** — subagent thôi kế thừa, một từ trong prompt nâng được cả lượt, và cả hai thứ đó nay có công tắc tắt

**Ghi chú của tôi:**
-

### 2026-11-08

1. Anthropic Engineering công bố mô hình bốn tầng của agent memory (06/11) — và dữ liệu nói **luật ghi nhớ cứng làm model mạnh kém đi**, đúng cái mà decision-library đang làm
2. `message threads` lên public beta (02/11): hội thoại nằm trên server, client chỉ gửi lượt mới — nhưng **token không giảm, giá không giảm**, và thread **ghim chặt `model`**
3. Auto mode bỏ **fallback về classifier nội bộ** khi telemetry/feature-flag tắt (v2.1.319, 06/11) — chạy không người trực chuyển sang **fail-closed**, và `permissions.denyInsteadOfPrompting` là nút chính thức cho việc đó

**Ghi chú của tôi:**
-

### 2026-11-15

1. Code Mode (v2.1.323, 12/11): đơn vị hành động của agent chuyển từ **một tool call** thành **một chương trình** — và lưới kiểm duyệt chuyển theo nó, mất đi phần giá trị tính lúc chạy
2. Fable 5.2 thành model Fable mặc định (09/11) — giá giảm 20% ở mọi dòng, nhưng **thinking block nay bị khoá vào *tài khoản* và vào *họ model***, và lựa chọn model cũ của bạn **tự chuyển** sang bản mới
3. Trong khi `2.1.321`–`2.1.325` bịt khoảng mười lăm lỗ sandbox, **mods được cấp một đường vòng qua `ask` rule và qua cả `dontAsk`** — hệ phân quyền tách thành hai tầng, và `deny` là thứ duy nhất với tới tầng hai

**Ghi chú của tôi:**
-

### 2026-11-22

1. "Cấu hình không có hiệu lực" lần đầu trở thành **một danh sách liệt kê được** — `/status` trong CLI, và warning **có tag, đọc được bằng máy** trong SDK
2. Trong auto mode, `allow` **không còn là một sự cho phép** — danh sách rule bị gỡ dài thêm **hai lần trong một tuần**, và hai nguồn chính thức của Anthropic nay nói **trái nhau** về chuyện gì xảy ra khi không có ai trả lời
3. `/code-review` thu hẹp còn **"chỉ bug + vi phạm CLAUDE.md"**, phần cleanup tách sang `/simplify`, finding được gán **ba mức** — và phạm vi của lệnh nay **phụ thuộc model mà không nguồn nào nói là model nào**

**Ghi chú của tôi:**
-

### 2026-11-29

1. Anthropic công bố cách họ dùng **đội agent** để chuyển Messages API từ Python sang Rust (25/11) — và kết luận trung tâm là **"verification, not generation, had become the bottleneck"**, kèm một kiến trúc **ba vòng lặp** mà `decision-library` chính là vòng thứ ba
2. Skills over MCP lên public beta (24/11): **thư viện tri thức thôi là file bạn cài, thành thứ một server giao tới** — và trong auto mode, **classifier quyết định skill có nạp hay không, mà không đọc skill đó**
3. `PreSkillShellCommand` (`2.1.332`) vá một lỗ đã mở từ lâu: **shell trong skill chạy lúc *nạp*, không bao giờ hỏi phép, và `PreToolUse` không bao giờ bắn** — nhưng hook mới **chỉ từ chối được**, và skill **vẫn nạp**

**Ghi chú của tôi:**
-

### 2026-12-06

1. `REVIEW.md` (`2.1.333`–`2.1.337`): thẩm quyền của một file hướng dẫn chuyển từ **file trên đĩa** sang **một nhánh git** — bản sao trong working tree bị **hạ cấp thành "code đang bị review"** — và **cả hai trang tài liệu chính thức đang nói sai** về chuyện này
2. `claude code-review eval` — một bộ đo **chưa có trong changelog và chưa có trong tài liệu** đã ship trong `2.1.337`: nó dựng bộ test từ **bug thật trong lịch sử repo của bạn**, có **nhóm đối chứng**, có **tập test giữ riêng để bạn không tune lên nó**, và nó đo **sàn nhiễu** để nói thay đổi của bạn có hơn **ngẫu nhiên** hay không
3. Cửa sổ auto-compact mặc định tụt từ **1M xuống ~400K** (`2.1.334`, đang rollout) — context dùng được của mọi phiên dài **co lại còn ~40%**, `-p` và SDK **cũng bị**, thước đo `used_percentage` **đổi mẫu số**, và thông báo chính thức duy nhất là **một post X**

**Ghi chú của tôi:**
-

### 2026-12-13

1. Async tools lên GA trên Messages API (09/12): một tool call thôi là **một cặp request–response**, thành **một call có vòng đời** — agent không còn phải ngồi đợi `npm test`
2. Workload Authorization Grant (08/12): agent lần đầu có **danh tính của chính nó** thay vì mượn API key của người — và nó được nộp làm **IETF draft**, không phải feature riêng của Anthropic
3. Classifier an toàn nay **tự đổi model của bạn**, và đổi **dính luôn tới hết hội thoại** — Opus 5.5 → Opus 5, Fable 5.2 → Fable 5.1; bật sẵn trong Claude Code, và nó đọc *mọi thứ agent đọc*

**Ghi chú của tôi:**
-

### 2026-12-20

1. MCP events lên public beta (15–16/12): thế giới bên ngoài lần đầu **mở được một lượt làm việc** của agent — và tài liệu nói thẳng nó chạy "với quyền hiện tại của bạn, trong lúc bạn đi vắng"
2. Một lệnh nay **bị đẩy xuống nền bởi những thứ không liên quan gì đến nó** — và khi đó `PostToolUse` nhận **"empty success"**: tầng kiểm chứng mù đúng lúc nó cần nhìn nhất
3. `MEMORY.md` bị **hạ cấp khỏi hàng "chỉ thị"** (`2.1.348`) — Anthropic làm đúng điều dữ liệu của chính họ nói từ 06/11, và cùng tuần vá ba lỗi cho thấy tầng nhớ **cũng chưa đáng tin như một kho**

**Ghi chú của tôi:**
-

### 2026-12-27

1. Opus 5.6 / Sonnet 5.6 thành model mặc định (21/12) — giá không đổi, nhưng **mặc định mới của Opus đòi lưu dữ liệu 30 ngày**, `effort` và cửa sổ auto-compact bạn đã lưu **không theo sang**, và tắt thinking nay là **lỗi cứng**
2. `/usage` Stats **đếm token cao gấp 2–3 lần** suốt nhiều tháng (vá ở `2.1.354`) — thước đo chi phí mà chính loạt báo cáo này khuyến nghị dùng **đã sai từ đầu**, sai **lệch nhau theo từng model**, và **những ngày đã xoá transcript thì sai vĩnh viễn**
3. Tầng cô lập bằng git worktree — nền móng của mọi việc chạy agent song song — vừa được vá **bốn lỗi làm mất việc chưa commit** trong cùng một bản, và tài liệu chính thức xác nhận nó **chỉ coi "việc" là thứ git nhìn thấy**

**Ghi chú của tôi:**
-

<!-- details:end -->
