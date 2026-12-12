# Báo cáo cá nhân · Day26 Release gate — HoVaTen-MSSV

Đổi tên file theo quy tắc `MSSV_HoTen.md`, ví dụ `20241234_NguyenVanAn.md`.

> Mọi nhận định phải dẫn bằng chứng của chính bạn: trace id, version/digest, metric trong report, dòng audit. Không đưa key hay dữ liệu cá nhân thật vào báo cáo.

## 1. Thông tin

- Họ tên: Nguyễn Ngọc Vinh
- MSSV (trùng `student.yaml`): 2A202603877
- Email: 26ai.vinhnn2@vinuni.edu.vn
- Link repository: https://github.com/cuakicuc4444/K5-Track2-DAY26-NguyenNgocVinh-2A202603877-LLMOps-AgentOps-Release-Observability
- Dataset version (in ra khi chạy `eval`): `ds-74cc21a0a0`
- Hệ điều hành / Python: Windows / Python 3.12

## 2. CP1 — Trace agent ADK

- Example 1 (span tool): trace ID `d6374ea7c6194b447ef2cd260721c75c`; ảnh `cp1-trace-example1.png` và `cp1-trace-example1-detail.png`.
- Example 2 (`hello-agent-request`, tags `google-adk`, `cookbook`, metadata `example=named-trace`): trace ID `daec7a02d8daf7450a1487c19f42c51a`; ảnh `cp1-trace-named.png`.
- Example 3 (`research-pipeline`, researcher → writer): trace ID `7004c8624a486a286f863890b1afed71`; ảnh `cp1-trace-pipeline.png`. Trace có root `invocation [hello_app]`, workflow `research_pipeline`, hai agent `researcher` và `writer`; metadata `session_id=pipeline-session`.
- Example 4 (`adk-request`, score `user-feedback` = 1, NUMERIC): trace ID `71bed889641cf22879665dea052c5b81`; ảnh `cp1-trace-score.png`.
- Vì sao Example 2 phải dùng `run_async()`: `propagate_attributes` dựa vào OpenTelemetry context; chạy bất đồng bộ giữ context xuyên suốt quá trình agent chạy, nên trace name, tags và metadata được gắn đúng vào trace.

## 3. CP2 — Release unit và baseline

- Digest của v1: `sha256:417e8368e80dc27a`.
- Digest gồm `model`, `params`, `prompt`, `tools`; bỏ qua metadata mô tả như `name`, `description`, `commit_message`. Nội dung pinned được canonicalize theo thứ tự key trước khi băm, nên thay đổi cấu hình chạy sẽ đổi digest còn thay đổi mô tả thì không.
- Metric baseline v1: score 70.0%; category 85.0%, priority 65.0%, escalate 60.0%; JSON hợp lệ 100%, tool error 0%; p95 1070.8 ms; cost $0.000064/item. Dataset có 20 ticket, judge coverage 100%.
- Field yếu nhất là `escalate` (60%). T006, trace `b9a8817fae5a91a38263e7f8f38ac379`: ticket hoàn tiền nhưng output `escalate: true` (gold là false). T008, trace `f36a6568a859081f0bfe1b198cc3fd2f`: giao nhầm địa chỉ nhưng output `escalate: true` (gold là false).
- Không sửa bundle v1 đã đăng ký. Theo luồng CLI, nếu file thay đổi làm digest khác registry, eval dừng và yêu cầu tạo bundle version mới; điều này giữ cho version trong registry luôn đại diện đúng nội dung đã đăng ký.

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE: chạy `python src/run.py eval --bundle release/bundles/v1.yaml --limit 10`, sau đó gate report đầy đủ `eval-v1-baseline-full.json` với `eval-v1-limit10.json`. Kết quả INCONCLUSIVE vì candidate có 10 mẫu, thấp hơn `min_samples: 15`.
- Lần thử với bundle scratch: `scratch/v1-temp.yaml` dùng temperature 0.8; score 63.3% so với baseline 70.0%. Gate trả FAIL vì `score_drop = 0.0667 > 0.02`. JSON 1.0000 đạt ngưỡng 0.95; tool error 0.0000 đạt ngưỡng 0.05; latency ratio 1.0107 đạt ngưỡng 1.3; cost ratio 1.0000 đạt ngưỡng 2.0. Log: [gate-temperature.txt](../../submission/evidence/gate-temperature.txt).
- INCONCLUSIVE nghĩa là chưa đủ mẫu/coverage để kết luận; FAIL nghĩa là đã đủ bằng chứng nhưng có check không đạt. INCONCLUSIVE không phải PASS vì thiếu dữ liệu không chứng minh candidate an toàn.
- `score_drop` so với baseline để bắt regression của candidate ngay cả khi điểm vẫn vượt một ngưỡng tuyệt đối nào đó; trong thử nghiệm temperature 0.8, score giảm 6.67 điểm phần trăm và vượt mức cho phép 2 điểm.

