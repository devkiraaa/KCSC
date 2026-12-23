---
title: Osint Noel

---

# Osint Noel

## Challenge
> [𝐎𝐒𝐈𝐍𝐓 𝐍𝐎𝐄𝐋]
🔔🔔Trời chiều nhật nguyệt sắp chuyển giao, linh khí đất trời dao động và chúng ta có Đề bài:
Bức thư cuối cùng gửi từ Hà Nội được người ta đồn rằng: “Là Kase à, kẻ đó thực sự không dễ xơi, hắn là đứa con của mưu mẹo" - Một nhân vật mới đã đánh cắp chiếc Chuông lâu đời Nhà thờ Lớn, có vẻ đó hẳn là một con chồn đầy tinh ranh và toan tính.
✉Trong bức thư là các dòng chữ đỏ máu cùng với vết lăn dài của whisky được đánh máy thô sơ, rỉ sét, kẹt cứng hàng phím giữa: 
"Kẻ nào muốn che giấu tung tích hoàn hảo nhất sẽ không chui xuống hầm tối, mà sẽ đứng giữa ngay đám đông. Muốn tìm ta, đừng là người, hãy là chính ta. 𝓦𝓱𝓮𝓻𝓮 𝓽𝓱𝓮 𝓽𝓻𝓾𝓽𝓱 𝓵𝔂𝓲𝓷𝓰, 𝓲𝓽’𝓼 𝓽𝓱𝓮 𝓹𝓵𝓪𝓬𝓮 𝔂𝓸𝓾 𝓬𝓪𝓷 𝓯𝓲𝓷𝓭 𝓲𝓽!! "
Tất cả đều chứa đựng trong một lá thư đầy u ám.
Bạn - Một thám tử tài ba dày dạn kinh nghiệm, được triệu tập để bóc trần chân tướng kẻ đứng sau bức thư.
Nhiệm vụ của bạn: Khai thác mọi manh mối công khai, lần theo từng dấu vết để tìm ra kẻ đã đánh cắp chiếc Chuông.

