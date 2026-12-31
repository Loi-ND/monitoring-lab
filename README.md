# Prometheus Lab

Repository thực hành triển khai MinIO, Prometheus, Alertmanager và Grafana bằng Docker Compose, manifest Kubernetes hoặc Helm. [Link báo cáo](https://docs.google.com/document/d/1WcrCL0SD0_YOI6pvMPpkIsfL9CH95ZV-EGd-oQLiYjA/edit?usp=sharing)

## Kiến trúc

```text
                         ┌────────────────────────────┐
                         │  Máy local / port-forward  │
                         └──────────────┬─────────────┘
                                        │
                         ┌──────────────▼─────────────┐
                         │  Nginx reverse proxy       │
                         │  :9000 API / :9001 Console │
                         └──────────────┬─────────────┘
                         ┌──────────────┴──────────────┐
                         │                             │
                  ┌──────▼──────┐             ┌───────▼─────┐
                  │  MinIO node │             │  MinIO node │
                  │  minio-0    │             │  minio-1    │
                  └──────┬──────┘             └──────┬──────┘
                         └──────────────┬────────────┘
                                        │
                  ┌─────────────────────┼─────────────────────┐
                  │                     │                     │
           ┌──────▼──────┐       ┌──────▼──────┐      ┌──────▼──────┐
           │ Prometheus  │──────▶│ Alertmanager│      │  Grafana    │
           │   :9090     │       │    :9093    │      │   :3000     │
           └─────────────┘       └─────────────┘      └─────────────┘
```

Prometheus thu thập metric cluster, node và bucket của MinIO qua Nginx; Alertmanager nhận cảnh báo đã khai báo trong `config/prometheus/rules/minio-alerts.yml`; Grafana dùng để trực quan hóa dữ liệu.

## Cấu trúc repository

```text
prometheus-lab/
├── docker-compose.yaml             # Stack MinIO + monitoring trên Docker
├── config/
│   ├── minio/nginx.conf            # Cấu hình reverse proxy cho MinIO
│   ├── prometheus/prometheus.yml   # Cấu hình scrape và rules
│   ├── prometheus/rules/           # Quy tắc cảnh báo MinIO
│   └── alertmanager/               # Cấu hình Alertmanager
├── lab/                            # Manifest Kubernetes cơ bản
├── sample/                         # Ví dụ MinIO local PV đơn giản
└── monitoring-cluster/             # Helm chart triển khai toàn bộ stack
```

## Chạy bằng Docker Compose

### Yêu cầu

- Docker Engine hoặc Docker Desktop
- Docker Compose

### Khởi động

```bash
docker compose up -d
docker compose ps
```

Stack chạy:

| Dịch vụ | Địa chỉ | Ghi chú |
| --- | --- | --- |
| MinIO API | `http://localhost:9000` | Cổng truy cập S3 qua Nginx |
| MinIO Console | `http://localhost:9001` | Giao diện quản trị |
| Prometheus | `http://localhost:9090` | Scrape MinIO mỗi 1 giây |
| Alertmanager | `http://localhost:9093` | Quản lý cảnh báo |
| Grafana | `http://localhost:3000` | Tài khoản mặc định: `admin` / `admin` |

Xem log của toàn bộ stack hoặc một dịch vụ:

```bash
docker compose logs -f
docker compose logs -f prometheus
```

Dung lượng của MinIO, Prometheus, Alertmanager và Grafana được lưu trong Docker named volumes. Để dừng nhưng giữ dữ liệu:

```bash
docker compose down
```

Để dừng và xóa cả container, network lẫn named volumes:

```bash
docker compose down -v
```

## Chạy bằng manifest Kubernetes

Hai bộ manifest hỗ trợ các mục đích khác nhau:

- `lab/`: triển khai cụm MinIO 2 node và Nginx.
- `sample/`: ví dụ đơn giản một instance MinIO dùng local PV.

### Lab MinIO trên Kubernetes

Lab mặc định sử dụng StorageClass `local-storage`, hostname node `desktop-worker` và các thư mục `/data/minio1`, `/data/minio2`.

Trên node đó, tạo dữ liệu:

```bash
sudo mkdir -p /data/minio1 /data/minio2
sudo chmod 777 /data/minio1 /data/minio2
```

Kiểm tra hostname của node:

```bash
kubectl get nodes --show-labels
kubectl get node -o wide
```

Nếu hostname thực tế không phải `desktop-worker`, đổi giá trị trong `lab/local-PVs.yaml` và `monitoring-cluster/values.yaml` trước khi triển khai.

Triển khai:

```bash
kubectl create namespace minio --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f lab/local-SC.yaml
kubectl apply -f lab/local-PVs.yaml
kubectl apply -f lab/nginx-cm.yaml
kubectl apply -f lab/minio-cluster.yaml
```

Kiểm tra:

```bash
kubectl get pvc,pv -n minio
kubectl get pods,sts,deploy,service -n minio
kubectl get pods -n minio -w
```

Truy cập dịch vụ bằng port forwarding:

```bash
kubectl port-forward -n minio service/minio-lb 9000:9000 9001:9001
```

Gỡ:

```bash
kubectl delete -f lab/minio-cluster.yaml
kubectl delete -f lab/nginx-cm.yaml
kubectl delete -f lab/local-PVs.yaml
kubectl delete -f lab/local-SC.yaml
kubectl delete namespace minio
```

Lưu ý: các PV dùng reclaim policy `Retain`; dữ liệu trong `/data/minio1` và `/data/minio2` không bị xóa tự động.

### Ví dụ MinIO đơn giản

Tài liệu chi tiết và lệnh kiểm tra có tại [sample/README.md](./sample/README.md).

```bash
kubectl apply -f sample/local-storageclass.yaml
kubectl apply -f sample/local-persistent-volume.yaml
kubectl apply -f sample/minio.yaml

kubectl get storageclass,pv,pvc,pods,service
kubectl port-forward service/minio 9000:9000 9001:9001
```

Gỡ triển khai:

```bash
kubectl delete -f sample/minio.yaml
kubectl delete -f sample/local-persistent-volume.yaml
kubectl delete -f sample/local-storageclass.yaml
```

## Triển khai toàn bộ stack bằng Helm

### Chuẩn bị

- Cluster Kubernetes đang hoạt động
- `kubectl` và `helm`
- Một node có hostname `desktop-worker`
- Quyền ghi vào các thư mục local trên node

Tạo thư mục dữ liệu:

```bash
sudo mkdir -p /data/minio1 /data/minio2 /data/grafana /data/prometheus /data/alertmanager
sudo chmod 777 /data/minio1 /data/minio2 /data/grafana /data/prometheus /data/alertmanager
```

Kiểm tra chart trước khi cài:

```bash
helm lint ./monitoring-cluster
helm template monitoring-cluster ./monitoring-cluster --namespace minio
```

Tạo namespace và cài chart:

```bash
kubectl create namespace minio
helm install monitoring-cluster ./monitoring-cluster --namespace minio
```

Nếu namespace đã được quản lý trong manifest hoặc release đã tồn tại, có thể dùng:

```bash
helm upgrade --install monitoring-cluster ./monitoring-cluster --namespace minio
```

Các thông số có thể thay đổi trong `monitoring-cluster/values.yaml`, ví dụ:

- `namespace`
- `storage.node`
- `storage.className`
- image và port của từng dịch vụ

Ví dụ thay node và cài release:

```bash
helm upgrade --install monitoring-cluster ./monitoring-cluster \
  --namespace minio \
  --set storage.node=<hostname-cua-node>
```

Kiểm tra tài nguyên:

```bash
kubectl get all,pvc,pv -n minio
kubectl get pods -n minio -w
helm list -n minio
helm status monitoring-cluster -n minio
```

### Truy cập trên Kubernetes

Port forwarding cho từng dịch vụ:

```bash
kubectl port-forward -n minio service/nginx 9000:9000 9001:9001
kubectl port-forward -n minio service/prometheus 9090:9090
kubectl port-forward -n minio service/alertmanager 9093:9093
kubectl port-forward -n minio service/grafana 3000:3000
```

Sau đó truy cập:

- MinIO API: `http://localhost:9000`
- MinIO Console: `http://localhost:9001`
- Prometheus: `http://localhost:9090`
- Alertmanager: `http://localhost:9093`
- Grafana: `http://localhost:3000`

Tài khoản Grafana trong Helm chart và Docker Compose là `admin` / `admin`.

Gỡ Helm release:

```bash
helm uninstall monitoring-cluster -n minio
```

Sau đó xóa PVC, bất kỳ PV còn lại và namespace nếu không còn sử dụng:

```bash
kubectl delete pvc --all -n minio
kubectl delete pv minio1-pv minio2-pv grafana-pv prometheus-pv alertmanager-pv
kubectl delete namespace minio
```

Chỉ chạy các lệnh xóa PV khi đã chấp nhận việc mất dữ liệu liên kết. Xóa thủ công PV không xóa thư mục local trên node.

## Cấu hình monitoring

- Prometheus scrape MinIO cluster, node và bucket metrics.
- Chu kỳ scrape mặc định là `1s`.
- Chu kỳ đánh giá rule là `15s`.
- Các cảnh báo hiện có:
  - `MinIONodeDown`: MinIO node không thể truy cập trong `1m`.
  - `MinIOStorageUsageHigh`: dung lượng sử dụng trên `80%` trong `5m`.
  - `MinIOStorageUsageCritical`: dung lượng sử dụng trên `90%` trong `5m`.

Bearer token scrape của MinIO được lưu trong:

- Docker: `config/prometheus/bearer_token_file`
- Helm: trường `bearer_token_file` trong `monitoring-cluster/templates/prometheus-cm.yaml`

Alertmanager mặc định đang cấu hình webhook tại `http://127.0.0.1:5001/`. Khi triển khai trong Kubernetes, địa chỉ này trỏ tới chính Pod Alertmanager và cần thay bằng webhook thực tế nếu muốn nhận cảnh báo bên ngoài.

Đọc thêm hướng dẫn thiết kế và mở rộng monitoring service Kubernetes tại [grafana-prometheus-k8s.md](./grafana-prometheus-k8s.md).

## Sự cố thường gặp

### PV hoặc PVC không chuyển sang `Bound`

```bash
kubectl get pv,pvc -n minio
kubectl describe pvc -n minio
kubectl describe pv
```

Kiểm tra:

- StorageClass có tên `local-storage`.
- Hostname của node khớp với `storage.node`.
- Thư mục local đã tồn tại và Pod có quyền ghi.
- PVC yêu cầu dung lượng không lớn hơn PV tương ứng.

### Pod không khởi động

```bash
kubectl get pods -n minio
kubectl describe pod <ten-pod> -n minio
kubectl logs <ten-pod> -n minio
kubectl logs <ten-pod> -n minio --previous
```

### Prometheus không thấy MinIO

- Kiểm tra MinIO API và Console qua Nginx.
- Mở Prometheus UI, vào phần `Status > Targets`.
- Kiểm tra bearer token còn khớp với MinIO.
- Xác nhận Prometheus có thể resolve các tên Service DNS trong namespace `minio`.
