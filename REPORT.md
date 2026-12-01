# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Phan Tuấn Đức · **MSSV:** 2A202603818 · **Provider / model:** `LLM_PROVIDER=openai`, `MODEL_STRONG=gpt-4o`, `MODEL_FAST=gpt-4o-mini`

---

## 0. Đọc repo (mục 0.1)

1. **Benchmark công bằng & cộng token đa luồng:** Trong `kb/llm.py`, mọi hệ thống đều gọi cùng hàm `chat()` (cùng client, cùng `MODEL_STRONG`, cùng `max_tokens`) và cùng `flat_rag.generate()` / `ANSWER_SYSTEM` — chỉ khác phần `context` đưa vào. Token/latency của mỗi luồng được lưu trong `threading.local()` (`_local.usage`); khi chạy song song bằng `imap()` / `pmap()`, mỗi worker reset counter riêng rồi cộng dồn kết quả vào `parent` thông qua `_merge(parent, child)` dưới `_lock`.
2. **Metadata của một trang (`kb/crawl.py`):** Mỗi trang trong `data/raw/*.md` có front-matter gồm `slug`, `title`, `section`, `prev`, `next`, `links`, `symbols`, kèm nội dung `markdown`. Trong đó: `links` và `next` dùng cho tool `follow_links` (Part 3) và cạnh `LINKS_TO`/`NEXT` (Part 5); `symbols` dùng cho cạnh `MENTIONS`/`MEMBER_OF` (Part 5).
3. **Các loại câu hỏi trong `data/questions.json` (25 câu):** `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1). Dự đoán ban đầu: `flat` sẽ gặp khó ở `multi_hop`, `cross_component`, `aggregation` và `conflict` vì top-6 chunk có thể chỉ lấy được một vế hoặc bỏ sót trang liên kết.

---

## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| `examples` | 13 |
| `features` | 12 |
| `installing` | 10 |
| `basics` | 8 |
| `best-practices` | 7 |
| `integrations` | 6 |
| `about` | 5 |
| `graph-nexus` | 3 |
| `site` | 1 |

- **Trang dài nhất:** `graph-nexus-timeline-js-api` (41,246 ký tự) · **Trang ngắn nhất:** `examples-teammessages` (105 ký tự).
- **Số cặp gần trùng khác section (shingle 5 từ, Jaccard ≥ 0.5):** **16 cặp** (đều là `graph-nexus-timeline-js-*` ↔ `graph-nexus-timeline-react-*`, cao nhất là `handling-time` với Jaccard 0.978).
- **Top symbol (số trang xuất hiện):** `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Chart.merge` (6), `Chart.expand` (6).
- **Nhận xét:** Corpus có nhiều trang `timeline-js` và `timeline-react` gần như trùng lặp nên dễ chiếm hết top-k của chunk retrieval. Ngoài ra, nhiều câu hỏi cần ghép thông tin rải ở nhiều trang (ví dụ `combos` + `layout-basics`, hoặc `pdf-export` + `third-party-libraries` có mâu thuẫn), khiến việc chỉ lấy top-k chunk đơn lẻ dễ thiếu vế hoặc chọn nhầm một phía.

---

## 2. Chunking, BM25, flat RAG

So sánh `fixed_chunks` và `heading_chunks` trên **23 câu có `gold_pages`** (top-6):
- **Mean gold-page recall@6:** `fixed` = **0.920** vs `heading` = **0.935**.
- Trên 8 câu đầu (`q01`–`q08`), cả hai đều đưa được ít nhất 1 trang gold vào top-6 (8/8). Khác biệt nằm ở câu đa nguồn `q11` (`conflict`, 3 trang gold): `fixed` chỉ đạt **0.67** (2/3 trang), còn `heading` đạt **1.00** (3/3 trang).
- **Vì sao breadcrumb & tokenizer tách `camelCase` giúp BM25:** Breadcrumb (`Title > H2 > H3`) gắn ngữ cảnh tiêu đề vào mọi chunk con nên đoạn giải thích ngắn vẫn khớp được từ khoá chủ đề (ví dụ `PDF Export`). Tokenizer tách `GraphNexus.webGLSupport()` thành `graphnexus.webglsupport`, `graphnexus`, `webglsupport`, `web`, `gl`, `support` giúp khớp cả truy vấn viết tên hàm đầy đủ lẫn truy vấn mô tả bằng từ tự nhiên.

---

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| `q01` (WebGL support) | 1 | `answer("")` (`sufficient=True`) | Đủ ngữ cảnh ngay sau search ban đầu |
| `q14` (Timeline 2.0 React vs JS) | 2 | `search("Timeline 2.0 migration React vs plain JavaScript differences")` → `answer("")` | Đủ ngữ cảnh sau 1 bước search bổ sung |
| `q24` (Commercial license cost) | 3 | `search(...)` lặp biến thể truy vấn (đến bước 3 không thêm item mới) | Bị kẹt (hành động mới không thêm bằng chứng) |
| `q25` (Install in Svelte) | 1 | `search("install Nexus in a Svelte application")` (không thêm item mới) | Bị kẹt ngay bước 1 (`sufficient=False`) |

- **Chi phí so với `flat`:** Trung bình `agentic` gọi **2.2 LLM calls/câu** (gồm ~1.2 lần `judge` bằng `gpt-4o-mini` + 1 lần `generate` bằng `gpt-4o`), latency trung bình **3.82s** (gấp ~2.1× so với `1.79s` của `flat`), lượng token đầu vào tăng từ **1,000 → 1,763 tokens/câu**. Tuy nhiên, nhờ `judge` dùng model `fast` (`0.1 / 0.5` USD/1M), `cost/q` của `agentic` (**\$0.0021**) tương đương/thấp hơn chút so với `flat` (**\$0.0026**) vì chỉ 1 lần `generate` mạnh và context trung bình được chọn lọc lại.

---

## 4. Compiled wiki

- **Mâu thuẫn tìm được (`data/wiki/_lint.md`, tổng 11 dòng `CONFLICT:`):**
  - **export:** `**CONFLICT:** PDF export is described as not requiring dependencies [graph-nexus-features-pdf-export][graph-nexus-installing-using-graph-nexus-with-plain-javascript], while another source mentions the use of PDFKit for PDF creation. [graph-nexus-integrations-third-party-libraries]`
  - Kiểm chứng trên trang gốc: đúng với nội dung 2 trang (một trang khẳng định không cần thư viện bên thứ ba, trang `third-party-libraries` liệt kê PDFKit).
- **Chi phí index wiki (`out/index_costs.json`):** **132** lời gọi LLM, **198,451** token vào / **33,388** token ra, tổng **\$0.2825** (`679.1s`).

---

## 5. Knowledge graph

- **Tổng đồ thị (`out/graph.json`):** **1,154 nodes**, **4,918 edges** (so với `--no-llm`: 398 nodes, 1,557 edges).

| Nhóm | Chi tiết số lượng | Lớp |
|---|---|---|
| Node deterministic | `Symbol` (266), `Page` (110), `Section` (11), `Object` (11) | deterministic |
| Node LLM | `Feature` (210), `Option` (183), `Value` (108), `Component` (87), `Method` (77), `Library` (51), `Event` (30), `Mode` (10) | llm |
| Cạnh deterministic | `MENTIONS` (434), `MEMBER_OF` (415), `LINKS_TO` (347), `IN_SECTION` (110), `NEXT` (95) | deterministic |
| Cạnh LLM (1,068) | `PART_OF` (374), `CONFIGURED_BY` (364), `REQUIRES` (123), `DEFAULT_IS` (89), `INCOMPATIBLE_WITH` (46), `ALTERNATIVE_TO` (31), `IGNORES` (21), `REPLACED_BY` (20) | llm |
| Cạnh derived (2,449) | `MENTIONED_IN` (1,355), `RELATED` (1,094) | derived |

- **Tỉ lệ triple bị loại:** Trong 1,112 triple thô do LLM sinh ra, giữ **1,068**; loại **2.4%** (27 triple) vì sai quan hệ ontology và **1.5%** (17 triple) vì sai `evidence_ok` hoặc thiếu trường.
- **3 triple hữu ích:** `sym:Chart.layout DEFAULT_IS ent:organic` (`graph-nexus-basics-layout-basics`), `sym:Chart.layout CONFIGURED_BY ent:organic` (`graph-nexus-basics-time-bar`), và các cặp `REQUIRES` / `INCOMPATIBLE_WITH` nối tính năng giữa các trang.
- **1 triple sai/nhiễu lọt bộ lọc:** `sym:Chart.layout CONFIGURED_BY ent:organic` trích từ `examples-suppliernetwork` với evidence `"Layout\n\n Organic Hierarchy Sequential..."` — chuỗi này có mặt nguyên văn trên trang (qua `evidence_ok`) và `CONFIGURED_BY` nằm trong ontology, nhưng thực chất chỉ là danh sách tab/nút UI trong ví dụ chứ không phải mô tả cấu hình API.

---

## 6. GraphRAG

- **Phân tích `q11` (mâu thuẫn PDF):**
  - `flat` top-6 lấy được cả 3 trang gold (`third-party-libraries`, `about-security`, `features-pdf-export`).
  - `graph` (`HUB_DEGREE=40`) sinh subgraph **324 nodes, 801 edges** và chọn 6 trang: `features-pdf-export`, `about-accessibility`, `timeline-js-export`, `integrations-third-party-libraries`, `timeline-js-api`, `timeline-react-export` — thiếu `about-security` nên chỉ đạt `recall = 0.67`, `score = 0.5`.
- **Nếu bỏ hub cut-off (`HUB_DEGREE = ∞`):** Subgraph trên `q11` phình từ **324 nodes / 801 edges** lên **733 nodes / 2,558 edges** (hơn gấp đôi số node và gấp 3.2× số cạnh) do lan qua các node bậc cao, làm loãng xếp hạng trang (`about-security` vẫn không vào top-6) và tăng nhiễu context.

---

## 7. Benchmark

Bảng chính từ `out/benchmark.md` (25 câu, `MODEL_STRONG = gpt-4o`, `MODEL_FAST = gpt-4o-mini`, giá placeholder `strong 2/10`, `fast 0.1/0.5` USD/1M):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| `closed_book` | 22% | 0% | 2.12 | 1.0 | 52 / 73 | 0.0008 | 0 |
| `flat` | 94% | 93% | 1.79 | 1.0 | 1000 / 60 | 0.0026 | 0 |
| `agentic` | 94% | 92% | 3.82 | 2.2 | 1763 / 80 | 0.0021 | 0 |
| `wiki` | 62% | 96% | 1.68 | 1.0 | 981 / 27 | 0.0022 | 0 |
| `graph` | 74% | 71% | 1.94 | 1.0 | 2637 / 47 | 0.0057 | 0 |
| `hybrid` | 94% | 93% | 1.85 | 1.0 | 2828 / 55 | 0.0062 | 0 |

1. **Hệ thống thắng theo loại câu:** `flat`, `agentic` và `hybrid` cùng đạt **94%** tổng thể (và **100%** trên `multi_hop`, `cross_component`, `unanswerable`). `agentic` nhỉnh hơn trên `aggregation` (**100%** vs 75% của `flat` nhờ gom thêm bằng chứng ở `q07`). `wiki` đạt recall trang rất cao (**96%**) nhưng accuracy chỉ **62%** vì bài wiki đã nén mất chi tiết cụ thể (ví dụ `q01`, `q04`, `q07` trả lời `"does not cover"` dù đúng trang được trích). `graph` thuần đạt **74%** (thua ở `multi_hop` 50%, `aggregation` 50% do chỉ giữ 1 chunk/trang và dễ bỏ sót trang khi chưa khớp seed tốt).
2. **Recall vs Accuracy:** Recall cao **không đảm bảo** accuracy cao. Ví dụ rõ nhất là `wiki`: recall đạt **96%** (cao nhất) nhưng accuracy chỉ **62%** vì thông tin chi tiết bị lược khi tóm tắt sang wiki. Ngược lại ở `q11` (`conflict`), `flat` đạt `recall = 1.0` (có đủ trang gold) nhưng `score = 0.5` vì câu trả lời chọn một phía thay vì chỉ ra mâu thuẫn.
3. **Điểm hoà vốn:** `wiki` tốn **\$0.2825** index và tiết kiệm **\$0.0004/câu** so với `flat` (`0.0026 - 0.0022`) → cần **~706 câu hỏi** mới hoà vốn (nhưng accuracy giảm mạnh từ 94% xuống 62%). `graph` tốn **\$0.8977** index và `cost/q` (**\$0.0057**) lại **đắt hơn** `flat` (**\$0.0026**) do context dài (2,637 vs 1,000 input tokens) → **không bao giờ hoà vốn** về chi phí token.
4. **Kiểm tra tay 5 câu của judge (`out/bench_results.jsonl`):**
   - `flat q02` (`score=0.5`): đồng ý — đúng ý chính nhưng thêm suy đoán ngoài tài liệu.
   - `flat q11` (`score=0.5`): đồng ý — chọn một phía thay vì nêu mâu thuẫn.
   - `agentic q13` (`score=0.0`): đồng ý — từ chối sai dù tài liệu có đề cập.
   - `wiki q01` (`score=0.0`): đồng ý — từ chối sai do bài wiki bị mất chi tiết `GraphNexus.webGLSupport()`.
   - `graph q06` (`score=0.0`): đồng ý — trả lời sai tác động của self-links lên PageRank.
   - Tỉ lệ đồng ý: **5/5**. Thiên lệch tiềm ẩn khi judge cùng model (`gpt-4o`): có thể ưu tiên văn phong tự nhiên/dài của chính `gpt-4o` (Zheng et al. 2023; Panickssery et al. 2024).
5. **Bootstrap 95% CI (1,000 lần lấy mẫu lại, 25 câu):**
   - `flat - graph`: **+19.7%** (95% CI: `[+6.0%, +36.0%]`) → không chứa 0, `flat` hơn `graph` có ý nghĩa thống kê.
   - `flat - wiki`: **+32.0%** (95% CI: `[+16.0%, +48.0%]`) → không chứa 0, `flat` hơn `wiki` rõ rệt.
   - `flat - agentic`: **0.0%** (95% CI: `[-8.0%, +10.0%]`) → chứa 0, chưa đủ bằng chứng phân biệt trên 25 câu.
- **Giới hạn:** Cỡ mẫu nhỏ (25 câu, đặc biệt nhóm `conflict` chỉ có 1 câu, `aggregation` và `unanswerable` mỗi nhóm 2 câu), chạy 1 lần mỗi câu, judge dùng cùng model với generator (`gpt-4o`), và đơn giá token đang dùng cấu hình mặc định.

---

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK ~100–200 trang của công ty, tôi sẽ chọn `flat` RAG (dùng `heading_chunks` + BM25 có tách `camelCase`, hoặc bật `agentic` cho các truy vấn tổng hợp/đa bước), vì `flat` đạt accuracy **94%** ngang bằng `agentic` và `hybrid`, độ trễ thấp nhất (**1.79s**), chi phí mỗi câu thấp (**\$0.0026**) và **không tốn chi phí index LLM** (\$0.28–\$0.90). Chỉ nên đầu tư thêm `graph` hoặc `agentic` khi corpus lớn hơn nhiều, ít nêu tên API trực tiếp, hoặc có nhiều câu hỏi tổng hợp toàn cục mà `flat` top-k bỏ sót ngữ cảnh."*
