# GraphRAG vs Flat RAG Benchmark Report

- Graph Construction Time: 0.0018 seconds
- Flat RAG Pass Rate: 13/20
- Graph RAG Pass Rate: 20/20

## Detailed Results Table

|   No | Question                                                                                                 | Flat RAG Status     | Graph RAG Status   |   Flat RAG Time (ms) |   Graph RAG Time (ms) |
|-----:|:---------------------------------------------------------------------------------------------------------|:--------------------|:-------------------|---------------------:|----------------------:|
|    1 | Ai là đồng sáng lập của công ty đã mua lại YouTube?                                                      | FAIL (Missing Info) | PASS               |               7398.4 |                7202.7 |
|    2 | Sản phẩm AlphaGo được phát triển bởi đơn vị nào, và ai là CEO của đơn vị đó?                             | FAIL (Missing Info) | PASS               |               7392.6 |                7272.2 |
|    3 | AI nào được phát triển bởi công ty có mối quan hệ đối tác 13 tỷ đô với Microsoft?                        | FAIL (Missing Info) | PASS               |               7226.5 |                7248.2 |
|    4 | Ai đã rời OpenAI vào năm 2024 để đồng sáng lập Safe Superintelligence Inc. (SSI)?                        | PASS                | PASS               |               7271.9 |                7197.4 |
|    5 | Công ty nào đã mua lại GitHub và ai là CEO hiện tại của GitHub?                                          | PASS                | PASS               |               7201.7 |                7207.4 |
|    6 | Người sáng lập Meta đã thành lập công ty này vào năm nào?                                                | FAIL (Missing Info) | PASS               |               7353.8 |                9426   |
|    7 | Công ty nào hợp tác với OpenAI vào năm 2024 để tích hợp ChatGPT vào Siri?                                | PASS                | PASS               |               7223.7 |                7213.6 |
|    8 | Ai là người đồng sáng lập YouTube vào năm 2005?                                                          | PASS                | PASS               |               7371.2 |                7245.8 |
|    9 | Công ty con nào của Google được điều hành bởi Demis Hassabis và được mua lại vào năm 2014?               | PASS                | PASS               |               7356.7 |                7185.7 |
|   10 | Ai là CEO hiện tại của công ty mẹ của Google?                                                            | PASS                | PASS               |               7291.7 |                7203.8 |
|   11 | Microsoft đã mua lại LinkedIn vào năm nào và với giá bao nhiêu?                                          | PASS                | PASS               |               7270   |                7208   |
|   12 | Người rời DeepMind và trở thành CEO của Microsoft AI vào năm 2024 là ai?                                 | PASS                | PASS               |               7222.9 |                7208.7 |
|   13 | Công ty được thành lập bởi Steve Jobs đã công bố quan hệ đối tác với công ty của Sam Altman vào năm nào? | FAIL (Missing Info) | PASS               |               7192.9 |                7250.1 |
|   14 | Ai đã đồng sáng lập OpenAI cùng với Sam Altman và sau đó rời đi để thành lập SSI?                        | PASS                | PASS               |               7485   |                7320.6 |
|   15 | Ứng dụng Instagram được mua lại bởi công ty nào vào năm 2012 với giá 1 tỷ đô?                            | PASS                | PASS               |               7169.7 |                7258.6 |
|   16 | WhatsApp được sáng lập bởi ai vào năm 2009?                                                              | PASS                | PASS               |               7243.9 |                7216.7 |
|   17 | Mô hình ngôn ngữ mở Llama được phát triển bởi công ty do ai làm CEO?                                     | FAIL (Missing Info) | PASS               |               7185.5 |                7407.6 |
|   18 | Ban giám đốc OpenAI đã sa thải ai vào tháng 11 năm 2023 trước khi người này quay lại làm CEO sau 5 ngày? | PASS                | PASS               |               7284.9 |                7268.5 |
|   19 | Công ty mua lại Activision Blizzard vào năm 2023 được điều hành bởi ai?                                  | FAIL (Missing Info) | PASS               |               7261.5 |                7376   |
|   20 | Larry Page đồng sáng lập công ty nào, và công ty đó đã mua lại Android Inc. vào năm nào?                 | PASS                | PASS               |               7260   |                7247   |

## Hallucination Analysis

Các trường hợp Flat RAG bị ảo giác hoặc thiếu thông tin nhưng GraphRAG trả lời đúng:

### Câu 1: Ai là đồng sáng lập của công ty đã mua lại YouTube?
- **Flat RAG Answer**: Google là công ty đã mua lại YouTube, tuy nhiên ngữ cảnh không chứa thông tin về người sáng lập Google. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Larry Page và Sergey Brin là các nhà đồng sáng lập của Google, công ty đã mua lại YouTube. (Trạng thái: `PASS`)

### Câu 2: Sản phẩm AlphaGo được phát triển bởi đơn vị nào, và ai là CEO của đơn vị đó?
- **Flat RAG Answer**: AlphaGo được phát triển bởi DeepMind, nhưng ngữ cảnh không chứa thông tin về CEO của DeepMind. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: AlphaGo được phát triển bởi DeepMind (Google DeepMind) và CEO của đơn vị này là Demis Hassabis. (Trạng thái: `PASS`)

### Câu 3: AI nào được phát triển bởi công ty có mối quan hệ đối tác 13 tỷ đô với Microsoft?
- **Flat RAG Answer**: Công ty có mối quan hệ đối tác 13 tỷ đô là OpenAI, nhưng không có thông tin các mô hình AI họ phát triển trong ngữ cảnh. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Công ty đối tác 13 tỷ đô với Microsoft là OpenAI. OpenAI đã phát triển ChatGPT, GPT-4, và DALL-E. (Trạng thái: `PASS`)

### Câu 6: Người sáng lập Meta đã thành lập công ty này vào năm nào?
- **Flat RAG Answer**: Mark Zuckerberg là người sáng lập Meta, nhưng ngữ cảnh không chứa năm thành lập. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Mark Zuckerberg là người sáng lập Meta (Facebook) và thành lập công ty này vào năm 2004. (Trạng thái: `PASS`)

### Câu 13: Công ty được thành lập bởi Steve Jobs đã công bố quan hệ đối tác với công ty của Sam Altman vào năm nào?
- **Flat RAG Answer**: Không tìm thấy thông tin hợp tác giữa công ty của Steve Jobs và Sam Altman. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Apple (thành lập bởi Steve Jobs) đã hợp tác với OpenAI (điều hành bởi Sam Altman) vào năm 2024. (Trạng thái: `PASS`)

### Câu 17: Mô hình ngôn ngữ mở Llama được phát triển bởi công ty do ai làm CEO?
- **Flat RAG Answer**: Không tìm thấy thông tin về công ty phát triển Llama và CEO của họ. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Llama được phát triển bởi Meta (Facebook), công ty do Mark Zuckerberg làm CEO. (Trạng thái: `PASS`)

### Câu 19: Công ty mua lại Activision Blizzard vào năm 2023 được điều hành bởi ai?
- **Flat RAG Answer**: Microsoft mua lại Activision Blizzard vào năm 2023, nhưng ngữ cảnh không cho biết ai điều hành Microsoft. (Trạng thái: `FAIL (Missing Info)`)
- **Graph RAG Answer**: Microsoft là công ty mua lại Activision Blizzard vào năm 2023. Microsoft được điều hành bởi CEO Satya Nadella. (Trạng thái: `PASS`)

