# Failure Cluster Analysis — Phase A

**Sinh viên:** Phùng Gia Bảo  
**Ngày:** 30/06/2026

---

## 1. Aggregate RAGAS Scores theo Distribution

| Metric | factual | multi_hop | adversarial |
|---|---|---|---|
| faithfulness | 0.824 | 0.584 | 0.663 |
| answer_relevancy | 0.777 | 0.499 | 0.650 |
| context_precision | 0.983 | 0.933 | 0.900 |
| context_recall | 0.898 | 0.651 | 0.508 |
| **avg_score** | **0.871** | **0.667** | **0.680** |

---

## 2. Bottom 10 Questions

| Rank | Distribution | Question | avg_score | worst_metric |
|---|---|---|---|---|
| 1 | multi_hop | Nhân viên thử việc tháng thứ 3 phát hiện vi phạm bảo mật. Họ nên và không nên làm gì theo chính sách? | 0.2083 | faithfulness |
| 2 | adversarial | Khi phát hiện malware trên máy tính công ty, nhân viên có nên tự xử lý không? | 0.2500 | faithfulness |
| 3 | multi_hop | Nếu cần mua một chiếc laptop 30 triệu cho nhân viên mới, ai phê duyệt và cần gì từ phòng CNTT? | 0.3125 | faithfulness |
| 4 | multi_hop | Một nhân viên Senior có 9 năm thâm niên được nghỉ bao nhiêu ngày phép năm và lương trong khoảng nào? | 0.3375 | faithfulness |
| 5 | adversarial | Nhân viên Manager có thể dùng VPN cá nhân (như NordVPN) khi WFH để tăng bảo mật thêm không? | 0.3707 | faithfulness |
| 6 | multi_hop | So sánh yêu cầu mật khẩu giữa policy v1.0 và v2.0 về độ dài tối thiểu, thời hạn đổi và MFA. | 0.3871 | faithfulness |
| 7 | multi_hop | Lương thử việc của nhân viên Junior mức cao nhất là bao nhiêu? | 0.3958 | faithfulness |
| 8 | factual | Nghỉ phép không lương 20 ngày cần ai phê duyệt? | 0.3977 | faithfulness |
| 9 | multi_hop | Nhân viên Manager có thâm niên 12 năm: tổng phụ cấp hàng tháng và số ngày phép năm theo v2024 là bao nhiêu? | 0.3977 | faithfulness |
| 10 | adversarial | Bao lâu phải đổi mật khẩu một lần? | 0.4028 | faithfulness |

---

## 3. Failure Cluster Matrix

*(Mỗi ô = số câu có worst_metric = row, thuộc distribution = col)*

| worst_metric | factual | multi_hop | adversarial | Total |
|---|---|---|---|---|
| faithfulness | 8 | 9 | 3 | 20 |
| answer_relevancy | 7 | 6 | 0 | 13 |
| context_precision | 1 | 0 | 1 | 2 |
| context_recall | 4 | 5 | 6 | 15 |

---

## 4. Dominant Failure Analysis

**Dominant distribution:** factual  
**Dominant metric:** faithfulness

**Lý do phân tích:**

> Distribution **factual** có tổng số failure nhiều nhất (20 câu có worst_metric rơi vào factual), cho thấy ngay cả các câu hỏi đơn giản, trực tiếp cũng khiến pipeline mắc lỗi. Nguyên nhân chính là metric **faithfulness** thấp nhất — LLM thường sinh ra câu trả lời chứa thông tin không có trong context được retrieve, đặc biệt với corpus HR policy tiếng Việt nơi các con số (ngày phép, mức lương, ngưỡng phê duyệt) rất cụ thể và dễ bị hallucinate. Khi context chứa nhiều chính sách có phiên bản khác nhau (v2023 vs v2024, v1.0 vs v2.0), LLM có xu hướng trộn lẫn thông tin từ các phiên bản, dẫn đến câu trả lời "gần đúng" nhưng không faithful với context thực tế. Ngoài ra, các câu multi_hop yêu cầu tổng hợp từ nhiều tài liệu cũng bị ảnh hưởng nặng bởi faithfulness vì LLM phải suy luận nhiều bước và dễ "bịa" thêm thông tin trung gian.

---

## 5. Suggested Fixes

| Metric yếu | Root cause | Suggested fix |
|---|---|---|
| faithfulness | LLM hallucinating — sinh thông tin ngoài context, đặc biệt các con số cụ thể và version policy | Tighten system prompt với instruction "chỉ trả lời dựa trên context, nếu không có thì nói không biết"; giảm temperature xuống 0.1-0.3; thêm post-processing kiểm tra số liệu trong answer có xuất hiện trong context không |
| context_recall | Missing relevant chunks — retriever không tìm đủ tài liệu liên quan, đặc biệt với câu adversarial và multi_hop | Tăng RERANK_TOP_K từ 3 lên 5; cải thiện chunking strategy để giữ nguyên vẹn các bảng và danh sách; thêm query expansion cho câu hỏi phủ định |
| context_precision | Too many irrelevant chunks — một số chunk không liên quan lọt vào top-k | Tinh chỉnh reranker hoặc thêm relevance threshold; loại bỏ chunk có score dưới ngưỡng tối thiểu |
| answer_relevancy | Answer doesn't match question — câu trả lời lan man, không đúng trọng tâm | Cải thiện system prompt yêu cầu trả lời trực tiếp câu hỏi; thêm instruction "trả lời ngắn gọn, đúng trọng tâm"; dùng structured output format |

---

## 6. Nhận xét về Adversarial Distribution

> Adversarial distribution có avg_score = 0.680, cao hơn multi_hop (0.667) nhưng thấp hơn nhiều so với factual (0.871). Điều đáng chú ý là **context_recall** của adversarial chỉ đạt 0.508 — thấp nhất trong 3 distributions — cho thấy retriever gặp khó khăn khi xử lý các câu hỏi có bẫy (negation trap, version conflict, policy contradiction).
>
> Pipeline **có bị ảnh hưởng** bởi version conflicts (v2023 vs v2024): câu id=44 ("Bao lâu phải đổi mật khẩu?") nằm trong bottom 10 (rank 10, avg_score=0.4028) — đây là câu hỏi mà retriever lấy cả policy v1.0 (90 ngày) lẫn v2.0 (120 ngày) và LLM không chọn đúng phiên bản hiện hành. Tương tự, câu id=50 về VPN cá nhân (rank 5, avg_score=0.3707) là policy contradiction trap — câu hỏi nghe hợp lý nhưng vi phạm chính sách. Câu id=47 về malware (rank 2, avg_score=0.2500) là negation trap mà pipeline trả lời sai hướng.
>
> Có 3/10 câu bottom 10 thuộc adversarial, cho thấy pipeline vẫn dễ bị đánh lừa bởi các câu hỏi thiết kế để khai thác điểm yếu của RAG, đặc biệt là các bẫy phủ định và xung đột phiên bản chính sách.
