# Grafana và Prometheus để monitor services trên Kubernetes

## 1. Bài toán

Khi chạy nhiều service trên Kubernetes, cần biết service còn hoạt động không, đang xử lý bao nhiêu request, tỷ lệ lỗi và độ trễ ra sao. Cần theo dõi được các xu hướng theo thời gian, phát hiện sự cố sớm và tìm được service hoặc Pod liên quan để xử lý.

Prometheus và Grafana giải quyết hai phần chính:

- **Prometheus** định kỳ lấy (scrape) metrics từ các endpoint, lưu dữ liệu chuỗi thời gian và đánh giá alert rules.
- **Grafana** truy vấn Prometheus để hiển thị dashboard, biểu đồ và trạng thái cảnh báo.
- **Alertmanager** nhận alert từ Prometheus, nhóm và chuyển tiếp cảnh báo tới các kênh thông báo.

```text
Service / Pod
  └── /metrics
        ▲ scrape
        │
   Prometheus ───────▶ Alertmanager ───────▶ Email / Slack / Webhook
        ▲
        │ PromQL
     Grafana ────────▶ Dashboard / Explore / Alert view
```

Prometheus thường dùng mô hình **pull**: Prometheus kết nối tới endpoint metrics của service. Endpoint này chỉ nên truy cập được trong cluster, trừ khi có yêu cầu vận hành cụ thể khác.

## 2. Metrics cần theo dõi

### Metrics của ứng dụng

Với HTTP service, nên bắt đầu bằng bộ chỉ số RED:

- **Rate**: số request mỗi giây.
- **Errors**: số lượng hoặc tỷ lệ request lỗi.
- **Duration**: độ trễ request, thường dùng histogram để tính các percentile như p95 và p99.

Có thể bổ sung số kết nối đang mở, số job đang chạy, độ dài queue, hoặc metrics nghiệp vụ phù hợp với ứng dụng. Service cần instrument bằng client library Prometheus tương ứng với ngôn ngữ đang dùng và expose endpoint, ví dụ `GET /metrics`.

### Metrics của Kubernetes và hạ tầng

Metrics ứng dụng không thay thế metrics của cluster. Một hệ thống giám sát đầy đủ thường có thêm:

- **kube-state-metrics**: trạng thái Deployment, Pod, Job, PVC và các Kubernetes object.
- **kubelet/cAdvisor**: mức sử dụng CPU, memory và container runtime.
- **node-exporter**: CPU, memory, filesystem và network của node.

Các thành phần này không tự xuất hiện chỉ vì đã cài Prometheus. Cần triển khai exporter hoặc stack tương ứng, cấu hình scrape, quyền truy cập và bảo mật riêng.

## 3. Trạng thái trong repository này

Helm chart ở `monitoring-cluster/` đã chạy MinIO, Prometheus, Alertmanager và Grafana. Cấu hình Prometheus nằm trong `monitoring-cluster/templates/prometheus-cm.yaml`:

- Scrape các endpoint MinIO cho cluster, node và bucket metrics.
- Dùng danh sách target tĩnh cho Nginx và hai Pod MinIO.
- Đọc bearer token để truy vấn MinIO.
- Nạp các alert rules cho node down và mức sử dụng storage cao.

Chart hiện **chưa** cấu hình Kubernetes service discovery tổng quát, chưa cài kube-state-metrics/node-exporter và chưa provision datasource hoặc dashboard Grafana. Do đó, cấu hình hiện tại monitor MinIO là chính; muốn monitor service khác cần bổ sung cấu hình scrape hoặc dùng Prometheus Operator.

## 4. Cách đưa service vào Prometheus

### Chuẩn bị service

Service ứng dụng cần:

1. Expose endpoint metrics, ví dụ `/metrics`, trên một cổng nội bộ.
2. Có Kubernetes `Service` trỏ tới các Pod và cổng metrics.
3. Trả về định dạng exposition Prometheus tương thích.

Ví dụ Service dùng annotation để đánh dấu cần scrape:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders
  namespace: apps
  labels:
    app: orders
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/path: /metrics
    prometheus.io/port: "8080"
spec:
  selector:
    app: orders
  ports:
    - name: metrics
      port: 8080
      targetPort: metrics
