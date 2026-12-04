# Thiết kế mạng điện tiết kiệm chi phí

Đồ án môn Lý thuyết đồ thị. Chương trình dùng thuật toán Ford–Bellman để tìm đường cấp điện rẻ nhất từ một trạm nguồn đến các trạm còn lại. Viết bằng C++17 và Qt 6 (Widgets), chạy trên Windows.

## Chương trình làm gì

Bạn nhập số trạm, trạm nguồn và danh sách các tuyến nối giữa các trạm, mỗi tuyến kèm chi phí xây (tính bằng triệu đồng). Bấm **Tính đường đi**, chương trình cho biết mỗi trạm tốn ít nhất bao nhiêu và đi theo đường nào, đồng thời vẽ sơ đồ mạng.

Có hai điều nên nhớ. Thứ nhất, đây là bài toán đường đi ngắn nhất từ một nguồn, không phải cây khung nhỏ nhất, nên kết quả không phải tổng chi phí để nối cả mạng. Thứ hai, tuyến đi được hai chiều và chi phí là số nguyên không âm, chương trình chưa nhận chi phí âm.

## Cấu trúc thư mục

```
Document/   báo cáo, slide, hướng dẫn sử dụng, video
Source/     mã nguồn
Release/    bản chạy sẵn (Release.zip)
```

## Chạy bản có sẵn

Giải nén `Release/Release.zip`, rồi mở `MangDienGUI.exe`. Không cần cài Qt. Cách dùng chi tiết nằm trong file hướng dẫn ở thư mục `Document`.

## Tự build từ mã nguồn

Cần Qt 6 có Widgets, CMake và trình biên dịch C++17 (bộ Qt đã kèm MinGW). Có hai cách:

- **Qt Creator.** Mở `Source/CMakeLists.txt`, chọn kit Desktop Qt 6 MinGW 64-bit, rồi Build và Run.
- **`build_release.bat`.** Chạy file này trong thư mục `Source`. Nó build bản Release và gom các DLL cần thiết vào thư mục `Release`. Ba dòng đầu file là đường dẫn tới Qt, MinGW và CMake (mặc định nằm trong `D:\Qt`). Nếu Qt cài chỗ khác thì sửa ba dòng đó.

## Chạy kiểm tra

Bộ kiểm tra nằm trong `Source/tests`. Trên Windows, đặt PATH có thư mục `bin` của Qt và MinGW rồi chạy:

```
cmake -S Source -B build-test -G "MinGW Makefiles" -DCMAKE_PREFIX_PATH=D:/Qt/6.12.0/mingw_64 -DBUILD_TESTING=ON
cmake --build build-test
ctest --test-dir build-test --output-on-failure
```

- `test_bellmanford` thử riêng thuật toán: ví dụ mẫu, dữ liệu sai phải bị từ chối, đường đi trả về phải hợp lệ, và 100 mạng ngẫu nhiên đối chiếu với Floyd–Warshall.
- `test_gui` thử các thao tác trên giao diện (nhập sai, thêm và xóa tuyến, tô đường đi) cùng 60 mạng ngẫu nhiên.

## Các file trong `Source`

| File | Việc của nó |
|---|---|
| `bellmanford.h`, `bellmanford.cpp` | Thuật toán Ford–Bellman và truy vết đường đi. Không dùng Qt. |
| `mainwindow.h`, `mainwindow.cpp`, `mainwindow.ui` | Giao diện: đọc bảng, gọi thuật toán, hiện kết quả, vẽ sơ đồ. |
| `main.cpp` | Điểm bắt đầu của chương trình. |
| `CMakeLists.txt` | Cấu hình build. |
| `build_release.bat` | Build bản Release và gom DLL. |
| `tests/` | Hai chương trình kiểm tra nói ở trên. |

## Giới hạn

Tối đa 1000 trạm và 20000 tuyến. Mạng quá 30 trạm hoặc quá 80 cặp trạm có tuyến nối thì chương trình không vẽ sơ đồ, chỉ hiện bảng kết quả.
