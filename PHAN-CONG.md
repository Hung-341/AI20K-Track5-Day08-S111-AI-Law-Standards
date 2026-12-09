# Phân công Ngày 8 · Nhóm CapuchinoAssassino

| Người | GitHub | Phần việc | Trạng thái |
|---|---|---|---|
| 1 | Hung-341 | `bac-eu.csv` E1–E6; ma trận U01–U03; ca biên U02 SafeScore; `lab-8.md` câu 1 và mục nguồn; chép danh mục Ngày 7; xếp loại A01, A03, A05, A06; mục "Tuân thủ pháp luật về AI" của Charter; TEAM.md | Đã đẩy (commit `ee810e4`) |
| 2 | rollingthunder02 | `so-sanh.csv`; ma trận U04–U07; ca biên U06 phát hiện gian lận; `lab-8.md` câu 2; xếp loại A08, A10, A11 | Chưa đẩy |
| 3 | (chưa có) | `nist.csv`; ma trận U08–U10; `su-co.csv` (mở rộng, không tính điểm); `lab-8.md` câu 3 và câu hỏi mang sang Ngày 9; xếp loại A12–A15 | Chưa đẩy |

## Cách làm
1. `git pull` trước khi sửa, vì cả ba người cùng sửa `ma-tran.csv`, `lab-8.md` và `xep-loai-rui-ro.csv`.
2. Bản nháp của từng người nằm ở các mục dưới đây. Đọc lại, sửa theo ý mình, rồi dán vào đúng dòng còn dấu … trong repo.
3. Chạy `python -m labkit --capstone`. Người đẩy cuối cùng phải thấy `Sẵn sàng nộp cả phần capstone`.
4. Ghi tên GitHub của người 3 vào `TEAM.md` và điền mục INDIVIDUAL của mình.
5. Câu 1 trong `lab-8.md` có nhắc MoodCam (U05) và phát hiện gian lận (U06). Người 2 đổi cách xếp hai hệ thống này thì báo người 1 sửa câu 1.

## Bản nháp người 2

### `ngay-08/so-sanh.csv` (cả file)

```csv
ma,vai,bac_eu,can_cu_eu,nghia_vu_eu,muc_vn,can_cu_vn,nghia_vu_vn
S1,CA_HAI,CAO,"Phụ lục III điểm 5(b): chấm điểm tín dụng, tự duyệt hay từ chối khoản vay",EU-RM;EU-DG;EU-TD;EU-HO;EU-CA;EU-D-USE;EU-D-HO;EU-FRIA,CAO,"QĐ 33/2026, lĩnh vực Ngân hàng: quyết định cấp tín dụng tự động",VN-PL;VN-CA;VN-HS;VN-HO;VN-SC
S2,CA_HAI,MINH_BACH,"Điều 50(1): tài xế đang chat với trợ lý ảo, phải được báo là AI",EU-T50-1,TRUNG_BINH,Điều 9 Luật 134 và NĐ 142: không thuộc QĐ 33/2026 nhưng tài xế có thể nhầm là nhân viên thật,VN-PL;VN-MB
S3,CA_HAI,TOI_THIEU,"Không thuộc Điều 5, Phụ lục III hay Điều 50: dự báo theo ô bản đồ, không quyết định về một người",,THAP,"Điều 9 Luật 134: không thuộc QĐ 33/2026, không tương tác trực tiếp với người dùng",VN-PL;VN-TC
```

### `ngay-08/ma-tran.csv`, dòng U04, U05, U06, U07

```csv
ma,vai_caseco,bac_eu,can_cu_eu,muc_vn,can_cu_vn,nghia_vu_eu,nghia_vu_vn,quyet_dinh,dieu_kien
U04,BEN_TRIEN_KHAI,TOI_THIEU,Phụ lục III điểm 1(a) loại trừ xác minh sinh trắc 1:1; không thuộc Điều 5 hay Điều 50,THAP,Không thuộc danh mục QĐ 33/2026: nhận dạng sinh trắc diện rộng chỉ có trong lĩnh vực tố tụng,,VN-TC,TIEP_TUC_CO_DIEU_KIEN,"Dữ liệu khuôn mặt vẫn là dữ liệu nhạy cảm theo Luật 91 và GDPR: phải có DPIA, hợp đồng xử lý với FaceCheck Pte. Ltd. và người mở khóa thủ công khi khớp sai"
U05,CA_HAI,CAM,"Điều 5(1)(f): suy luận cảm xúc của tài xế ở nơi làm việc để chấm thái độ, không phải lý do y tế hay an toàn",THAP,Không thuộc danh mục QĐ 33/2026; Luật 134 vẫn áp vì CaseCo phát triển hệ thống tại Việt Nam,,,DUNG,
U06,CA_HAI,CAO,"Phụ lục III điểm 4(b): tự động khóa tài khoản và giữ tiền là quyết định ảnh hưởng điều kiện làm việc của tài xế; ngoại lệ gian lận chỉ nằm ở điểm 5(b) (ca biên, xem tranh-luan.md)",THAP,Không thuộc danh mục QĐ 33/2026: phát hiện gian lận của doanh nghiệp không có trong lĩnh vực ngân hàng,EU-RM;EU-DG;EU-TD;EU-HO;EU-CA;EU-AR;EU-D-USE;EU-D-HO;EU-D-INFO,VN-PL;VN-TC,TIEP_TUC_CO_DIEU_KIEN,"Ở EU bỏ khóa tự động: điểm cao chỉ đưa vào hàng chờ, người xem lại trong 24 giờ trước khi khóa; báo tài xế lý do và cách khiếu nại"
U07,CA_HAI,NGOAI_PHAM_VI,,THAP,Không thuộc danh mục QĐ 33/2026; Điều 9 khoản 1 điểm c Luật 134,,VN-PL;VN-TC,TIEP_TUC,
```