```

Tên `targetPort: metrics` phải tương ứng với một named container port trong Pod, hoặc đổi thành số port thực tế. Annotation `prometheus.io/port` là cổng mà Prometheus sẽ scrape.

### Kubernetes service discovery tích hợp sẵn

Với Prometheus không dùng Operator, có thể cấu hình `kubernetes_sd_configs` để tự phát hiện endpoint. Ví dụ sau có thể thêm vào `scrape_configs` trong Prometheus:

```yaml
- job_name: kubernetes-services
  kubernetes_sd_configs:
    - role: endpoints
  relabel_configs:
    - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
      action: keep
      regex: "true"
    - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_path]
      action: replace
      target_label: __metrics_path__
      regex: (.+)
    - source_labels:
        - __address__
        - __meta_kubernetes_service_annotation_prometheus_io_port
      action: replace
      target_label: __address__
      regex: '([^:]+)(?::\d+)?;(\d+)'
      replacement: '$1:$2'
    - source_labels: [__meta_kubernetes_namespace]
      target_label: namespace
    - source_labels: [__meta_kubernetes_service_name]
      target_label: service
    - source_labels: [__meta_kubernetes_pod_name]
      target_label: pod
```

Đây là ví dụ nền tảng: chỉ các Service có `prometheus.io/scrape: "true"` mới được scrape. Trong môi trường nhiều namespace, nên giới hạn discovery bằng `namespaces` hoặc relabel rules, đồng thời kiểm tra các target thực tế trong Prometheus UI.

Kubernetes SD cần quyền đọc các resource mà Prometheus discovery sử dụng. Với discovery endpoint trên toàn cluster, thường cấp `get`, `list`, `watch` cho `services`, `endpoints`, `pods` và `namespaces` qua ServiceAccount, Role/ClusterRole và binding phù hợp. Gắn ServiceAccount đó vào Pod Prometheus. Không nên cấp quyền ghi hoặc dùng quyền `cluster-admin`.

Trong chart của repository này, StatefulSet Prometheus chưa gắn ServiceAccount riêng. Vì vậy, để dùng cấu hình discovery trên cần bổ sung RBAC và `serviceAccountName` cho StatefulSet trước khi áp dụng cấu hình. Không chỉ thêm `scrape_config` vào ConfigMap.

### Prometheus Operator

Nếu cluster đã triển khai Prometheus Operator, có thể đăng ký targets bằng resource `ServiceMonitor` hoặc `PodMonitor`. Cách này phù hợp khi nhiều team cần quản lý cấu hình scrape theo Kubernetes resources và Operator đã được cài đặt.

`ServiceMonitor`/`PodMonitor` là CRD, không phải object Kubernetes mặc định. Chúng sẽ không hoạt động nếu chỉ tạo manifest mà chưa cài Operator và cấu hình Prometheus chọn đúng monitor qua selector. Repository này hiện chưa cài Prometheus Operator.

## 5. Kết nối và tạo dashboard Grafana

Trong repository, Grafana được expose nội bộ bằng Service. Có thể mở giao diện từ máy local bằng:

```bash
kubectl port-forward -n minio service/grafana 3000:3000
```

Mở `http://localhost:3000`. Chart hiện đặt thông tin đăng nhập mặc định là `admin` / `admin`; hãy đổi mật khẩu trước khi sử dụng môi trường dùng chung.

Datasource Prometheus có thể thêm trong Grafana UI:

1. Mở **Connections → Data sources → Add data source**.
2. Chọn **Prometheus**.
3. Nếu Grafana và Prometheus cùng namespace `minio`, đặt URL là `http://prometheus:9090`.
4. Chọn **Save & test**.

Datasource cũng có thể được provision bằng file cấu hình Grafana, nhưng repo hiện chưa có cấu hình provisioning đó. Khi tạo dashboard, nên lưu dashboard dưới dạng JSON hoặc quản lý bằng provisioning để có thể tái tạo và review thay đổi.

## 6. PromQL tham khảo

Tên metric cụ thể phụ thuộc instrumentation của ứng dụng. Các biểu thức dưới đây giả định service xuất các metric theo tên tương ứng:

```promql
# Trạng thái scrape của service (1 = scrape thành công, 0 = lỗi)
up{namespace="apps", service="orders"}
```

```promql
# Request mỗi giây trong 5 phút gần nhất
sum by (service) (
  rate(http_requests_total{namespace="apps", service="orders"}[5m])
)
```