## 5. CP4 — Candidate và phát hành

- Trong `v2.yaml`, thêm định nghĩa category, quy tắc priority/escalate và ví dụ; giảm temperature từ 0.2 xuống 0.1. Candidate nhắm vào điểm yếu `escalate` đã thấy ở CP2, đồng thời làm rõ phân loại category và priority.
- Metric v1 → v2 (bảng):

| Metric | v1 | v2 |
|---|---|---|
| score | 70.0% | 93.3% |
| category / priority / escalate | 85% / 65% / 60% | 95% / 95% / 90% |
| p95 latency | 1070.8 ms | 1141.2 ms |
| cost / item | $0.000064 | $0.000091 |

- Đánh đổi: p95 tăng 70.4 ms (tỉ lệ 1.0657, dưới giới hạn 1.3); cost tăng khoảng 42.2% (tỉ lệ 1.4219, dưới giới hạn 2.0). Score tăng 23.33 điểm phần trăm.
- Release `paused`: `rel-f6242cd7ee`, judge coverage 65%; reports: [baseline](../../submission/reports/rel-f6242cd7ee-baseline.json), [candidate](../../submission/reports/rel-f6242cd7ee-candidate.json), [gate](../../submission/reports/rel-f6242cd7ee-gate.json). Release `promoted`: `rel-419f4246f8`; reports: [baseline](../../submission/reports/rel-419f4246f8-baseline.json), [candidate](../../submission/reports/rel-419f4246f8-candidate.json), [gate](../../submission/reports/rel-419f4246f8-gate.json).
- PR: https://github.com/cuakicuc4444/K5-Track2-DAY26-NguyenNgocVinh-2A202603877-LLMOps-AgentOps-Release-Observability/pull/1. PR đã merge vào main, nhưng tab Checks lúc đó hiện 0; bằng chứng check `eval-gate` xanh hiện còn thiếu.
- So sánh ticket T006: v1 trace `eb5b59a9cfe954fc6de8c6122f8c3c93` dự đoán `escalate: true`; v2 trace `f89873c5ff98c08387ee692b63090066` dự đoán `escalate: false` (đúng gold). Trace v2 thuộc candidate `cand-17f3738f`.

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline** (GMT+7): khoảng 22:30 tạo hotfix v3 (`sha256:95f96518a179b46a`); 22:30:13 gate chặn, release `rel-1f039855df` (`blocked`); 22:30:30 override promote, release `rel-c8d2a754d4` (`override-promoted`); 22:30:39 rollback, release `rel-baeb69194f` (`rolled-back`). Production cuối cùng là v2 (`sha256:17f3738fc8cf61ff`).
- **Thay đổi trong hotfix** (`diff` với v2): `params.temperature` tăng từ `0.1` lên `1.0`; model `logix-mini`, `max_tokens: 256` và tool `lookup_order` không đổi. Nội dung prompt được serialize lại trong YAML.
- **Nguyên nhân gốc** và chuỗi bằng chứng: temperature cao làm giảm độ chính xác của các trường phân loại. Score giảm từ **93.3%** ở v2 xuống **75.0%** ở v3; `category` 95% → 80%, `priority` 95% → 75%, `escalate` 90% → 70%. Trace v3 `T006`, ID `b62d102676016df4f87b134c5f40ac59`, dự đoán `escalate: true` cho ticket hoàn tiền; trace `T008`, ID `04af316b13a2fe2f68dc1b05a6968350`, cũng dự đoán `escalate: true` cho ticket giao sai địa chỉ. Cả hai trace có `field_accuracy: 0.67`; version candidate `cand-95f96518`, digest `sha256:95f96518a179b46a`. Gate hỏng ở `score_drop`: **0.1833 > 0.02**; các check JSON (1.0000), tool error (0.0000), latency ratio (1.0104) và cost ratio (1.0000) đều đạt.
- **Nếu policy chỉ có ngưỡng tuyệt đối**, lỗi này có bị bắt không? Không với các ngưỡng tuyệt đối hiện có: JSON hợp lệ 100% đạt ngưỡng 95%, tool error 0% đạt ngưỡng 5%. Policy không đặt ngưỡng score tuyệt đối; nhờ so với baseline, gate mới bắt được score giảm 18.33 điểm phần trăm.
- **Override:** dùng `emergency-promotion-v1`, reason: “Hotfix được yêu cầu khẩn cấp; ghi nhận regression trước khi rollback”, ticket `INC-26001`. Override cần giới hạn theo allowlist, bắt buộc reason/ticket, có người phê duyệt độc lập và theo dõi thời hạn để rollback ngay khi có regression.
- **Rollback:** chạy `python src/run.py rollback --to-version 2 --reason "Hotfix gây regression; khôi phục production về v2" --ticket INC-26001`. Audit ghi rollback lúc 22:30:39; khoảng 9 giây sau override. Rollback chỉ dời nhãn production trong registry về version/digest v2 đã đăng ký, không cần build và deploy lại code.
- **Phòng ngừa:** giữ gate so sánh score với baseline; review mọi thay đổi temperature/prompt; yêu cầu CI và eval đủ mẫu trước promote; override chỉ dùng khi khẩn cấp, có phê duyệt/ticket và kế hoạch rollback.
- Link PR có check `eval-gate` đỏ: https://github.com/cuakicuc4444/K5-Track2-DAY26-NguyenNgocVinh-2A202603877-LLMOps-AgentOps-Release-Observability/pull/2; ảnh lần rerun: [cp5-pr-eval-gate-rerun-failed.png](../../submission/evidence/cp5-pr-eval-gate-rerun-failed.png).

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary: đã cài `assign`/`abort`; hai test trong `tests/test_my_canary.py` kiểm tra assignment không đổi khi tăng tỷ lệ và abort trả danh sách session canary để drain. Kết quả đã chạy: 2 passed. Hash ổn định theo session_id chưa đủ nếu mỗi lượt tính lại cohort theo tỷ lệ hiện tại; session đang mở có thể đổi bundle sau khi tăng tỷ lệ.
- B2 — Drift: chạy `python src/run.py drift`, PSI = **0.4339**, kết luận `drift`. Phân phối category thay đổi rõ nhất ở `giao_tre` (30.0% → 57.5%) và `hang_hong` (20.0% → 5.0%). Với production v2 trên dataset peak `ds-ca3132f843`, n=20, coverage 100%, score **90.0%** (category 85%, priority 90%, escalate 95%), JSON hợp lệ 95%, tool error 0%, p95 1141 ms, cost $0.000091/item. Evidence: [PSI drift](../../submission/evidence/drift-psi.txt), [eval v2 peak](../../submission/reports/eval-v2-peak.json).

## 8. Khó khăn và cách xử lý

- CP1 gặp Gemini `503 UNAVAILABLE` do model quá tải và lỗi thiếu module `opentelemetry.util.genai`; sau khi xử lý môi trường/model, script chạy hết và in trace score `71bed889641cf22879665dea052c5b81`.
- Khi chạy pytest, Windows báo `PermissionError` với thư mục Temp. Chuyển `TMP`/`TEMP` và `--basetemp` sang `.pytest-tmp` trong repo; kết quả cuối là 11 passed. Không đưa API key vào báo cáo.

## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus): tự đối chiếu rubric trước khi nộp; CP1 đã có ID/ảnh các trace, CP4 còn thiếu bằng chứng check xanh trên PR.
- Điều bạn học được nhiều nhất: gate phải phân biệt thiếu bằng chứng với regression; so score candidate với baseline giúp phát hiện hotfix giảm score 18.33 điểm phần trăm dù JSON/tool checks vẫn đạt.

## 10. Tài liệu tham khảo

- Tài liệu đã dùng:
- Công cụ AI đã dùng, dùng cho phần nào: Copilot/AI assistant hỗ trợ triển khai TODO, gỡ lỗi ADK/pytest và soạn nháp báo cáo; số liệu, trace và quyết định phát hành lấy từ các lần chạy của MSSV trong repo này.
