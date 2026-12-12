# Báo cáo cá nhân · Day26 Release gate — HoVaTen-MSSV

Đổi tên file theo quy tắc `MSSV_HoTen.md`, ví dụ `20241234_NguyenVanAn.md`.

> Mọi nhận định phải dẫn bằng chứng của chính bạn: trace id, version/digest, metric trong report, dòng audit. Không đưa key hay dữ liệu cá nhân thật vào báo cáo.

## 1. Thông tin

- Họ tên: Nguyễn Ngọc Vinh
- MSSV (trùng `student.yaml`): 2A202603877
- Email: 26ai.vinhnn2@vinuni.edu.vn
- Link repository:
- Dataset version (in ra khi chạy `eval`):
- Hệ điều hành / Python:

## 2. CP1 — Trace agent ADK

- Trace Example 1 (span tool), Example 2 (tên/tag/metadata), Example 3 (span từng agent), Example 4 (score), mỗi trace ghi trace id + ảnh hoặc link:
- Vì sao Example 2 phải dùng `run_async()`:

## 3. CP2 — Release unit và baseline

- Digest của v1:
- Trường nào nằm trong digest, trường nào không, vì sao:
- Metric baseline v1 (score và từng field, json_valid, tool_error, p95, cost):
- Field yếu nhất và 2 trace minh họa (trace id + ticket id + output sai ở đâu):
- Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng:

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE: lệnh, kết quả, lý do:
- Lần thử với bundle `scratch/`: lệnh, kết quả, check nào hỏng/đạt:
- INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS:
- Vì sao `score_drop` so với baseline:

## 5. CP4 — Candidate và phát hành

- Bạn sửa gì trong `v2.yaml`, nhắm vào điểm yếu nào ở CP2:
- Metric v1 → v2 (bảng):

| Metric | v1 | v2 |
|---|---|---|
| score | | |
| category / priority / escalate | | |
| p95 latency | | |
| cost / item | | |

- Đánh đổi cost/latency so với giới hạn trong policy:
- Release `paused` (judge-timeout) và `promoted`: release id, đường dẫn evidence:
- Link PR có check `eval-gate` xanh:
- So sánh trace v1 và v2 trên cùng một ticket (trace id):

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline** (GMT+7): khoảng 22:30 tạo hotfix v3 (`sha256:95f96518a179b46a`); 22:30:13 gate chặn, release `rel-1f039855df` (`blocked`); 22:30:30 override promote, release `rel-c8d2a754d4` (`override-promoted`); 22:30:39 rollback, release `rel-baeb69194f` (`rolled-back`). Production cuối cùng là v2 (`sha256:17f3738fc8cf61ff`).
- **Thay đổi trong hotfix** (`diff` với v2): `params.temperature` tăng từ `0.1` lên `1.0`; model `logix-mini`, `max_tokens: 256` và tool `lookup_order` không đổi. Nội dung prompt được serialize lại trong YAML.
- **Nguyên nhân gốc** và chuỗi bằng chứng: temperature cao làm giảm độ chính xác của các trường phân loại. Score giảm từ **93.3%** ở v2 xuống **75.0%** ở v3; `category` 95% → 80%, `priority` 95% → 75%, `escalate` 90% → 70%. Trace v3 `T006`, ID `b62d102676016df4f87b134c5f40ac59`, dự đoán `escalate: true` cho ticket hoàn tiền; trace `T008`, ID `04af316b13a2fe2f68dc1b05a6968350`, cũng dự đoán `escalate: true` cho ticket giao sai địa chỉ. Cả hai trace có `field_accuracy: 0.67`; version candidate `cand-95f96518`, digest `sha256:95f96518a179b46a`. Gate hỏng ở `score_drop`: **0.1833 > 0.02**; các check JSON (1.0000), tool error (0.0000), latency ratio (1.0104) và cost ratio (1.0000) đều đạt.
- **Nếu policy chỉ có ngưỡng tuyệt đối**, lỗi này có bị bắt không? Không với các ngưỡng tuyệt đối hiện có: JSON hợp lệ 100% đạt ngưỡng 95%, tool error 0% đạt ngưỡng 5%. Policy không đặt ngưỡng score tuyệt đối; nhờ so với baseline, gate mới bắt được score giảm 18.33 điểm phần trăm.
- **Override:** dùng `emergency-promotion-v1`, reason: “Hotfix được yêu cầu khẩn cấp; ghi nhận regression trước khi rollback”, ticket `INC-26001`. Override cần giới hạn theo allowlist, bắt buộc reason/ticket, có người phê duyệt độc lập và theo dõi thời hạn để rollback ngay khi có regression.
- **Rollback:** chạy `python src/run.py rollback --to-version 2 --reason "Hotfix gây regression; khôi phục production về v2" --ticket INC-26001`. Audit ghi rollback lúc 22:30:39; khoảng 9 giây sau override. Rollback chỉ dời nhãn production trong registry về version/digest v2 đã đăng ký, không cần build và deploy lại code.
- **Phòng ngừa:** giữ gate so sánh score với baseline; review mọi thay đổi temperature/prompt; yêu cầu CI và eval đủ mẫu trước promote; override chỉ dùng khi khẩn cấp, có phê duyệt/ticket và kế hoạch rollback.
- Link PR có check `eval-gate` đỏ: https://github.com/cuakicuc4444/K5-Track2-DAY26-NguyenNgocVinh-2A202603877-LLMOps-AgentOps-Release-Observability/pull/2

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary: test bạn tự viết kiểm tra điều gì; vì sao hash ổn định theo session_id vẫn chưa đủ:
- B2 — Drift: PSI, mức cảnh báo, metric production trên dữ liệu cao điểm thay đổi thế nào, ngưỡng cảnh báo đề xuất:

## 8. Khó khăn và cách xử lý

- Lỗi đã gặp (log đã che key), nguyên nhân, cách xử lý:

## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus):
- Điều bạn học được nhiều nhất:

## 10. Tài liệu tham khảo

- Tài liệu đã dùng:
- Công cụ AI đã dùng, dùng cho phần nào:
