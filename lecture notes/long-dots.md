---
title: Các dấu chấm dài trong LaTeX
---

## Bài học: 

### Ý thứ nhất: Dẫn nhập (lý thuyết)

Phân biệt các dấu chấm được sử dụng trong văn bản thông thường và trong văn bản toán học. 

Một số dấu chấm trong soạn thảo toán học của LaTeX: 

| . . .            |Tên gọi| Lệnh|
| :--------------- |------- |----|
| a $\dots$ b      |.... |`\dots`|
| a $\cdots$ b     | |`\cdots`|
| a $\vdots$ b     | |`\vdots`|
| a $\ddots$ b     | |`\ddots`|

Ở bảng . . . (? số bảng) trên, chỉ riêng dấu ba chấm "$\dots$" là không cần nhất thiết được đặt vào các lệnh hoặc môi trường viết chế độ toán học. Còn lại là bắt buộc phải đặt chúng vào trong các lệnh, môi trường viết toán học đó, nếu không thì hệ thống sẽ báo lỗi **Missing $ inserted.** 

---

### Ví dụ về dấu `\dots`: 

Để dễ hình dung ta xem qua các ví dụ sau.

Ví dụ về dấu $\dots$ với hằng số Liouville:  

. . . 

---

### Ví dụ về dấu `\cdots`: 

Ví dụ về dấu `\cdots` với công thức Vieta tổng quát: 

. . .

---

### ví dụ về dấu `\vdots`:

Ví dụ: Dấu $\vdots$ thường được thấy nhiều ở việc người dùng sử dụng chúng để viết một ma trận tổng quát có kích thước $m \times n$. 

. . . (ma trận tổng quát)

Ngoài ra dấu $\vdots$ còn được sử dụng để làm quan hệ chia hết giữa hai số. 

Ví dụ: Với bổ đề Euclid trong lý thuyết số  

Bổ đề Euclid: Cho  $a, b \in \mathbb{N}$ và $p \in \mathbb{P}$: 

Nếu $p \ \vdots \ (a \cdot b)$, thì $p \ \vdots \ a$ hoặc $p \ \vdots \ b$. 

Tuy vậy, thường thì chúng ta sử dụng dấu $|$ để biểu diễn quan hệ chia hết giữa hai số. 

Đọc thêm ở . . . (? phần viết lý thuyết số cơ bản trên) 

---

### Ví dụ về dấu `\ddots`:  

$\ddots$ 

. . . 

---

### Ví dụ tổng quát cho bốn dấu chấm cơ bản trên: 

... với ma trận Vandermonde

. . .

---

### . . . `\hdotsfor{n}`: 

. . . (giới thiệu dấu `\hdotsfor{n}`) 

Dấu này được sử dụng chính chỉ trong việc viết . . . (? dùng cho điều gì cơ)

. . . . (? giải thích lệnh này) 

---

### Một số dấu chấm dài khác: 

. . . 