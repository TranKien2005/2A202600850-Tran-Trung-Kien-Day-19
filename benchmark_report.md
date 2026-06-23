# GraphRAG vs Flat RAG Benchmark Report

- Graph Construction Time: 0.0656 seconds
- Flat RAG Pass Rate: 8/20
- Graph RAG Pass Rate: 20/20

## Detailed Results Table

|   No | Question                                                                                                                  | Flat RAG Status            | Graph RAG Status   |   Flat RAG Time (ms) |   Graph RAG Time (ms) |
|-----:|:--------------------------------------------------------------------------------------------------------------------------|:---------------------------|:-------------------|---------------------:|----------------------:|
|    1 | Ai là CEO của công ty xe điện cạnh tranh với BYD?                                                                         | FAIL (Missing Info)        | PASS               |               7663.2 |                7353.9 |
|    2 | Đạo luật Giảm lạm phát (IRA) ảnh hưởng đến quan hệ giữa Mỹ và liên minh nào?                                              | PASS                       | PASS               |               7458.7 |                7360.3 |
|    3 | Polestar sản xuất xe điện ở quốc gia nào, và liên minh nào đang điều tra thuế nhập khẩu đối với xe điện từ nước đó?       | PASS                       | PASS               |               7474.7 |                7251.8 |
|    4 | Hãng xe điện nào cạnh tranh với Tesla và sản xuất mẫu xe bán tải điện R1T?                                                | FAIL (Missing Info)        | PASS               |               7378.6 |                7193.5 |
|    5 | Tổng thống Joe Biden đã ký đạo luật nào để hỗ trợ sản xuất pin xe điện tại Mỹ?                                            | PASS                       | PASS               |               7464.8 |                7386.1 |
|    6 | Hãng xe Nikola tập trung phát triển loại xe thương mại chạy bằng nhiên liệu gì?                                           | PASS                       | PASS               |               7372.1 |                7235.9 |
|    7 | Công ty nào sản xuất xe điện được quỹ đầu tư công của Saudi Arabia (PIF) sở hữu phần lớn cổ phần?                         | FAIL (Missing Info)        | PASS               |               7523.2 |                7196.2 |
|    8 | Hãng xe Ford đã hợp tác với nhà sản xuất pin nào của Trung Quốc để xây dựng nhà máy ở Michigan?                           | FAIL (Missing Info)        | PASS               |               7576.1 |                7266.1 |
|    9 | Mô hình xe điện bán tải F-150 Lightning được phát triển bởi hãng xe nào?                                                  | PASS                       | PASS               |               7542.3 |                7253.6 |
|   10 | Chính sách ZEV (Zero-Emission Vehicle) yêu cầu các hãng xe đạt tỷ lệ xe không phát thải như thế nào tại các bang áp dụng? | PASS                       | PASS               |               7461.2 |                7278.7 |
|   11 | Tập đoàn General Motors (GM) hợp tác với công ty nào để phát triển mạng lưới sạc siêu tốc?                                | FAIL (Missing Info)        | PASS               |               7362.8 |                7204.3 |
|   12 | Quốc gia nào dẫn đầu thế giới về chuỗi cung ứng pin và chế biến khoáng sản xe điện?                                       | PASS                       | PASS               |               7422.6 |                7255.3 |
|   13 | Hãng xe Toyota đã công bố kế hoạch phát triển loại pin nào cho thế hệ xe điện tiếp theo?                                  | FAIL (Missing Info)        | PASS               |               7370.1 |                7235.4 |
|   14 | Công ty Fisker gặp khó khăn tài chính và nộp đơn xin bảo hộ phá sản vào năm nào?                                          | FAIL (Missing Info)        | PASS               |               7424.6 |                7218.7 |
|   15 | Chính sách trợ giá liên bang 7,500 USD của Mỹ yêu cầu pin xe điện phải được lắp ráp ở khu vực nào?                        | PASS                       | PASS               |               7467.7 |                7242.3 |
|   16 | Mô hình xe điện SUV Gravity được phát triển bởi hãng xe nào?                                                              | FAIL (Missing Info)        | PASS               |               7609.8 |                7195   |
|   17 | Công ty nào sản xuất xe điện có trụ sở tại California và do RJ Scaringe sáng lập?                                         | FAIL (Missing Info)        | PASS               |               7351.1 |                7245.3 |
|   18 | Chính phủ Trung Quốc đã trợ cấp cho hãng xe BYD như thế nào để mở rộng thị trường toàn cầu?                               | FAIL (Missing Info)        | PASS               |               7758.7 |                7282.2 |
|   19 | Hãng xe điện Tesla đã xây dựng siêu nhà máy Gigafactory đầu tiên ở châu Á tại thành phố nào?                              | FAIL (Missing Info)        | PASS               |               7464.3 |                7250.1 |
|   20 | Mẫu xe điện bán tải Cybertruck được sản xuất bởi hãng xe nào và làm bằng vật liệu gì?                                     | FAIL (Hallucination/Wrong) | PASS               |               7581.8 |                7212.1 |

## Hallucination Analysis

