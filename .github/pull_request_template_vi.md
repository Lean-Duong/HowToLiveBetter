## Tóm tắt nội dung thay đổi (Summary of Changes)

Bản dịch hoàn chỉnh sang tiếng Việt cho toàn bộ tài liệu và giao diện của cuốn sách **"How To Live Better" (Cẩm nang cuộc sống tối ưu chi phí hiệu quả)**.

### Chi tiết các phần đã hoàn thành:
1. **Toàn bộ 34 chương sách (`book/*.md`)**:
   - 641 mục hành động đều được dịch sang tiếng Việt chính xác, súc tích và mạch lạc.
   - Giữ nguyên cấu trúc định dạng chuẩn, các thẻ phân loại chi phí `<!-- 成本标签: ... -->`.
   - Giữ nguyên toàn bộ số liệu thống kê y học / dịch tễ (HR, RR, OR, 95% CI, p-value, cỡ mẫu RCT/Meta-analysis), căn cứ pháp lý và liên kết DOI/URL gốc.
2. **5 bài viết chuyên sâu (`docs/*.md`)**:
   - `docs/做平台要办哪些证.md` (Xây dựng website/nền tảng cần làm những giấy phép gì)
   - `docs/家庭应急装备清单.md` (Danh sách trang bị khẩn cấp và cứu sinh cho gia đình)
   - `docs/生物钟和夜班.md` (Đồng hồ sinh học và làm việc ca đêm)
   - `docs/结婚划不划算.md` (Phân tích hiệu quả kinh tế và rủi ro khi kết hôn)
   - `docs/遇到陌生人出事该不该停.md` (Gặp người lạ bị nạn có nên dừng lại cứu giúp)
3. **Giao diện tra cứu trực tuyến (`index.html`)**:
   - Việt hóa toàn bộ thanh tìm kiếm, bộ lọc theo chương, nhãn chi phí, độ tin cậy và cửa sổ tra cứu chéo.
   - Hỗ trợ parser tự động đọc song ngữ (Việt - Trung).
4. **README & Tài liệu hướng dẫn (`README.md`)**:
   - Việt hóa bảng mục lục, bảng chú giải 41 thuật ngữ y học/thống kê, hướng dẫn đọc và phân cấp bằng chứng A/B/C.
5. **AI Skill tra cứu (`skills/life-decision-guide/`)**:
   - Việt hóa định nghĩa và hướng dẫn cài đặt skill AI cho Claude Code, Codex và Antigravity.
6. **Bộ công cụ (`tools/`)**:
   - Cập nhật các script kiểm tra và đồng bộ (`tools/lib/book.mjs`, `tools/sync-stats.mjs`, `tools/check-plain.mjs`, `tools/check-refs.mjs`, `tools/og.html`) để xử lý trơn tru dữ liệu tiếng Việt.
