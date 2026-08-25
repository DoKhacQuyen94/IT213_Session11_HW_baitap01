# Phân tích kỹ thuật: Cơ chế Drop Span & Cấu hình Non-blocking

Trong một hệ thống xử lý giao dịch tài chính yêu cầu hiệu năng cao như **RikkeiPay Assistant**, việc tích hợp giám sát phân tán (Distributed Tracing) là rất quan trọng để theo dõi hành trình của từng giao dịch. Tuy nhiên, hệ thống giám sát cũng có thể trở thành điểm nghẽn cổ chai (bottleneck) hoặc thậm chí làm sập ứng dụng chính nếu không được cấu hình đúng.

## Tại sao bắt buộc phải sử dụng cơ chế Non-blocking?

Hệ thống Spring Boot xử lý các request giao dịch ngân hàng thông qua các thread từ thread pool (thường là Tomcat với giới hạn khoảng 200 threads).
Khi chúng ta thực hiện tracing, ứng dụng cần gửi dữ liệu (Spans) tới hệ thống lưu trữ (Langfuse/OpenTelemetry Collector). Nếu quá trình gửi này được thực hiện **đồng bộ (blocking)**:
1. **Tăng độ trễ giao dịch**: Mỗi request thanh toán phải chờ đợi việc gửi telemetry data qua mạng hoàn tất trước khi phản hồi về cho khách hàng.
2. **Cạn kiệt Thread Pool (Thread Exhaustion)**: Nếu Langfuse Server bị chậm, bị sập, hoặc mạng bị nghẽn (network partition), các thread xử lý giao dịch sẽ bị treo (blocked) chờ phản hồi từ Langfuse. Hậu quả là toàn bộ 200 threads có thể bị treo, làm hệ thống RikkeiPay không thể tiếp nhận thêm bất kỳ giao dịch mới nào, dẫn đến "chết đứng" (System Outage).

Để bảo vệ luồng giao dịch ngân hàng, chúng ta bắt buộc phải cấu hình exporter theo cơ chế **bất đồng bộ (non-blocking)** thông qua Batch Span Processor. Luồng giao dịch chính chỉ đơn giản là đẩy Span vào một hàng đợi (Queue) trong bộ nhớ và tiếp tục xử lý nghiệp vụ ngay lập tức. Một luồng nền (background thread) sẽ chịu trách nhiệm lấy các Spans từ hàng đợi này, đóng gói thành các Batch và gửi đi định kỳ.

## Cơ chế Drop Span khi hàng đợi bị đầy

Batch Span Processor sử dụng một hàng đợi giới hạn trong bộ nhớ (được cấu hình qua `max-queue-size`, ví dụ: 2048). Cơ chế này hoạt động như một hệ thống giảm xóc (buffer).

### Điều gì xảy ra khi hệ thống giám sát gặp sự cố?
Nếu Langfuse bị sập hoặc quá tải không thể nhận kịp dữ liệu, luồng nền (background thread) sẽ bị tắc nghẽn hoặc phải chờ timeout (được định nghĩa bởi `export-timeout`, ví dụ: 30s).
Trong lúc đó, hệ thống RikkeiPay vẫn tiếp tục nhận hàng nghìn giao dịch và đẩy các Span mới vào hàng đợi. Rất nhanh chóng, hàng đợi chứa 2048 Spans sẽ bị đầy.

### Cơ chế Drop Span (Phòng thủ chủ động)
Khi hàng đợi đã đạt mức tối đa (`max-queue-size`), nếu luồng giao dịch chính cố gắng đẩy thêm một Span mới vào, Span đó sẽ **bị vứt bỏ (Drop)**.
- **Ưu điểm**: Luồng giao dịch chính sẽ không bị block vì phải chờ có chỗ trống trong hàng đợi. Giao dịch tài chính vẫn được hoàn thành thành công và cực kỳ nhanh chóng.
- **Sự đánh đổi (Trade-off)**: Chúng ta chấp nhận mất mát một phần dữ liệu giám sát (telemetry data) trong khoảng thời gian Langfuse gặp sự cố, để đổi lấy việc đảm bảo **tính khả dụng (Availability)** và **hiệu năng (Performance)** của hệ thống thanh toán cốt lõi. Trong các hệ thống tài chính, sự ổn định của luồng thanh toán luôn được đặt lên hàng đầu.

### Phân tích các thông số cấu hình Batch Processor an toàn:
*   `max-queue-size` (Kích thước hàng đợi): Giới hạn bộ nhớ sử dụng. Đặt quá nhỏ sẽ dẫn đến drop data thường xuyên ngay cả khi tải hơi tăng đột biến. Đặt quá lớn có thể gây lỗi hết bộ nhớ (Out Of Memory) cho ứng dụng Spring Boot.
*   `schedule-delay` (Thời gian trễ batching): Thời gian chờ giữa 2 lần gửi (VD: 5000ms). Giúp gom nhiều Spans vào một batch để tiết kiệm số lần gọi mạng, nhưng nếu để quá lâu có thể làm đầy queue nhanh hơn.
*   `max-export-batch-size` (Kích thước batch): Số lượng Span tối đa gửi trong 1 lần. Phải luôn nhỏ hơn hoặc bằng `max-queue-size`.
*   `export-timeout` (Thời gian chờ phản hồi): Cắt đứt kết nối nếu Langfuse không phản hồi sau một khoảng thời gian (VD: 30000ms), giúp giải phóng background thread để thử lại hoặc drop batch đó đi.
