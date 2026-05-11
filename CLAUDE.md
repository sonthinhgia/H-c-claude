# CLAUDE.md — Tài liệu Dự án Giao diện Web

## 1. Tổng quan dự án

Dự án xây dựng các trang giao diện người dùng (UI) cho hệ thống xác thực (authentication) và các trang cơ bản, sử dụng **Dark Theme** sang trọng với **Tailwind CSS** và **Lucide Icons**. Tất cả nội dung hiển thị bằng **Tiếng Việt 100%**.

---

## 2. Danh sách trang hiện có

| File | Mục đích | Liên kết đến |
|---|---|---|
| `login.html` | Trang đăng nhập tài khoản | `register.html` |
| `register.html` | Trang tạo tài khoản mới | `login.html` |

### 2.1. login.html

**Mục đích:** Xác thực người dùng đã có tài khoản.

**Các thành phần:**
- Logo + tiêu đề "Đăng nhập"
- Field Email (Lucide `mail` icon)
- Field Mật khẩu (Lucide `lock` icon + toggle `eye`/`eye-off`)
- Checkbox "Ghi nhớ đăng nhập" + link "Quên mật khẩu?"
- Nút CTA "Đăng nhập" (màu Primary `#DF6B33`)
- Divider "Hoặc đăng nhập bằng"
- Nút Social: Google (SVG logo), GitHub, Facebook
- Link chuyển sang `register.html`

**Kết quả:** Giao diện đăng nhập hoàn chỉnh, responsive, glassmorphism card, đầy đủ UX states.

---

### 2.2. register.html

**Mục đích:** Cho phép người dùng mới tạo tài khoản.

**Các thành phần:**
- Logo + tiêu đề "Tạo tài khoản"
- Field Họ và tên (Lucide `user` icon) — validate ≥ 2 ký tự
- Field Email (Lucide `mail` icon) — validate định dạng email
- Field Mật khẩu (Lucide `lock` icon + toggle) — validate ≥ 8 ký tự + thanh đo độ mạnh
- Field Xác nhận mật khẩu (Lucide `shield-check` icon + toggle) — validate khớp mật khẩu
- Checkbox "Đồng ý điều khoản & chính sách bảo mật"
- Nút CTA "Tạo tài khoản"
- Divider "Hoặc đăng ký bằng"
- Nút Social: Google, GitHub, Facebook
- Link chuyển về `login.html`

**Kết quả:** Form đăng ký có validation inline thời gian thực, thanh đo độ mạnh mật khẩu 4 cấp, thông báo lỗi rõ ràng bằng tiếng Việt.

---

## 3. Design System — Quy tắc thiết kế chung

Mọi trang trong dự án **phải tuân thủ** các quy tắc sau để đảm bảo tính nhất quán.

### 3.1. Tech Stack

| Thành phần | Công nghệ | Ghi chú |
|---|---|---|
| Markup | HTML5 | `lang="vi"`, đầy đủ semantic tags |
| Styling | Tailwind CSS CDN | `https://cdn.tailwindcss.com` |
| Icons | Lucide Icons CDN | `https://unpkg.com/lucide@latest/dist/umd/lucide.min.js` |
| Fonts | Google Fonts | Poppins + Inter |

### 3.2. Bảng màu (Color Palette)

```
Background chính : #090A14   → nền toàn trang
Primary / CTA    : #DF6B33   → nút chính, link nhấn, focus ring
Surface / Card   : #1A1B26   → nền card (glassmorphism)
Border           : #374151   → viền input, divider
Text chính       : #FFFFFF
Text phụ         : #9CA3AF   → placeholder, hint, label phụ
Text lỗi         : #EF4444 / #F87171
Text thành công  : #22C55E
```

Cấu hình Tailwind extend tối thiểu cho mỗi trang:

```js
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: '#DF6B33',
                'bg-main': '#090A14',
                surface: '#1A1B26',
            },
            fontFamily: {
                poppins: ['Poppins', 'sans-serif'],
                inter:   ['Inter',   'sans-serif'],
            }
        }
    }
}
```

### 3.3. Typography

| Vai trò | Font | Weight | Dùng cho |
|---|---|---|---|
| Heading / Brand | Poppins | 700 / 800 | `<h1>`, nút CTA |
| Body / Label | Inter | 400 / 500 | Text thường, label, placeholder |

Google Fonts import bắt buộc:
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Poppins:wght@700;800&display=swap" rel="stylesheet">
```

### 3.4. Card / Container

Mọi trang sử dụng **một Card glassmorphism duy nhất** căn giữa màn hình:

```css
.glass-card {
    background: rgba(26, 27, 38, 0.92);
    backdrop-filter: blur(24px);
    -webkit-backdrop-filter: blur(24px);
    border: 1px solid rgba(55, 65, 81, 0.55);
}
```

Tailwind classes trên Card: `w-full max-w-md rounded-2xl p-6 md:p-8 shadow-2xl`

### 3.5. Background Decoration

Ba vùng glow cam đặt ở 3 góc màn hình (`fixed`, `pointer-events-none`):

```html
<div class="fixed inset-0 pointer-events-none" aria-hidden="true">
    <div class="absolute -top-40 -right-40 w-[500px] h-[500px] rounded-full"
         style="background: radial-gradient(circle, rgba(223,107,51,0.14) 0%, transparent 70%);"></div>
    <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[900px] h-[900px] rounded-full"
         style="background: radial-gradient(circle, rgba(223,107,51,0.04) 0%, transparent 65%);"></div>
    <div class="absolute -bottom-56 -left-56 w-[600px] h-[600px] rounded-full"
         style="background: radial-gradient(circle, rgba(223,107,51,0.08) 0%, transparent 70%);"></div>
