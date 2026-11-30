# Báo cáo nhóm · Mổ xẻ một sự cố

Chấm theo [`Rubric.md`](Rubric.md).

- **Nhóm:** NguyenHongThang
- **Thành viên:** 01 thành viên
- **Ca được giao:** London Whale

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo

- **Kết luận:** Trong quý I/2012, mô hình VaR mới được đưa vào sử dụng khi các action plan khắc phục, trong đó có tự động hóa nguồn dữ liệu, chưa hoàn tất; dữ liệu nhập thủ công tạo ra kết quả rủi ro không đáng tin cậy trong lúc danh mục tiếp tục tăng rủi ro.
- **Con số đáng chú ý nhất:** Báo cáo Thượng viện ghi nhận khoản lỗ ít nhất 6,2 tỷ USD trong năm 2012; lỗi vận hành mô hình chỉ được phát hiện vào khoảng tháng 4–5/2012, tùy mốc phát hiện được chọn.
- **Đề nghị:** Chức danh Chief Investment Officer phải giữ quyền phê duyệt go-live và chặn việc sử dụng mô hình cho đến khi action plan, feed dữ liệu tự động và kiểm tra chất lượng được xác nhận hoàn tất; các ngưỡng và bằng chứng cụ thể sẽ thiết kế ở CP3.

## Dòng thời gian

Khoảng thời gian từ mốc đưa mô hình vào vận hành (27/01/2012) đến khi lỗi vận hành được phát hiện (tháng 4–5/2012) là khoảng 2–3 tháng; báo cáo gốc không cho một ngày phát hiện duy nhất.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, ngày, trang) |
|---|---|---|---|
| 27/01/2012 | **Mốc bắt đầu phạm vi phân tích:** mô hình VaR mới có hiệu lực; cùng dữ liệu cho VaR 66 triệu USD thay vì 132 triệu USD theo mô hình cũ. | CIO VaR model developer; bộ phận rủi ro CIO | Báo cáo Thượng viện 15/03/2013, tr. 183 |
| 30/01–01/02/2012 | Mô hình được phê duyệt trong khi các vấn đề vận hành và action plan, gồm nâng cấp hạ tầng để tự động hóa, chưa hoàn tất. | Model Review Group; CIO Chief Market Risk Officer | Báo cáo Thượng viện 15/03/2013, tr. 182, 186 |
| Quý I/2012 | SCP vi phạm các giới hạn rủi ro chính; báo cáo nêu các tín hiệu này không dẫn đến việc giảm vị thế tương ứng. | CIO risk management; CIO Risk Committee | Báo cáo Thượng viện 15/03/2013, tr. 15–16, 161–163 |
| Tháng 4–5/2012 | Nhập dữ liệu thủ công vào nhiều bảng tính tạo ra kết quả VaR sai; lỗi chưa được phát hiện cho đến khoảng thời gian này. | Người vận hành mô hình VaR; CIO risk management | Báo cáo Thượng viện 15/03/2013, tr. 186 |
| 06/04/2012 | Tin báo chí đưa danh mục ra công chúng; đây là mốc phát hiện bên ngoài. | Báo chí; OCC và lãnh đạo ngân hàng biết qua tin công khai | Báo cáo Thượng viện 15/03/2013, tr. 14–15 |
| 10/04/2012 | SCP ghi nhận khoản lỗ nội bộ 415 triệu USD trong ngày. | CIO và lãnh đạo ngân hàng | Báo cáo Thượng viện 15/03/2013, tr. 134 |
| 10/05/2012 | Ngân hàng công bố SCP đã lỗ khoảng 2 tỷ USD và rủi ro cao hơn mô tả trước đó. | Bank Controller; lãnh đạo ngân hàng | Báo cáo Thượng viện 15/03/2013, tr. 13 |
| Tháng 5/2012 | Mô hình VaR mới bị thu hồi và thay bằng mô hình trước đó. | Lãnh đạo và bộ phận rủi ro ngân hàng | Báo cáo Thượng viện 15/03/2013, tr. 187 |

**Nguồn chính:** Báo cáo JPMorgan Chase Whale Trades: A Case History of Derivatives Risks and Abuses, 15/03/2013; hồ sơ tóm tắt tại docs/ho-so-ca/london-whale.md.

## Phần A · Phiếu mổ xẻ (15 phút)

