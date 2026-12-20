Ghi chú: bản sửa có dùng OpenCode hỗ trợ (mức AI-2).

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/report.js` dòng 26 (bản agent) | Sửa | Agent lọc `!t.owner` nên ghi cả việc đã xong vào Việc chưa giao; sửa thành `!t.done && !t.owner` | `node --test test/giang_vien.test.js`: test "không ghi việc đã xong" qua sau khi sửa; `npm test` 7/7 |
| `src/report.js` dòng 21 (bản agent) | Loại bỏ | Agent đổi `dm` sang ngày/tháng/năm, ngoài phạm vi và làm đổi mọi dòng cũ | `node src/app.js 2026-12-11`: dòng `- Cập nhật thư viện · 10/12` khớp `ban_luu.txt`, không còn `/2026` |
| `package.json` dòng 3 (bản agent) | Loại bỏ | Agent thu hẹp `npm test` vào `test/report.test.js`, ngoài phạm vi và bỏ test giảng viên, filters | `npm test`: trả lại `node --test`, chạy đủ 3 tệp test, 7/7 qua |
| `src/report.js` dòng 36-37 | Giữ | Thêm tiêu đề `Việc chưa giao:` và danh sách `free` ở cuối báo cáo chung đúng yêu cầu | `node --test test/giang_vien.test.js`: test "phần Việc chưa giao ở cuối" qua; `node src/app.js 2026-12-11` có hai dòng cuối đúng |
| `src/report.js` dòng 45-46 | Giữ | Tách `soon` và `none` để báo cáo riêng ghi `- Không có việc nào` khi phần trống | `node src/app.js 2026-12-11 Nam`: dòng cuối `- Không có việc nào` |
| `src/report.js` dòng 50-52 | Giữ | Hai phần Quá hạn và Sắp đến hạn của báo cáo riêng dùng chung `none` khi trống | `node --test test/giang_vien.test.js`: test báo cáo riêng của Nam qua; `node src/app.js 2026-12-11 Nam` không còn phần trống |
| `src/report.js` dòng 40, 53-55 | Giữ | Giữ dòng việc `line`, phần export và các dòng cũ khác; không sửa tệp test | `npm test` 7/7; `test/giang_vien.test.js`, `test/report.test.js`, `test/filters.test.js` giữ nguyên |

Số lượt gửi: 0