```promql
# Tỷ lệ lỗi HTTP 5xx
sum(rate(http_requests_total{namespace="apps", service="orders", status=~"5.."}[5m]))
/
sum(rate(http_requests_total{namespace="apps", service="orders"}[5m]))
```

```promql
# Độ trễ p95 từ histogram
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket{namespace="apps", service="orders"}[5m])
  )
)
```

Kiểm tra tên metric và label thực tế trong Prometheus **Graph** hoặc Grafana **Explore** trước khi dùng biểu thức vào dashboard/alert. Nếu tổng request bằng 0, biểu thức tỷ lệ lỗi có thể không có giá trị; khi triển khai thực tế cần quyết định cách biểu diễn trường hợp đó.

## 7. Alert và quy trình xử lý

Một số alert cơ bản cho service:

- **TargetDown**: `up == 0` liên tục trong một khoảng thời gian.
- **HighErrorRate**: tỷ lệ lỗi vượt ngưỡng trong vài phút.
- **HighLatency**: p95/p99 vượt mục tiêu dịch vụ.
- **ResourcePressure**: CPU/memory tiến gần giới hạn hoặc Pod bị restart liên tục.

Không nên đặt cảnh báo chỉ dựa trên một mẫu scrape ngắn. Dùng `for` để loại bỏ dao động tạm thời, đặt ngưỡng dựa trên SLO/đặc tính ứng dụng và thêm label/annotation hữu ích như `severity`, `namespace`, `service`, `summary`, `description` và hướng dẫn xử lý.

Alert rules thuộc Prometheus; Alertmanager chịu trách nhiệm nhóm và định tuyến alert; Grafana có thể hiển thị trạng thái và tạo Grafana-managed alert riêng. Nên chọn rõ hệ thống nào là nguồn quản lý alert để tránh tạo cảnh báo trùng lặp.

## 8. Checklist xác nhận

1. Xác nhận service truy cập được từ trong cluster và `/metrics` trả dữ liệu.
2. Xác nhận Service selector chọn đúng Pod và port.
3. Kiểm tra quyền ServiceAccount của Prometheus nếu dùng Kubernetes SD.
4. Mở Prometheus **Status → Targets** và xác nhận target ở trạng thái `UP`.
5. Chạy `up{namespace="apps",service="orders"}` trong Prometheus.
6. Kiểm tra Prometheus datasource bằng **Save & test** trong Grafana.
7. Tạo panel bằng PromQL và xác nhận có dữ liệu theo thời gian.
8. Tạo alert thử nghiệm có kiểm soát và xác nhận luồng Prometheus → Alertmanager.

Nếu sửa ConfigMap Prometheus trong chart này, các file cấu hình được mount bằng `subPath`; cần rollout lại StatefulSet để Pod nhận cấu hình mới:

```bash
kubectl rollout restart statefulset/prometheus -n minio
kubectl rollout status statefulset/prometheus -n minio
```

## 9. Lưu ý vận hành

- **Scrape interval**: chart hiện dùng `1s` cho MinIO. Với phần lớn service, bắt đầu ở `15s` hoặc `30s`; scrape quá dày làm tăng tải ứng dụng, Prometheus và storage.
- **Cardinality**: tránh dùng user ID, request ID, URL có biến động hoặc dữ liệu tự do làm label. Số lượng time series lớn làm tăng RAM và dung lượng lưu trữ.
- **Retention và dung lượng**: đặt retention/dung lượng PVC theo số lượng series và thời gian lưu mong muốn; theo dõi disk saturation.
- **Bảo mật**: giới hạn network access vào `/metrics`, áp dụng RBAC tối thiểu, không nhúng token vào dashboard hoặc tài liệu, và dùng Secret/secret manager cho thông tin nhạy cảm.
- **HA và backup**: một Prometheus đơn lẻ là điểm lỗi đơn. Môi trường production cần xem xét HA, backup/remote storage và quy trình khôi phục.
- **Grafana provisioning**: datasource/dashboard dạng file giúp cấu hình nhất quán giữa các môi trường và phục hồi sau khi tạo lại Pod.

## Tài liệu liên quan trong repository

- Cấu hình Helm: `monitoring-cluster/values.yaml`
- Prometheus scrape config và alert rules: `monitoring-cluster/templates/prometheus-cm.yaml`
- StatefulSet và Service của Prometheus/Grafana: `monitoring-cluster/templates/monitor-Pods.yaml`
- Hướng dẫn khởi chạy các stack: `README.md`
