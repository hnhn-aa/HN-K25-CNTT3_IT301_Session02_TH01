Phân tích và thiết kế: đơn giao trong ngày GHTK
1. Input / Output
Chức năng	Dữ liệu nhập (kiểu)	Kết quả in ra khi hợp lệ	Thông báo trong các bẫy
1			Chức năng (Number)  Trả về danh sách các đơn    Lựa chọn không hợp lệ.
                                hàng, tổng số đơn và tổng   Vui lòng nhập từ 1 đến 5
                                tiền thu hộ
2			Chức năng (Number), Đã thêm đơn <mã>. Hiện có   Mã trống, mã đã tồn tại
            Mã đơn (String),    <n> đơn                     người nhận trống, quận
            Tên (String),                                   trống, tiền thu hộ không 
            Quận (String),                                  phải số nguyên âm
            Tiền (Number)
3			Chức năng (Number)  Hiển thị đầy đủ thông tin   Không tìm thấy mã đơn,
            Mã đơn (String)     về đơn hàng với mã đơn      kèm số lần so sánh mã
                                đã nhập vào
4			Chức năng (Number)  in Quận <tên> có <k> đơn.   Tên quận không hợp lệ, 
            Quận (String)                                   Vui lòng nhập lại
Menu		Chức năng (Number)	Hiển thị thông tin theo     Lựa chọn không hợp lệ,
                                chức năng                   Vui lòng nhập lại
2. Luồng chương trình
    + Chức năng 1: 
        - Bước 1: Nhập số chọn chức năng
        - Bước 2: Duyệt qua mảng bằng vòng lặp
        - Bước 3: Tính tổng số đơn và tổng số tiền thu hộ
        - Bước 4: In thông tin theo định dạng 
    + Chức năng 2: 
        - Bước 1: Nhập số chọn chức năng 
        - Bước 2: Nhập mã đơn, nhập tên người nhận, tên quận, số tiền thu hộ
        - Bước 3: Kiểm tra thông tin hợp lệ hay không
        - Bước 4: Thêm thông tin vào mảng theo đúng thứ tự
        - Bước 5: Thông báo hoàn tất việc thêm mới
    + Chức năng 3:
        - Bước 1: Nhập số chọn chức năng
        - Bước 2: Nhập mã đơn
        - Bước 3: Kiểm tra mã đơn xem có trong danh sách hay không
        - Bước 4: Hiển thị thông tin theo định dạng nếu tìm thấy và hiển thị không tìm thấy nếu như không có mã trong danh sách
    + Chức năng 4: 
        - Bước 1: Nhập số chọn chức năng
        - Bước 2: Nhập tên quận cần tìm kiếm
        - Bước 3: Tìm toàn bộ đơn thuộc quận vừa nhập
        - Bước 4: Hiển thị thông tin theo định dạng nếu tìm thấy và không tìm thấy đơn nào nếu không tìm thấy
    + Chức năng 5:
        - Bước 1: Nhập số chọn chức năng
        - Bước 2: Kết thúc chương trình
3. Số lần so sánh của tra cứu
Trường hợp	    5 đơn mẫu	    n đơn
Mã ở đầu		1 lần           1 lần
Mã ở cuối		5 lần           n lần
Mã không có		5 lần           n lần
4. Big-O
Chức năng	    Big-O thời gian	    Lý do
1               O(n)                Mỗi lần hiển thị cần duyệt qua toàn bộ mảng để hiển thị
2               O(n)                Mỗi lần thêm cần kiểm tra xem đã có mã đơn đó hay chưa
                                    để thêm dữ liệu mới vào
3               O(n)                Mỗi lần tra cứu cần duyệt qua toàn bộ mảng để kiểm tra
                                    xem có mã đó tồn tại trong mảng hay không
4               O(n)                Mỗi lần kiểm tra cần duyệt mảng từ đầu đến cuối rồi cộng
                                    dồn vào biến đếm sau đó hiển thị