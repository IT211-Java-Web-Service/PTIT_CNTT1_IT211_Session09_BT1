# Hạn chế của `System.out.println()` trong Production

* `System.out.println()` không hỗ trợ phân cấp mức độ log như `INFO`, `WARN`, `ERROR`, gây khó khăn trong việc lọc và truy vết lỗi khi hệ thống vận hành thực tế.

* Log chỉ được in trực tiếp ra console nên rất dễ bị mất khi ứng dụng restart hoặc container bị thay thế, không đảm bảo khả năng lưu vết để phục vụ điều tra và phân tích sự cố.

* Không hỗ trợ chuẩn hóa định dạng log, tập trung log từ nhiều service, cũng như tích hợp với các hệ thống giám sát và cảnh báo chuyên dụng như ELK Stack, Grafana hoặc Splunk.
