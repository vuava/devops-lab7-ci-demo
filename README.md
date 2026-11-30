# DevOps Lab 7 — CI Pipeline với Jenkins, Nexus & SonarQube

- **Sinh viên:** Vừ A Vả
- **MSSV:** DTC235180211
- **Học phần:** Vận hành và Bảo trì Phần mềm (DevOps)

## Kiến trúc CI Pipeline

1. **Checkout**: Lấy mã nguồn từ GitHub (`main`)
2. **Build**: Biên dịch ứng dụng Java với Maven (`mvn clean compile`)
3. **Test**: Thực thi 6 Unit Tests với JUnit 5 & JaCoCo (`mvn test`)
4. **SonarQube Analysis**: Phân tích mã nguồn tĩnh tự động (`mvn sonar:sonar`)
5. **Package**: Đóng gói `.jar` và lưu trữ Artifact trên Jenkins (`archiveArtifacts`)
6. **Publish to Nexus**: Đẩy gói `ci-demo-1.0.0-SNAPSHOT.jar` lên kho `maven-snapshots` của Nexus Repository OSS