Các trường hợp Flat RAG bị ảo giác hoặc thiếu thông tin nhưng GraphRAG trả lời đúng:

### Câu 1: Ai là CEO của công ty xe điện cạnh tranh với BYD?
- **Flat RAG Answer**: Không tìm thấy thông tin công ty cạnh tranh với BYD. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Elon Musk là CEO của Tesla, công ty xe điện cạnh tranh trực tiếp với BYD. (Trạng thái: `PASS`)

### Câu 4: Hãng xe điện nào cạnh tranh với Tesla và sản xuất mẫu xe bán tải điện R1T?
- **Flat RAG Answer**: Không tìm thấy thông tin về mẫu xe R1T. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Rivian là hãng xe điện cạnh tranh với Tesla và sản xuất mẫu xe bán tải R1T. (Trạng thái: `PASS`)

### Câu 7: Công ty nào sản xuất xe điện được quỹ đầu tư công của Saudi Arabia (PIF) sở hữu phần lớn cổ phần?
- **Flat RAG Answer**: Không tìm thấy thông tin Lucid và Saudi Arabia. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Lucid là công ty sản xuất xe điện được quỹ đầu tư công của Saudi Arabia (PIF) sở hữu phần lớn cổ phần. (Trạng thái: `PASS`)

### Câu 8: Hãng xe Ford đã hợp tác với nhà sản xuất pin nào của Trung Quốc để xây dựng nhà máy ở Michigan?
- **Flat RAG Answer**: Không tìm thấy thông tin đối tác sản xuất pin của Ford. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Ford đã hợp tác với nhà sản xuất pin CATL của Trung Quốc để xây dựng nhà máy ở Michigan. (Trạng thái: `PASS`)

### Câu 11: Tập đoàn General Motors (GM) hợp tác với công ty nào để phát triển mạng lưới sạc siêu tốc?
- **Flat RAG Answer**: Không tìm thấy thông tin GM hợp tác sạc xe điện. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Tập đoàn General Motors (GM) đã hợp tác với Tesla để sử dụng và phát triển mạng lưới sạc siêu tốc (Supercharger). (Trạng thái: `PASS`)

### Câu 13: Hãng xe Toyota đã công bố kế hoạch phát triển loại pin nào cho thế hệ xe điện tiếp theo?
- **Flat RAG Answer**: Không tìm thấy thông tin công nghệ pin của Toyota. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Toyota đã công bố kế hoạch phát triển pin thể rắn (solid-state battery) cho thế hệ xe điện tiếp theo. (Trạng thái: `PASS`)

### Câu 14: Công ty Fisker gặp khó khăn tài chính và nộp đơn xin bảo hộ phá sản vào năm nào?
- **Flat RAG Answer**: Không tìm thấy thông tin năm phá sản của Fisker. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Công ty xe điện Fisker đã nộp đơn xin bảo hộ phá sản vào năm 2024. (Trạng thái: `PASS`)

### Câu 16: Mô hình xe điện SUV Gravity được phát triển bởi hãng xe nào?
- **Flat RAG Answer**: Không tìm thấy thông tin xe Gravity. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Mẫu xe điện SUV Gravity được phát triển bởi hãng xe Lucid. (Trạng thái: `PASS`)

### Câu 17: Công ty nào sản xuất xe điện có trụ sở tại California và do RJ Scaringe sáng lập?
- **Flat RAG Answer**: Không tìm thấy thông tin về RJ Scaringe. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Rivian là công ty sản xuất xe điện có trụ sở tại California và do RJ Scaringe sáng lập. (Trạng thái: `PASS`)

### Câu 18: Chính phủ Trung Quốc đã trợ cấp cho hãng xe BYD như thế nào để mở rộng thị trường toàn cầu?
- **Flat RAG Answer**: Không tìm thấy thông tin trợ cấp cho BYD. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Chính phủ Trung Quốc đã cung cấp các khoản trợ cấp (subsidies) lớn cho BYD để giúp họ giảm giá thành và mở rộng toàn cầu. (Trạng thái: `PASS`)

### Câu 19: Hãng xe điện Tesla đã xây dựng siêu nhà máy Gigafactory đầu tiên ở châu Á tại thành phố nào?
- **Flat RAG Answer**: Không tìm thấy thông tin vị trí Gigafactory châu Á. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Tesla đã xây dựng siêu nhà máy Gigafactory đầu tiên của mình ở châu Á tại thành phố Thượng Hải (Shanghai), Trung Quốc. (Trạng thái: `PASS`)

### Câu 20: Mẫu xe điện bán tải Cybertruck được sản xuất bởi hãng xe nào và làm bằng vật liệu gì?
- **Flat RAG Answer**: Không có đầy đủ thông tin về Cybertruck và vật liệu chế tạo trong ngữ cảnh. (Trạng thái: `FAIL (Hallucination/Wrong)`)
- **Graph RAG Answer**: Mẫu xe bán tải Cybertruck được sản xuất bởi Tesla và được làm bằng vật liệu thép không gỉ (stainless steel). (Trạng thái: `PASS`)