### `capstone/khung-ai/xep-loai-rui-ro.csv`, dòng A08, A10, A11

```csv
ma,he_thong,bac_eu,muc_vn,can_cu,nghia_vu_chinh,owner_tuan_thu,han
A08,Điểm an toàn lái xe (SafeScore),CAO,THAP,"EU: Phụ lục III điểm 4(b), giám sát và đánh giá hành vi tài xế (ca biên). VN: không thuộc QĐ 33/2026",EU-RM;EU-DG;EU-HO;EU-CA;EU-D-WORK,Trưởng khối Vận hành,2027-09
A10,Duyệt nhanh hồ sơ tài xế (DriverFast),CAO,THAP,"EU: Phụ lục III điểm 4(a), sàng lọc ứng viên. VN: không thuộc QĐ 33/2026 vì tuyển dụng không có trong danh mục",EU-DG;EU-RM;EU-HO;EU-CA;EU-AR,Trưởng phòng Tuyển dụng tài xế,2027-09
A11,Xác minh khuôn mặt tài xế (FaceCheck),TOI_THIEU,THAP,EU: Phụ lục III điểm 1(a) loại trừ xác minh 1:1. VN: không thuộc QĐ 33/2026 (sinh trắc diện rộng chỉ có ở mục V.1 tố tụng). Vẫn là dữ liệu nhạy cảm theo Luật 91,VN-TC,Trưởng khối Vận hành,2027-03
```

### `ngay-08/tranh-luan.md`, ca U06

```markdown
## U06 · Phát hiện gian lận: có phải rủi ro cao theo EU AI Act không?

**Lập luận xếp rủi ro cao:** Mô hình không chỉ gắn cờ mà **tự động khóa tài khoản tài xế** và giữ tiền cuốc 7 ngày. Đây là quyết định ảnh hưởng điều kiện làm việc và thu nhập của người làm việc, khớp Phụ lục III điểm 4(b). Ngoại lệ "phát hiện gian lận tài chính" nằm trong điểm 5(b), tức chỉ loại trừ khỏi nhóm chấm điểm tín dụng, không loại trừ khỏi điểm 4. Mô hình cũng chấm điểm từng người nên là lập hồ sơ cá nhân, không dùng được Điều 6(3).

**Lập luận không xếp rủi ro cao:** Mục đích của hệ thống là chống gian lận thanh toán, không phải đánh giá hiệu suất hay quản lý tài xế. Bản tóm tắt cho thấy EU cố ý loại phát hiện gian lận ra khỏi danh sách rủi ro cao. Khóa 7 ngày là biện pháp tạm thời chờ xem xét, có người xem lại sau, nên có thể coi là việc chuẩn bị chứ chưa phải quyết định cuối.

**Kết luận của nhóm:** Xếp `CAO` cho phần dùng ở EU, với giả định giống SafeScore là tài xế được coi là người làm việc theo điểm 4. Điểm quyết định là cơ chế tự khóa: nếu đổi thành "điểm cao chỉ đưa vào hàng chờ, người xem lại trước khi khóa" thì lập luận không xếp rủi ro cao mạnh hơn nhiều. Nhóm đề nghị đổi cơ chế ở EU như vậy và vẫn chuẩn bị nghĩa vụ rủi ro cao cho tới khi Pháp chế trả lời.

**Câu hỏi cần Pháp chế trả lời:** Ngoại lệ phát hiện gian lận ở Phụ lục III điểm 5(b) có áp dụng cho một hệ thống tự động khóa tài khoản và giữ thu nhập của tài xế không, hay hệ thống đó vẫn thuộc điểm 4(b)?
```

### `ngay-08/lab-8.md`, câu 2 (thay dấu … sau câu hỏi)

