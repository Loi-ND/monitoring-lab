# Triển khai MinIO trên Kubernetes bằng Local PersistentVolume

Thư mục này chứa các manifest Kubernetes để triển khai một instance MinIO dùng bộ nhớ local trên một node cụ thể.

## Thành phần

### Local StorageClass

Tệp `local-storageclass.yaml` tạo StorageClass `local-storage`:

- Provisioner: `kubernetes.io/no-provisioner`
- Volume binding mode: `WaitForFirstConsumer`
- Không tự động tạo PV; PVC sẽ được gắn với PV local phù hợp.

### Local PersistentVolume

Tệp `local-persistent-volume.yaml` tạo PV `minio-pv`:

- Dung lượng: `5Gi`
- Volume mode: `Filesystem`
- Access mode: `ReadWriteOnce`
- StorageClass: `local-storage`
- Reclaim policy: `Retain`
- Đường dẫn local: `/data/minio1`
- Chỉ có thể sử dụng trên node có hostname `desktop-worker`

### MinIO

Tệp `minio.yaml` tạo:

- PVC `minio-pvc` yêu cầu `5Gi` từ `local-storage`
- Deployment `minio` dùng image `loind31/minio:v0`
- Giới hạn tài nguyên: `512Mi` memory và `500m` CPU
- Mount dữ liệu tại `/data`
- Service `minio` kiểu `ClusterIP`
  - Port `9000`: API MinIO
  - Port `9001`: giao diện console

## Điều kiện

- Đã cài và cấu hình `kubectl`.
- Cluster Kubernetes đang hoạt động.
- Node `desktop-worker` tồn tại.
- Thư mục `/data/minio1` đã được tạo trên node `desktop-worker` và Kubernetes có quyền ghi.

Trên node `desktop-worker`, tạo thư mục dữ liệu bằng:

```bash
sudo mkdir -p /data/minio1
sudo chmod 777 /data/minio1
```

Nếu tên hostname của node thực tế khác `desktop-worker`, cập nhật khóa `nodeAffinity` trong `local-persistent-volume.yaml` trước khi triển khai.

## Triển khai

Vào thư mục chứa các manifest rồi triển khai theo thứ tự sau:

```bash
kubectl apply -f local-storageclass.yaml
kubectl apply -f local-persistent-volume.yaml
kubectl apply -f minio.yaml
```

## Kiểm tra

Kiểm tra StorageClass:

```bash
kubectl get storageclass local-storage
```

Kiểm tra PV và PVC:

```bash
kubectl get pv minio-pv
kubectl get pvc minio-pvc
```

PVC chỉ được gắn sau khi Pod MinIO được lên lịch; Deployment và PVC phải nằm cùng namespace. Khi cấu hình đầy đủ, trạng thái PV và PVC thường sẽ là `Bound`.

Kiểm tra Deployment, Pod và Service:

```bash
kubectl get deployment minio
kubectl get pods -l app=minio
kubectl get service minio
```

Xem log nếu Pod chưa chạy:

```bash
kubectl logs deployment/minio
kubectl describe pod -l app=minio
```

## Truy cập MinIO

Trong cluster, MinIO có thể truy cập qua DNS nội bộ:

- API: `minio:9000`
- Console: `minio:9001`

Để truy cập từ máy local, mở port forwarding cho MinIO:

```bash
kubectl port-forward service/minio 9000:9000 9001:9001
```

Sau đó truy cập:

- API: `http://localhost:9000`
- Console: `http://localhost:9001`

Các manifest không khai báo biến môi trường thông tin đăng nhập. Tài khoản và mật khẩu được lấy theo cấu hình có sẵn trong image `loind31/minio:v0`; nếu image yêu cầu thông tin đăng nhập, xem environment variables hoặc ghi chú của image đó trước khi chạy.

## Ghi chú về dữ liệu

- PV dùng reclaim policy `Retain`, nên dữ liệu không bị xóa tự động khi PVC bị xóa.
- Sau khi xóa PVC, xóa PV thủ công nếu cần tái sử dụng.
- Dữ liệu thực tế được lưu trong `/data/minio1` trên node `desktop-worker`.
- Không nên thay đổi dung lượng hoặc tên PVC sau khi đã gắn với PV nếu chưa kiểm tra giới hạn của cluster.

## Gỡ triển khai

Xóa Deployment, Service và PVC:

```bash
kubectl delete -f minio.yaml
```

Xóa PV và StorageClass:

```bash
kubectl delete -f local-persistent-volume.yaml
kubectl delete -f local-storageclass.yaml
```

PV sử dụng `Retain`, vì vậy dữ liệu trong `/data/minio1` không bị tự động xóa.