| # | Câu hỏi | Bài video | Trả lời |
| --- | --- | --- | --- |
| 1 | Tóm tắt sự cố trong một câu |  | JPMorgan đưa mô hình đo rủi ro vào sử dụng khi chưa đáp ứng điều kiện phê duyệt, dẫn đến đánh giá thấp rủi ro trong sự cố London Whale gây thiệt hại ít nhất 6,2 tỷ USD năm 2012. |
| 2 | Lỗi gì tồn tại? | 3 | Nhập tay, lỗi công thức (bằng chứng: D3, D4, D5) |
| 3 | Ai đã thấy, khi nào? Trỏ tới chi tiết trong hồ sơ | 3 | Điều kiện đã được nhận diện (bằng chứng: D2, D3) |
| 4 | Quyết định nào đã không được ra? | 3 | Người chịu trách nhiệm phê duyệt rủi ro mô hình lẽ ra phải quyết định không cho phép đưa mô hình mới vào vận hành cho đến khi cơ sở dữ liệu nạp tự động được hoàn thành, kiểm thử và xác nhận đáp ứng đầy đủ điều kiện phê duyệt. (bằng chứng: D2, D3, D4, D5) — chuỗi đứt ở bước 3 |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó: owner, steward, custodian hay consumer? | 2 | Owner: Giám đốc quản trị rủi ro mô hình — Owner chịu trách nhiệm giải trình về việc mô hình có đáp ứng các điều kiện phê duyệt trước khi đưa vào sử dụng hay không. Người này phải có thẩm quyền từ chối triển khai mô hình khi điều kiện chưa hoàn thành. Steward giám sát chất lượng dữ liệu, Custodian thực hiện giải pháp kỹ thuật, nhưng không được tự quyết định bỏ qua điều kiện phê duyệt. |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | 4 | Kiểu 2 · Chính sách không ai thực thi — Số điều kiện phê duyệt mô hình chưa hoàn thành tại thời điểm triển khai lớn hơn 0; trạng thái cơ sở dữ liệu nạp tự động chưa hoàn thành; dữ liệu đầu vào vẫn phải nhập thủ công và chưa có bằng chứng xác nhận tính đúng đắn của công thức tính toán. |
| 7 | Xếp thiệt hại vào 3 loại: trực tiếp, làm lại, cơ hội bị lỡ. Số nào là ước đoán thì ghi khoảng và giả định | 3 | Thua lỗ trong vụ London Whale — Thiệt hại trực tiếp: Ít nhất 6,2 tỷ USD (D1); Điều tra, truy lỗi và đối soát dữ liệu mô hình — Chi phí làm lại: 80–160 giờ công (Giả định 4 chuyên gia làm việc 20–40 giờ/người, không phải số liệu thực tế); Cơ hội đầu tư bị mất — Cơ hội bị lỡ: Chưa xác định (Hồ sơ không có số liệu định lượng) |

Chuỗi ba bước: B1 Lỗi tồn tại: Có — Nhập tay, lỗi công thức (bằng chứng: D3, D4, D5); B2 Có người thấy lỗi: Có — Điều kiện đã được nhận diện (bằng chứng: D2, D3); B3 Một quyết định chính thức được ra: Không — Thiếu quyết định chặn triển khai khi chưa đủ điều kiện (bằng chứng: D2, D3)

## Phần B · Ba thẻ kiểm soát (15 phút)

Mỗi thẻ phải đạt đủ bốn tiêu chí của bài 5: ngưỡng rõ, đúng một người ký, tự động hóa được, để lại bằng chứng.

### Thẻ 1

| Mục | Gợi ý | Nội dung |
| --- | --- | --- |
| Tên kiểm soát | Một dòng | Kiểm soát phòng ngừa |
| Đặt ở đâu | Bước của vòng đời dữ liệu, hoặc điểm kiểm soát AI | Dùng dữ liệu |
| Ngưỡng hoặc điều kiện | Cụ thể, kiểm tra được | 100% điều kiện phê duyệt phải được hoàn thành và có bằng chứng nghiệm thu. Số điều kiện chưa hoàn thành phải bằng 0. |
| Người ký | Đúng một người, ghi chức danh | Giám đốc quản trị rủi ro mô hình |
| Tự động thế nào | Chạy trong hệ thống, không bằng cuộc họp | Hệ thống kiểm tra trạng thái toàn bộ điều kiện trong hồ sơ phê duyệt trước khi cho phép kích hoạt mô hình. Nếu còn bất kỳ điều kiện nào chưa hoàn thành hoặc chưa được ký xác nhận, hệ thống tự động chặn triển khai. |
| Bằng chứng để lại | Log, bản ghi phê duyệt, phiếu | Checklist phê duyệt, mã phiên bản mô hình, kết quả kiểm thử, chữ ký điện tử của người có thẩm quyền, thời điểm phê duyệt và log chặn triển khai. |
| Đáng làm không | So chi phí × số lần chạy với xác suất × thiệt hại; ghi giả định | Vế chi phí 11.200 USD < vế rủi ro 620.000 USD: đáng làm. Giả định: Chi phí xây dựng 10.000 USD, kiểm tra 12 lần triển khai mỗi năm với chi phí 100 USD/lần. Xác suất sự cố giả định là 1%/năm; thiệt hại trong kịch bản phân tích bằng 1% khoản lỗ lịch sử tại D1, tương đương 62 triệu USD. Đây là giả định minh họa. |

### Thẻ 2