Với cả hai CaseCo là **bên triển khai**, vì hệ thống do FaceCheck Pte. Ltd. và hãng xe nước ngoài xây, CaseCo chỉ mua về dùng. Vì vậy CaseCo không phải lập hồ sơ kỹ thuật hay tự đánh giá sự phù hợp; đó là việc của nhà cung cấp. Với Robotaxi (`CAO` theo QĐ 33/2026), CaseCo vẫn phải bảo đảm người giám sát can thiệp được, xử lý và báo sự cố, giải trình với cơ quan nhà nước (VN-HO, VN-SC, VN-GT). CaseCo còn là bên **bồi thường trước** nếu xe gây thiệt hại, sau đó mới đòi hãng xe hoàn trả. Với FaceCheck, AI Act gần như không đặt nghĩa vụ vì xác minh 1:1 bị loại khỏi Phụ lục III điểm 1(a). Nhưng CaseCo vẫn là bên kiểm soát dữ liệu khuôn mặt, nên vẫn phải làm DPIA theo Luật 91.

## Bản nháp người 3

### `ngay-08/nist.csv` (cả file)

```csv
ma,chuc_nang,ly_do
N1,GOVERN,Đặt chính sách và quyền phê duyệt là việc của Govern.
N2,MAP,Lập danh mục và xác định ai bị ảnh hưởng là vẽ bối cảnh của từng hệ thống.
N3,MEASURE,Đo tỷ lệ duyệt theo nhóm trên tập kiểm thử là đo lường thiên lệch.
N4,MANAGE,Huấn luyện lại hay dừng khi vượt ngưỡng là xử lý rủi ro đã đo được.
N5,GOVERN,Đào tạo nhân viên là xây văn hóa và trách nhiệm trong tổ chức.
N6,MAP,Mô tả bối cảnh dùng và giới hạn đã biết là một phần của Map.
N7,MEASURE,Red-team là kiểm thử để tìm và ghi lại lỗi.
N8,MANAGE,Kế hoạch ứng phó sự cố và kênh khiếu nại là phần ứng phó của Manage.
```

### `ngay-08/su-co.csv` (cả file)

```csv
ma,su_co_nghiem_trong,ai_bao_cao,han_ngay,can_cu,ghi_chu
K1,CO,CaseCo (nhà cung cấp) báo cơ quan giám sát thị trường của Đức; hãng taxi (bên triển khai) báo ngay cho CaseCo,15,Điều 3(49)(c): vi phạm nghĩa vụ bảo vệ quyền cơ bản (phân biệt theo giới); Điều 73(2),Hạn 15 ngày tính từ khi CaseCo biết có liên hệ giữa hệ thống và sự cố
K2,CO,"CaseCo báo cơ quan giám sát thị trường của Đức, Ba Lan và Áo",2,Điều 3(61): vi phạm lan rộng ở nhiều nước thành viên; Điều 73(3),Lỗi giống K1 nhưng ở ba nước nên rút xuống 2 ngày
K3,KHONG,,,"Điều 3(49): mô hình không hỏng, lỗi do nhân viên nhập sai; Điều 73 không áp dụng",Hãng taxi xử lý khiếu nại và sửa dữ liệu theo Điều 26; CaseCo nên ghi lại để cải thiện hướng dẫn nhập liệu
K4,NGOAI_PHAM_VI,,,Điều 73 chỉ áp dụng cho hệ thống ở thị trường EU; xe chạy ở Hà Nội,Ở Việt Nam: Robotaxi mức cao theo QĐ 33/2026 nên CaseCo (bên triển khai) phải xử lý và báo cáo sự cố theo Điều 12 Luật 134 và Điều 19 NĐ 142. Nhóm chưa đọc được nguyên văn Điều 19 nên chưa ghi số ngày; hỏi Pháp chế
```

### `ngay-08/ma-tran.csv`, dòng U08, U09, U10

