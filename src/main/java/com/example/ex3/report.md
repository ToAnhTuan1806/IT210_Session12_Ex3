Phần 1 – Phân tích

Việc đưa các thông số như tên bệnh viện, hotline, địa chỉ IP… vào file application.properties thay vì hard-code trong Java mang lại nhiều lợi ích:
1. Dễ bảo trì
   Khi thay đổi thông tin (ví dụ đổi tên bệnh viện), chỉ cần sửa 1 nơi duy nhất
   Không phải tìm và sửa nhiều file Java

2. Tách biệt cấu hình và logic
   Code Java chỉ xử lý nghiệp vụ
   File .properties chỉ chứa cấu hình
→ Giúp code rõ ràng, dễ đọc hơn

3. Linh hoạt theo môi trường
   Có thể dùng nhiều file:
   application-dev.properties
   application-prod.properties
→ Dễ deploy nhiều môi trường

4. Tránh hard-code
   Hard-code làm code cứng, khó thay đổi
   Dễ gây lỗi khi update