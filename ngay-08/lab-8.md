# Lab 8: ghi chép của nhóm

**Nhóm:** CapuchinoAssassino   **Thành viên có mặt:** Hung-341, thehoangnguyen0202, Hường

## Ba câu hỏi
1. Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó?
   MoodCam (U05) lệch nhiều nhất: EU xếp `CAM` theo Điều 5(1)(f), còn Việt Nam chỉ là `THAP` vì các hành vi cấm ở Điều 7 Luật 134 (theo bản tóm tắt) không có suy luận cảm xúc ở nơi làm việc, và QĐ 33/2026 cũng không có mục nào như vậy. Ba hệ thống còn lại trong mục "Hai luật xếp rất khác nhau" là DriverFast, SafeScore và phát hiện gian lận: EU `CAO`, Việt Nam `THAP`. Lý do là hai luật xếp theo hai cách khác nhau. Phụ lục III của EU liệt kê **việc làm và quản lý người lao động**, còn danh mục QĐ 33/2026 chỉ có 6 lĩnh vực và không có tuyển dụng hay quản lý lao động. Chiều ngược lại cũng có: PayLater và Robotaxi là `CAO` ở Việt Nam (ngân hàng, giao thông) nhưng `NGOAI_PHAM_VI` ở EU vì chỉ chạy ở Việt Nam.
2. CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào?
   Với cả hai CaseCo là **bên triển khai**, vì hệ thống do FaceCheck Pte. Ltd. và hãng xe nước ngoài xây, CaseCo chỉ mua về dùng. Vì vậy CaseCo không phải lập hồ sơ kỹ thuật hay tự đánh giá sự phù hợp; đó là việc của nhà cung cấp. Với Robotaxi (`CAO` theo QĐ 33/2026), CaseCo vẫn phải bảo đảm người giám sát can thiệp được, xử lý và báo sự cố, giải trình với cơ quan nhà nước (VN-HO, VN-SC, VN-GT). CaseCo còn là bên **bồi thường trước** nếu xe gây thiệt hại, sau đó mới đòi hãng xe hoàn trả. Với FaceCheck, AI Act gần như không đặt nghĩa vụ vì xác minh 1:1 bị loại khỏi Phụ lục III điểm 1(a). Nhưng CaseCo vẫn là bên kiểm soát dữ liệu khuôn mặt, nên vẫn phải làm DPIA theo Luật 91.
3. Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao?
   Nhóm chọn **EU-DG (Điều 10, quản trị dữ liệu)**. Datasheet Ngày 7 cho thấy tập huấn luyện đang lệch: tỷ số tỷ lệ duyệt theo khu vực là 0,66, nữ chỉ chiếm 12%. Nếu dữ liệu chưa sửa thì đánh giá sự phù hợp (EU-CA) và hồ sơ kỹ thuật (EU-TD) cũng không qua được, vì phải chứng minh dữ liệu đại diện và đã xét thiên lệch. Sửa dữ liệu cũng giảm rủi ro cho ứng viên ở Việt Nam, nơi luật chỉ xếp `THAP`.

## Câu hỏi nhóm mang sang Ngày 9
- Ai trong CaseCo nên được quyền phê duyệt đưa một hệ thống rủi ro cao vào sử dụng?
  Nhóm đề xuất: owner nghiệp vụ của hệ thống (ví dụ Trưởng phòng Tuyển dụng tài xế với DriverFast) đề nghị, Giám đốc Pháp chế ký hồ sơ phân loại, và Hội đồng dữ liệu phê duyệt cuối khi đã có bằng chứng kiểm định. Câu còn mở: một người có nên vừa là owner vừa là người phê duyệt không?

## Nguồn điều luật đã kiểm
- Bậc, mức, mã nghĩa vụ và mốc thời gian lấy từ `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/luat-ai-vn-tom-tat.md` và `du-lieu/nghia-vu.csv`.
- Điểm (c), (f) của Điều 5(1), Điều 3(49), 3(61) và Điều 73(2)–(3) dẫn theo bản gốc Quy định (EU) 2024/1689. Nhóm chưa đối chiếu bản sửa 2026/1744.
- Danh mục QĐ 33/2026 và Điều 9 Luật 134 nhóm đã đối chiếu với toàn văn ở Ngày 7. Điều 19 NĐ 142 (thời hạn báo sự cố ở Việt Nam) chưa đọc được nguyên văn nên chưa ghi số ngày.