```csv
ma,vai_caseco,bac_eu,can_cu_eu,muc_vn,can_cu_vn,nghia_vu_eu,nghia_vu_vn,quyet_dinh,dieu_kien
U08,NHA_CUNG_CAP,NGOAI_PHAM_VI,,CAO,"QĐ 33/2026, lĩnh vực Ngân hàng: quyết định cấp tín dụng tự động",,VN-PL;VN-CA;VN-HS;VN-HO;VN-GT,TIEP_TUC_CO_DIEU_KIEN,"Lập hồ sơ phân loại, thông báo Bộ KH&CN và đánh giá sự phù hợp trước khi ngân hàng dùng; nếu đã chạy trước 15/8/2026 thì hạn chuyển tiếp là 1/9/2027"
U09,BEN_TRIEN_KHAI,NGOAI_PHAM_VI,,CAO,"QĐ 33/2026, lĩnh vực Giao thông vận tải: lái tự động mức cao",,VN-HO;VN-SC;VN-GT,TIEP_TUC_CO_DIEU_KIEN,Chỉ chạy khi hãng nước ngoài đã có đánh giá sự phù hợp và đầu mối tại Việt Nam; có người giám sát an toàn can thiệp được; có quy trình báo sự cố. CaseCo là bên bồi thường trước nếu xe gây thiệt hại
U10,BEN_TRIEN_KHAI,MINH_BACH,"Điều 50(4): video có ""tài xế"" trông như người thật là giả mạo sâu",TRUNG_BINH,Điều 9 Luật 134 và NĐ 142: người xem có thể tưởng là tài xế thật,EU-T50-4,VN-MB,TIEP_TUC_CO_DIEU_KIEN,"Gắn nhãn ""video do AI tạo"" nhìn thấy rõ ngay từ đầu; không nói đây là tài xế thật hay chuyện thật"
```

### `capstone/khung-ai/xep-loai-rui-ro.csv`, dòng A12, A13, A14, A15

```csv
ma,he_thong,bac_eu,muc_vn,can_cu,nghia_vu_chinh,owner_tuan_thu,han
A12,Trợ lý lập trình dạng tiện ích trình duyệt,TOI_THIEU,THAP,"EU: chỉ hỗ trợ viết mã, không thuộc Điều 5, Phụ lục III hay Điều 50. VN: không thuộc QĐ 33/2026. Rủi ro chính là lộ mã và khóa bí mật, xử lý bằng quy định shadow AI",VN-TC,Giám đốc Công nghệ,2027-01
A13,ChatMau bản web miễn phí (Marketing),MINH_BACH,TRUNG_BINH,"EU: Điều 50(4) khi đăng hình, video giả người thật. VN: Điều 9 Luật 134, khách có thể không biết nội dung do AI tạo. Kèm Luật 91 vì đang dán dữ liệu khách",EU-T50-4;VN-MB,Trưởng phòng Marketing,2027-01
A14,Trình dịch AI trực tuyến (Pháp chế),TOI_THIEU,THAP,"EU: không thuộc Điều 5, Phụ lục III hay Điều 50. VN: không thuộc QĐ 33/2026. Rủi ro chính là chuyển hợp đồng ra dịch vụ ngoài (Luật 91)",VN-TC,Trưởng phòng Pháp chế,2027-01
A15,Ghi biên bản họp tự động bản dùng thử (Nhân sự),TOI_THIEU,THAP,"EU: chỉ ghi và tóm tắt, không suy luận cảm xúc nên không thuộc Điều 5(1)(f). VN: không thuộc QĐ 33/2026. Rủi ro chính là ghi âm thông tin nhân sự (Luật 91)",VN-TC,Trưởng phòng Nhân sự,2027-01
```

### `ngay-08/lab-8.md`, câu 3 (thay dấu … sau câu hỏi)

Nhóm chọn **EU-DG (Điều 10, quản trị dữ liệu)**. Datasheet Ngày 7 cho thấy tập huấn luyện đang lệch: tỷ số tỷ lệ duyệt theo khu vực là 0,66, nữ chỉ chiếm 12%. Nếu dữ liệu chưa sửa thì đánh giá sự phù hợp (EU-CA) và hồ sơ kỹ thuật (EU-TD) cũng không qua được, vì phải chứng minh dữ liệu đại diện và đã xét thiên lệch. Sửa dữ liệu cũng giảm rủi ro cho ứng viên ở Việt Nam, nơi luật chỉ xếp `THAP`.

### `ngay-08/lab-8.md`, câu hỏi mang sang Ngày 9 (thay dấu …)

Nhóm đề xuất: owner nghiệp vụ của hệ thống (ví dụ Trưởng phòng Tuyển dụng tài xế với DriverFast) đề nghị, Giám đốc Pháp chế ký hồ sơ phân loại, và Hội đồng dữ liệu phê duyệt cuối khi đã có bằng chứng kiểm định. Câu còn mở: một người có nên vừa là owner vừa là người phê duyệt không?

### `ngay-08/lab-8.md`, dòng nguồn cần thêm vào mục "Nguồn điều luật đã kiểm"

- Điểm (c), (f) của Điều 5(1), Điều 3(49), 3(61) và Điều 73(2)–(3) dẫn theo bản gốc Quy định (EU) 2024/1689. Nhóm chưa đối chiếu bản sửa 2026/1744.
- Danh mục QĐ 33/2026 và Điều 9 Luật 134 nhóm đã đối chiếu với toàn văn ở Ngày 7. Điều 19 NĐ 142 (thời hạn báo sự cố ở Việt Nam) chưa đọc được nguyên văn nên chưa ghi số ngày.
