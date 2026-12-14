<div class="eyebrow">OPERATIONS · DELIVERY</div>

# Kubernetes & GitOps

<div class="delivery-flow"><span>Source</span><b>→</b><span>CI / release</span><b>→</b><span>Images + charts</span><b>→</b><span>Flux</span><b>→</b><span>Kubernetes</span></div>

<div class="split">
<div>

- Shared Helm library and service charts
- Explicit migrations and mandatory seed
- Dependency readiness checks

</div>
<div>

- Flux-managed homelab configuration
- CI chart checks and release automation
- Development releases

</div>
</div>

<div class="takeaway">Version-controlled delivery configuration, with separate runtime verification.</div>

<!--
- Theo góp ý cô: container, catalog, binary/migration và Helm.
- Migration, seed bắt buộc và fixtures demo là các bước khác nhau.
- Không suy từ manifest ra mọi gate live đã xác minh.
- Tên .sops.yaml không chứng minh secrets đã mã hóa.
-->

---

<div class="eyebrow">OPERATIONS · DEVELOPMENT</div>

# Development Environment

<div class="split">
<div>
<div class="pill">DEPLOYED FOR DEVELOPMENT</div>

### notopia.kevinnitro.id.vn

- Homelab / Kubernetes environment
- Integration and project demonstrations
- Monitoring in the Notopia Grafana folder

<div class="warning-bar">Not a production deployment.</div>
<div class="source-note"><a href="https://notopia.kevinnitro.id.vn/" target="_blank" rel="noopener">Open the development application ↗</a></div>
</div>
<CaptureFrame label="Notopia · development application" src="/notopia_development.png" />
</div>

<!--
- Development đã triển khai theo cập nhật người dùng.
- Email 24/11 là mốc lịch sử chuẩn bị, không phải trạng thái hiện tại.
- Không cam kết uptime, tải, bảo mật hoặc mọi luồng end-to-end.
- Kiểm tra đăng nhập và demo trước buổi báo cáo.
-->

---
class: dashboard-slide
---

<div class="eyebrow">OBSERVABILITY · DASHBOARD 01</div>

# Service Health

<div class="split dashboard-split">
<div>

- **Kubernetes:** available / desired replicas, restarts
- **Resources:** CPU and memory working set
- **HTTP / gRPC:** observed rate, errors, p95 duration
- **Search worker:** consumer span rate, errors, p95

<div class="source-note">Identify a service with workload or request-processing problems.</div>
</div>
<CaptureFrame label="Service Health · workload & resource panels" src="/service_healthy.png" />
</div>

<div class="source-note"><a href="https://grafana.kevinnitro.id.vn/dashboards/f/notopia/?orgId=1" target="_blank" rel="noopener">Notopia Grafana folder ↗</a> · Capture a relevant time range with actual traffic.</div>

<!--
- Dashboard 1: workload, tài nguyên, server span, consumer span.
- Request metrics từ span, phụ thuộc instrumentation/sampling.
- Consumer span rate không phải message/giây hoặc consumer lag.
- Không có dữ liệu không đồng nghĩa không có lỗi; p95 không phải benchmark.
-->

---
class: dashboard-slide
---

<div class="eyebrow">OBSERVABILITY · DASHBOARD 02</div>

# Logs & Traces

<div class="split dashboard-split">
<div>

- Log and error events per minute
- Service, severity, and text filters
- Recent, slow, or failed traces
- Log-to-trace correlation where a trace ID exists

<div class="source-note">Investigate service symptoms through a request's execution.</div>
</div>
<CaptureFrame label="Tempo trace · document GET & PostgreSQL spans" src="/LogTrace.png" />
</div>

<div class="source-note">Shown: one document-service trace in Tempo Explore, not the full Logs & Traces dashboard or a latency benchmark.</div>

<!--
- Loki cho logs, Tempo cho traces.
- Web stdout và OTLP tách riêng, có thể trùng nếu cộng.
- Log có trace ID mới liên kết được; startup/stdout có thể không có.
- Ảnh người dùng chụp là Tempo Explore: document GET và các span PostgreSQL, không phải dashboard tổng quan.
- Không tạo lỗi trên dữ liệu thật chỉ để chụp.
-->

---
class: compact-slide
---

<div class="eyebrow">ENGINEERING · SUPPORTING WORK</div>

# Consistency Across the System

| Area | Selected improvements |
| --- | --- |
| API contracts | Separate creation request schemas from read-only response fields |
| Build and tooling | Environment-specific mise locks, updated code generation, type-aware lint |
| Telemetry | Align Go and Node OpenTelemetry dependencies |
| Documentation | Service-oriented docs, gRPC reference, pull-request previews |

<div class="takeaway">Learning outcome: maintain consistency across services, contracts, and deployment.</div>

<!--
- Chọn điểm tiêu biểu, không đọc danh sách dependency.
- Request/response là sửa contract, không phải nâng OpenAPI 3.1.2.
- Công cụ và tài liệu hỗ trợ maintainability; không suy thành giảm lỗi định lượng.
-->