</div>
```

### 3.6. Input Fields

Class `.input-field` áp dụng cho mọi `<input>`:

```css
.input-field {
    background-color: rgba(31, 41, 55, 0.55);
    border: 1px solid #374151;
    color: #ffffff;
    border-radius: 0.5rem;
    padding: 0.75rem 1rem;
    font-size: 0.875rem;
    transition: border-color 0.2s, box-shadow 0.2s;
}
.input-field:focus {
    outline: none;
    border-color: #DF6B33;
    box-shadow: 0 0 0 1px #DF6B33;
}
.input-field.is-error   { border-color: #EF4444; box-shadow: 0 0 0 1px #EF4444; }
.input-field.is-success { border-color: #22C55E; box-shadow: 0 0 0 1px #22C55E; }
```

Mỗi input phải có:
- **Label** (Inter 500, text-sm) đặt phía trên
- **Lucide icon** bên trái (`.input-icon`, 16×16px, màu `#9CA3AF`)
- **Placeholder** tiếng Việt gợi ý định dạng

### 3.7. Lucide Icons — Quy ước sử dụng

```html
<!-- Cách khai báo -->
<i data-lucide="mail" style="width:16px;height:16px;"></i>

<!-- Khởi tạo (cuối body, sau khi load CDN) -->
<script src="https://unpkg.com/lucide@latest/dist/umd/lucide.min.js"></script>
<script>lucide.createIcons();</script>
```

| Context | Icon | Màu mặc định |
|---|---|---|
| Icon trong input | 16×16px | `#9CA3AF` |
| Icon trên social button | 18×18px | `#ffffff` (Facebook: `#1877F2`) |
| Icon password toggle | 16×16px | `#9CA3AF`, hover → `#DF6B33` |

### 3.8. Buttons

**CTA Button (nút chính):**
```css
background-color: #DF6B33;
font-family: 'Poppins', sans-serif; font-weight: 700;
width: 100%; padding: 0.75rem 1rem; border-radius: 0.5rem;
transition: filter 0.2s, box-shadow 0.2s, transform 0.1s;
```
- Hover: `filter: brightness(1.13)` + `box-shadow: 0 6px 24px rgba(223,107,51,0.45)`
- Active: `transform: scale(0.97)`

**Social Buttons:**
```css
background-color: #1F2937; border: 1px solid #374151; color: #ffffff;
border-radius: 0.5rem; font-size: 0.875rem;
```
- Hover: `background-color: #374151`
- Active: `transform: scale(0.97)`

### 3.9. Responsive Design

| Breakpoint | Hành vi |
|---|---|
| Mobile (`< 768px`) | Card full-width, `p-6`, `rounded-2xl` |
| Tablet (`md: ≥ 768px`) | Card `max-w-md`, căn giữa, `p-8` |
| Desktop (`lg: ≥ 1024px`) | Giữ nguyên tỉ lệ tablet |

Body wrapper: `min-h-screen flex items-center justify-center p-4`

### 3.10. Ràng buộc nhập liệu (Validation)

Áp dụng **inline validation** (validate ngay khi người dùng gõ):

| Trường | Quy tắc |
|---|---|
| Họ và tên | Tối thiểu 2 ký tự |
| Email | Regex `^[^\s@]+@[^\s@]+\.[^\s@]+$` |
| Mật khẩu | Tối thiểu 8 ký tự |
| Xác nhận mật khẩu | Phải khớp với mật khẩu |
| Checkbox điều khoản | Bắt buộc tick trước khi submit |

Hiển thị lỗi: Class `.field-error` (ẩn mặc định, thêm `.visible` khi sai), màu `#F87171`.

### 3.11. Điều hướng giữa các trang

Mọi trang phải có **link chuyển đổi** đến trang liên quan ở cuối card:

```
login.html    → link "Đăng ký ngay"   → register.html
register.html → link "Đăng nhập ngay" → login.html
```

Dùng `<a href="[tên-file].html">` với màu `#DF6B33` và `hover:underline`.

---

## 4. Hướng dẫn tạo trang mới

Khi thêm trang mới (ví dụ: quên mật khẩu, đổi mật khẩu, xác thực OTP...), **bắt buộc** tuân thủ:

1. Copy cấu trúc HTML header (meta, Google Fonts, Tailwind CDN, Tailwind config) từ trang hiện có.
2. Dùng cùng CSS classes: `.glass-card`, `.input-field`, `.cta-btn`, `.social-btn`, `.input-icon`, `.eye-btn`.
3. Đặt background decoration 3 vùng glow cam.
4. Thêm Lucide CDN cuối body và gọi `lucide.createIcons()`.
5. Mọi văn bản hiển thị phải bằng **Tiếng Việt**.
6. Thêm link điều hướng đến các trang liên quan.
7. Cập nhật bảng "Danh sách trang" ở mục 2 của tài liệu này.

---

## 5. Cấu trúc thư mục

```
e:\code claude\
├── login.html       ← Trang đăng nhập
├── register.html    ← Trang đăng ký
└── CLAUDE.md        ← Tài liệu này
```