![chall](https://hackmd.io/_uploads/rktguqDZme.jpg)

Đọc qua đề thì em chưa hiểu lắm nhưng em thấy có cụm từ `𝓦𝓱𝓮𝓻𝓮 𝓽𝓱𝓮 𝓽𝓻𝓾𝓽𝓱 𝓵𝔂𝓲𝓷𝓰, 𝓲𝓽’𝓼 𝓽𝓱𝓮 𝓹𝓵𝓪𝓬𝓮 𝔂𝓸𝓾 𝓬𝓪𝓷 𝓯𝓲𝓷𝓭 𝓲𝓽!!` rất nổi bật nên em sẽ tập trung khai thác vào cụm này. Kết hợp với hình ảnh em có trong kính lúp có từ `@kurovn06` giống như định dạng tên username của một số trang mạng xã hội nên em dò tìm như Insta, Tiktok, ... thì đều không có.
Sau đó em có nhờ gợi ý của AI thì có một hướng là bám sát vào các từ như `truth` và `lie`.
![image](https://hackmd.io/_uploads/S1luc9DbXg.png)
Dựa vào hướng này em tìm kiếm với từ khóa `truth website` thì được các kết quả trả về như Truth Social, TruthBrowser,...
![image](https://hackmd.io/_uploads/By14jcP-mg.png)
Truy cập vào trang web và tìm kiếm `@kurovn06` để tìm kiếm thông tin.
![image](https://hackmd.io/_uploads/BkPtX2wZmg.png)
Tại đây có tất cả 6 bài viết trong đó có bài viết gần nhất em dịch tựa nội dung là tăng quà ở đây nhưng không thấy gì. Nhìn kĩ thấy dấu `:` và phía sau không có gì nên em đoán là kí tự đã bị ẩn. Khúc này là khúc em khá chật vật bởi phải nghĩ mãi em mới có thể nghĩ ra được nó bị ẩn. Ban đầu em chỉ nghĩ là một đoạn fake hint để đánh lừa người chơi và phải mãi sau cùng mới quay lại hướng này để khai thác. Để lấy được đoạn kí tự bị ẩn mình nhờ AI viết một đoạn script để có thể hiện thị các kí tự bị ẩn. Nhấm F12 -> Console
![image](https://hackmd.io/_uploads/rksIU2wWXx.png)
Thu được đoạn kí tự bị ẩn là `['U+E0001', 'U+E005F', 'U+E0034', 'U+E005F', 'U+E006D', 'U+E0033', 'U+E0072', 'U+E0072', 'U+E0079', 'U+E005F', 'U+E0063', 'U+E0068', 'U+E0072', 'U+E0031', 'U+E0073', 'U+E0074', 'U+E006D', 'U+E0034', 'U+E0073', 'U+E005F', 'U+E0034', 'U+E006E', 'U+E0064', 'U+E007F']`. Sau khi giải mã mình được part1 của flag là `_4_m3rry_chr1stm4s_4nd`
Các bài viết còn lại em không khai thác được gì thêm. Sau đó em có mở avt để kiểm tra xem có gì không.
![d70d34502b4cb5e9](https://hackmd.io/_uploads/Sy7f4pwZQl.png)
Thoạt nhìn qua thì có vẻ không có gì nhưng nhìn kỹ góc trái bên dưới có dòng chữ màu đen là `@kasesocute` cũng có vẻ giống như tên username. Vì vậy em tiến hành kiểm tra trên một số mạng xã hội như Instagram, Tiktok, Youtube, Discord, ...
![image](https://hackmd.io/_uploads/rJquBpD-Xg.png)
Kiểm tra trên Insta thì mình thấy có mỗi tài khoản như vậy nên mở str nên xem thì nhận được part2 của flag là `_On_1ts_w4y_t0_y0u}`.
Kiểm tra kỹ về những folower của tài khoản này cũng không phát hiện ra gì bất thường. Tại phần avt cũng không có gì phần bio thì em có copy và tìm kiếm thì cũng tồn tại user này trên một số nền tảng khác nhưng không có thông tin gì nên em bỏ qua.
Sau đó em thử với Youtube tại em thấy những chall Osint trước đây hay có dữ kiện trong ytb.Ở đây em phát hiện có tài khoản này. Tiến hành kiểm tra tài khoản này.
![image](https://hackmd.io/_uploads/BksQPTDW7g.png)
Thì em nhận thấy kênh này có phần miêu tả là `PRvsRasM`, có 1 video và 1 kênh cộng đồng. Mở kênh cộng động lên thì em thấy part3 của flag là `KCSC{0ur_l0v3ly`
![image](https://hackmd.io/_uploads/BJslY6v-Xe.png)
Quay trở lại kiểm tra video được up thì mình nhận thấy một đoạn miêu tả của video.
![image](https://hackmd.io/_uploads/BJHUYpv-Ql.png)
Em thấy ngay được part4 của flag là `_Ka5e_w1she5_y0u`. Thêm vào đọc được phần miêu tả kia thì mình nghĩ ngay đến việc giải mã `w7epr7qqy` sang tọa độ và từ tọa độ đó tìm đoạn note do một anh bạn người Nga để lại. Mình sử dụng công cụ geohash để giải mã sang tọa độ.
![image](https://hackmd.io/_uploads/S1kSaJd-Xe.png)
Tọa độ của nó là `20.980947017669678, 105.7962155342102` lúc này mình truy cập vào Google Map, Yandex để tìm kiếm các các đánh giá của vị trí đó và các địa chỉ xung quanh nhưng đều không được. Sau đó mình sử dụng công cụ OpenStreetMap thì ra thấy được đoạn ghi chú để lại.
![image](https://hackmd.io/_uploads/HkLXAJd-Xe.png)
Mình có part5 của flag là `4_h4ppy_n3w_y34r_`.
Đối với phần miêu tả của kênh nó là đoạn kí tự lạ mình có thử qua các mã hóa cơ bản để giải nhưng không thu được gì. Lúc này e, nghĩ đến `pastebin ID`. Cái này trước em có đọc qua ở đâu nhưng không có nhớ nên phải nhớ AI thì mới ra được tên của nó là `pastebin ID`.![image](https://hackmd.io/_uploads/SyQleg_b7g.png)
Truy cập nó thông qua url là `https://pastebin.com/PRsvRasM` thì cần phải có mật khẩu để mở khóa và em thử các pass quen thuộc như `KCSC` thì được.
![image](https://hackmd.io/_uploads/SJlOlx_bQx.png)
Part6 là `_th3_b3st_g1ft_1s`
Kết hợp lại em có flag là `KCSC{0ur_l0v3ly_Ka5e_w1she5_y0u_4_m3rry_chr1stm4s_4nd_4_h4ppy_n3w_y34r_th3_b3st_g1ft_1s_On_its_way_to_you}
`

