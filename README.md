# Bài tập 1: Khắc phục sự cố Pipeline CI/CD cơ bản

## 1. Nội dung file `.gitlab-ci.yml` ban đầu (bị lỗi)

```yaml
stages:
  build_app

build_job:
  stage: build_app
  script:
    - ./gradlew clean build -x test
```

---

## 2. Phân tích nguyên nhân gây lỗi khi chạy trên GitLab Runner mặc định

Khi đưa cấu hình trên lên GitLab CI/CD (sử dụng GitLab Runner mặc định với Docker executor), pipeline sẽ gặp lỗi do các nguyên nhân sau:

### Lỗi 1: Sai cú pháp khai báo mảng (Array/List) cho từ khóa `stages` trong YAML
- **Hiện trạng:**
  ```yaml
  stages:
    build_app
  ```
- **Nguyên nhân:** Trong YAML, việc không có dấu gạch đầu dòng (`-`) khiến `stages` bị hiểu là một **chuỗi đơn (scalar string)** có giá trị `"build_app"` thay vì một **mảng (sequence/array)**. Trong khi đó, GitLab CI bắt buộc `stages` phải là một danh sách (mảng các chuỗi) để xác định thứ tự thực thi các giai đoạn của pipeline.
- **Hậu quả:** GitLab CI Lint / parser sẽ từ chối chạy pipeline ngay ở bước kiểm tra cú pháp (syntax validation) với lỗi tương tự:
  `stages config should be an array of strings`.
- **Cách khắc phục:** Thêm dấu `- ` trước tên stage để khai báo đúng định dạng mảng YAML:
  ```yaml
  stages:
    - build_app
  ```

### Lỗi 2: Thiếu khai báo `image` chứa môi trường Java (JDK 17) / Gradle
- **Hiện trạng:** File `.gitlab-ci.yml` hoàn toàn không có từ khóa `image` (ở cả cấp toàn cục lẫn cấp job `build_job`).
- **Nguyên nhân:** Khi không chỉ định `image`, GitLab Runner (Docker executor mặc định, ví dụ GitLab SaaS shared runner) sẽ khởi tạo container từ một **default image** (thường là `ruby:3.1` hoặc base Linux tối giản). Các image mặc định này **không được cài đặt sẵn Java (JDK) và Gradle**, cũng không có biến môi trường `JAVA_HOME`.
- **Hậu quả:** Khi thực thi lệnh `./gradlew clean build -x test`, Gradle Wrapper cố gọi lệnh `java` (hoặc shell tìm công cụ build) nhưng không tìm thấy trong `$PATH`, dẫn đến lỗi **`command not found`** (ví dụ: `java: command not found` hoặc `ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH`).
- **Cách khắc phục:** Bổ sung Docker image chính thức chứa sẵn Gradle và JDK 17 (phù hợp với dự án Spring Boot hiện đại), ví dụ:
  ```yaml
  image: gradle:8-jdk17
  ```

### Điểm cải thiện bổ sung để tránh lỗi thực tế & đáp ứng nhu cầu demo
1. **Cấp quyền thực thi cho `./gradlew` (`before_script`):**
   - Trong thực tế, nếu mã nguồn được developer commit từ Windows lên Git mà chưa gán quyền thực thi (`+x`), khi chạy trên container Linux của GitLab Runner, lệnh `./gradlew` có thể phát sinh lỗi `Permission denied`.
   - Thêm bước `chmod +x ./gradlew` trong `before_script` giúp đảm bảo script luôn chạy thành công.
2. **Lưu trữ file build (`artifacts`):**
   - Theo tình huống nghiệp vụ, khách hàng đang cần gấp bản build mới nhất để demo.
   - Bổ sung cấu hình `artifacts` để lưu file `.jar` sau khi build (`build/libs/*.jar`) trong thời gian `1 week`, giúp team dễ dàng tải về bản build hoặc truyền sang các stage deploy tiếp theo.

---

## 3. So sánh Trước và Sau khi khắc phục

| Hạng mục | Cấu hình cũ (bị lỗi) | Cấu hình mới (đã sửa) |
| :--- | :--- | :--- |
| **Môi trường chạy (`image`)** | Không khai báo (dùng image mặc định thiếu Java/Gradle → lỗi `command not found`) | `image: gradle:8-jdk17` (có sẵn JDK 17 & Gradle) |
| **Cú pháp `stages`** | `stages:`<br>`  build_app` (sai kiểu, là string) | `stages:`<br>`  - build_app` (đúng cú pháp mảng YAML) |
| **Quyền chạy `gradlew`** | Không có (dễ gặp lỗi `Permission denied` trên Linux) | Bổ sung `before_script: - chmod +x ./gradlew` |
| **Lưu kết quả build** | Không lưu artifact | Bổ sung `artifacts` lưu `build/libs/*.jar` |

---

## 4. Nội dung file `.gitlab-ci.yml` hoàn chỉnh sau khi sửa

```yaml
image: gradle:8-jdk17

stages:
  - build_app

build_job:
  stage: build_app
  before_script:
    - chmod +x ./gradlew
  script:
    - ./gradlew clean build -x test
  artifacts:
    paths:
      - build/libs/*.jar
    expire_in: 1 week
```

### Giải thích các từ khóa chính được sử dụng
- `image`: Chỉ định Docker image (`gradle:8-jdk17`) mà GitLab Runner sẽ kéo về để tạo môi trường container chứa sẵn JDK 17 và Gradle cho các job.
- `stages`: Khai báo danh sách (mảng) các giai đoạn của pipeline theo thứ tự chạy (`build_app`).
- `build_job`: Tên của job thực hiện build ứng dụng.
- `stage`: Gán `build_job` vào giai đoạn `build_app` đã khai báo ở `stages`.
- `before_script`: Tập hợp các lệnh chạy chuẩn bị trước `script` (cấp quyền thực thi cho file `./gradlew`).
- `script`: Tập hợp các lệnh chính của job — chạy `./gradlew clean build -x test` để dọn thư mục build cũ và đóng gói ứng dụng Spring Boot (bỏ qua bước chạy unit test để build nhanh bản demo).
- `artifacts`: Lưu giữ các file đầu ra (`build/libs/*.jar`) sau khi job thành công để phục vụ tải xuống demo hoặc dùng cho các stage sau.
