# Prometheus Lab

Repository thực hành triển khai dịch vụ trên Kubernetes bằng các manifest YAML.

## Cấu trúc repository

```text
prometheus-lab/
├── lab/       # Nơi lưu các bài lab Kubernetes
└── sample/    # Ví dụ triển khai MinIO với local PersistentVolume
```

## Ví dụ trong thư mục `sample`

Thư mục `sample` triển khai MinIO trên một node Kubernetes cụ thể bằng StorageClass và PersistentVolume local.

Các tài nguyên gồm:

- `local-storageclass.yaml`: tạo StorageClass `local-storage`
- `local-persistent-volume.yaml`: tạo PV `minio-pv` dung lượng `5Gi`
- `minio.yaml`: tạo PVC, Deployment và Service cho MinIO

Xem hướng dẫn chi tiết tại [sample/README.md](./sample/README.md).

## Yêu cầu

- Kubernetes cluster đang hoạt động
- Công cụ `kubectl`
- Node có hostname `desktop-worker`
- Thư mục `/data/minio1` đã được chuẩn bị trên node đó

## Triển khai ví dụ MinIO

Chạy các lệnh sau từ thư mục gốc của repository:

```bash
kubectl apply -f sample/local-storageclass.yaml
kubectl apply -f sample/local-persistent-volume.yaml
kubectl apply -f sample/minio.yaml
```

Kiểm tra trạng thái tài nguyên:

```bash
kubectl get storageclass,pv,pvc,deployment,pods,service
```

## Truy cập MinIO

Mở port forwarding:

```bash
kubectl port-forward service/minio 9000:9000 9001:9001
```

- API: `http://localhost:9000`
- Console: `http://localhost:9001`

## Gỡ triển khai

```bash
kubectl delete -f sample/minio.yaml
kubectl delete -f sample/local-persistent-volume.yaml
kubectl delete -f sample/local-storageclass.yaml
```