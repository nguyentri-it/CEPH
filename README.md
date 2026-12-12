# Mô phỏng dung lượng Ceph

Trang web mô phỏng cách một cụm Ceph (Proxmox VE) dùng dung lượng và tự phục hồi: tắt node, làm hỏng ổ, rút hoặc thêm ổ, rồi xem Ceph xử lý theo thời gian.

**Mở trang:** https://nguyentri-it.github.io/CEPH/

Bản này kế thừa [Proxmox-Ceph-Simulator](https://github.com/nguyentri-it/Proxmox-Ceph-Simulator) và [Proxmox-Ceph-PG-Failure-Simulator](https://github.com/nguyentri-it/Proxmox-Ceph-PG-Failure-Simulator), làm lại để dễ dùng và trực quan hơn.

## Làm được gì

- **Cụm của bạn:** số node, số ổ mỗi node, dung lượng ổ, 2 hoặc 3 bản sao hay erasure coding (2+1, 4+2, 8+3), min_size; hoặc chọn mẫu có sẵn.
- **Kết luận bằng lời:** cụm có tự phục hồi được khi mất 1 node (N+1) không, và còn ghi thêm được bao nhiêu.
- **Gây sự cố:** bấm vào một ổ hoặc “Tắt node”. Đồng hồ chạy theo đúng trình tự của Ceph: down → chờ 10 phút → out → backfill → clean, hoặc kẹt ở `backfill_toofull`.
- **Thay phần cứng khi cụm đang chạy:** “− ổ” đánh dấu out trước, backfill chuyển dữ liệu đi, ổ trống mới purge (PG luôn đủ bản); “+ ổ”, “+ Thêm node” để CRUSH cân bằng lại; “Huỷ rút” tương đương `ceph osd in`.
- **Bản đồ PG:** 128 PG mẫu tô màu theo trạng thái, bấm vào một PG để xem nó nằm trên những ổ nào.
- **Mã health và nhật ký:** OSD_DOWN, PG_DEGRADED, OSD_NEARFULL, PG_BACKFILL_FULL, OSD_FULL… và log kiểu `ceph -w`.
- **8 kịch bản hướng dẫn từng bước**, dự báo theo tốc độ tăng dữ liệu và so sánh replica với erasure coding trên cùng phần cứng.

## Chạy

Chỉ có một file `index.html`, không cần cài đặt: mở trực tiếp bằng trình duyệt là chạy.

## Giới hạn của mô hình

- Một pool, các PG coi như bằng nhau; chưa tính phần hao của BlueStore, nén và snapshot.
- Dữ liệu chia theo trọng số lý tưởng (như khi balancer đã cân bằng); PG đặt bằng thuật toán kiểu straw2 với hash cố định.
- Tốc độ recovery chỉ ước lượng từ băng thông ổ và mạng; chưa mô phỏng `osd_max_backfills`, mClock hay tải của máy ảo.

Dùng để học và lập kế hoạch, không thay cho số liệu thật từ `ceph df` và `ceph osd df`.

## Tham khảo

- [Ceph: Health checks](https://docs.ceph.com/en/latest/rados/operations/health-checks/)
- [Ceph: Monitor/OSD interaction](https://docs.ceph.com/en/latest/rados/configuration/mon-osd-interaction/)
- [Ceph: Monitoring OSDs and PGs](https://docs.ceph.com/en/latest/rados/operations/monitoring-osd-pg/)
- [Ceph safely available storage calculator](https://florian.ca/ceph-calculator/)
- [CRUSHsim](https://github.com/xvillaneau/CRUSHsim)