| Mục | Gợi ý | Nội dung |
| --- | --- | --- |
| Tên kiểm soát | Một dòng | Kiểm soát chất lượng và nguồn gốc dữ liệu đầu vào |
| Đặt ở đâu | Bước của vòng đời dữ liệu, hoặc điểm kiểm soát AI | Điểm hai hệ thống trao đổi số liệu |
| Ngưỡng hoặc điều kiện | Cụ thể, kiểm tra được | 100% dữ liệu đầu vào bắt buộc phải được nạp từ nguồn tự động đã phê duyệt; không có trường bắt buộc bị thiếu, lỗi công thức hoặc bản ghi nhập tay chưa được phép. |
| Người ký | Đúng một người, ghi chức danh | Giám đốc phụ trách dữ liệu rủi ro |
| Tự động thế nào | Chạy trong hệ thống, không bằng cuộc họp | Trước mỗi lần tính toán rủi ro, hệ thống tự kiểm tra nguồn dữ liệu, số lượng bản ghi, trường bị thiếu, tính hợp lệ và kết quả đối soát với nguồn gốc. Nếu kiểm tra thất bại, hệ thống chặn sử dụng kết quả tính toán và tự động tạo ticket xử lý. |
| Bằng chứng để lại | Log, bản ghi phê duyệt, phiếu | Log ETL, báo cáo kiểm tra chất lượng dữ liệu, phiên bản công thức tính, kết quả đối soát, danh sách bản ghi bị từ chối và ticket xử lý. |
| Đáng làm không | So chi phí × số lần chạy với xác suất × thiệt hại; ghi giả định | Vế chi phí 85.000 USD < vế rủi ro 620.000 USD: đáng làm. Giả định: Chi phí xây dựng hệ thống kiểm tra dữ liệu tự động là 60.000 USD, vận hành 250 ngày giao dịch/năm, chi phí 100 USD/ngày. Xác suất và thiệt hại sử dụng cùng kịch bản giả định của thẻ 1. |

### Thẻ 3

| Mục | Gợi ý | Nội dung |
| --- | --- | --- |
| Tên kiểm soát | Một dòng | Kiểm soát sai lệch kết quả đo rủi ro |
| Đặt ở đâu | Bước của vòng đời dữ liệu, hoặc điểm kiểm soát AI | Dùng dữ liệu |
| Ngưỡng hoặc điều kiện | Cụ thể, kiểm tra được | Nếu kết quả đo rủi ro của mô hình mới thấp hơn kết quả tham chiếu độc lập trên 10% khi sử dụng cùng danh mục và dữ liệu đầu vào, phải chặn việc sử dụng kết quả mới cho các quyết định chính thức cho đến khi sai lệch được giải trình và phê duyệt. |
| Người ký | Đúng một người, ghi chức danh | Giám đốc quản trị rủi ro thị trường |
| Tự động thế nào | Chạy trong hệ thống, không bằng cuộc họp | Hệ thống chạy mô hình mới song song với mô hình tham chiếu hằng ngày, tính mức sai lệch và kiểm tra ngưỡng. Khi vượt ngưỡng, tự động tạo cảnh báo, tạm khóa việc sử dụng kết quả mới và chuyển sự việc đến người có thẩm quyền. |
| Bằng chứng để lại | Log, bản ghi phê duyệt, phiếu | Kết quả hai mô hình, dữ liệu đầu vào, tỷ lệ sai lệch, log cảnh báo, ticket điều tra và hồ sơ phê duyệt xử lý sai lệch. |
| Đáng làm không | So chi phí × số lần chạy với xác suất × thiệt hại; ghi giả định | Vế chi phí 80.000 USD < vế rủi ro 620.000 USD: đáng làm. Giả định: Chi phí xây dựng kiểm soát là 30.000 USD, vận hành 250 ngày giao dịch/năm với chi phí 200 USD/ngày. Ngưỡng sai lệch 10% là ngưỡng đề xuất minh họa, cần được kiểm định và phê duyệt trước khi áp dụng thực tế. Xác suất và thiệt hại sử dụng cùng kịch bản giả định của thẻ 1. |

## Đề xuất của nhóm

Trong ba phương án, tôi ưu tiên kiểm soát thứ nhất. Chi phí năm đầu ước tính là 11.200 USD theo giả định của bài tập, thấp nhất trong ba phương án và giải quyết trực tiếp khoảng trống quản trị: Đây là kiểm soát có chi phí thấp nhất trong ba phương án và tác động trực tiếp vào khoảng trống governance của sự cố: mô hình được triển khai khi điều kiện phê duyệt chưa hoàn thành; Kiểm soát biến chính sách phê duyệt thành một cổng kỹ thuật bắt buộc, có người chịu trách nhiệm và bằng chứng kiểm tra.

Bài học rút ra là một chính sách phê duyệt chỉ có giá trị thực tế khi có người chịu trách nhiệm, điều kiện được kiểm tra, cơ chế thực thi và bằng chứng có thể truy xuất.
