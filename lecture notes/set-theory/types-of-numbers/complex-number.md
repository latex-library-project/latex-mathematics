---
title: Số phức
---

## Bài học:

### Ý thứ . . . : Định nghĩa về số phức: 

Tập số phức: $\mathbb{C}$ 

```tex
\mathbb{C}
```

### Ý thứ . . . : Viết dạng cơ bản của số phức

Dạng cơ bản của số phức: 

$$
z = a + bi
$$

Liên hợp phức: 

$$
\bar{z} = a - bi
$$

Viết tính chất cộng hai số phức liên hợp 

$\overline{z_1} + \overline{z_2} = \overline{z_1 + z_2}$


Nếu sử dụng lệnh `\bar` trên: 

$\bar{z_1} + \bar{z_2} = \bar{z_1 + z_2}$

thì chúng sẽ không phủ hết . . . : 

Để viết dấu . . . trên ta sẽ sử dụng lệnh 

```tex 
\overline{}
```

để thay cho lệnh `\bar` trên. 

Áp dụng điều này  . . . ta được

```tex 
\overline{z_1} + \overline{z_2} = \overline{z_1 + z_2} 
```

---

### Ý thứ . . . : Kết hợp các bài học trước

#### Ý thứ . . . chấm một: Mũ 

Mũ hai số phức dạng lượng giác 

$$z\cdot z = z^2 = [r \cdot (\cos(\phi) + i\sin(\phi))]^2 = r^2 \cdot (\cos(\phi)^2 + 2 \cdot \cos(\phi) \cdot i\sin(\phi) + (i\sin(\phi)^2) = r^2 \cdot (\cos(2\phi) + i \sin(2\phi))$$

```tex
\[
z\cdot z 
= z^2 
= [r \cdot (\cos(\phi) + i\sin(\phi))]^2 
= r^2 \cdot (\cos(\phi)^2 + 2 \cdot \cos(\phi) \cdot i\sin(\phi) + (i\sin(\phi)^2) 
= r^2 \cdot (\cos(2\phi) + i \sin(2\phi))
\]
```

Mũ $n$ số phức dạng lượng giác 

$\underbrace{z \cdot z \cdot \ldots \cdot z}_{n} = z^n = [r \cdot (\cos(\phi) + i\sin(\phi))]^n = r^n \cdot [\cos(n \phi) + i \sin (n \phi)]$

Công thức này còn được gọi là công thức De Moivre dùng để nâng một số phức dưới dạng lượng giác lên lũy thừa bậc $n$ một cách nhanh chóng.

```tex
\underbrace{z \cdot z \cdot \ldots \cdot z}_{n} 
= z^n 
= [r \cdot (\cos(\phi) + i\sin(\phi))]^n 
= r^n \cdot [\cos(n \phi) + i \sin (n \phi)]
```

---

#### Ý thứ hai chấm . . . : Căn bậc $n$ của số phức 

$$
\sqrt[n]{z} = \sqrt[n]{r} \left[\cos\left(\frac{a}{n} + \frac{k2\pi}{n}\right) + i\sin\left(\frac{a}{n} + \frac{k2\pi}{n}\right) \right], \ k = \{1, 2, \dots, n\}
$$

```tex
\sqrt[n]{z} = \sqrt[n]{r} . . .
```