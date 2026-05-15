---
name: landing-page-generator
description: Tạo landing page hoàn chỉnh từ template có sẵn — hỏi topic, màu chủ đạo, nguồn ảnh trước khi code
metadata:
  type: skill
---

# Landing Page Generator

## Mục đích
Tạo landing page hoàn chỉnh từ cấu trúc và pattern đã được đúc kết. Mỗi lần tạo project mới, hỏi 3 thông tin cốt lõi trước khi bắt đầu.

---

## Bước 1 — Thu thập thông tin (BẮT BUỘC)

Trước khi viết bất kỳ dòng code nào, hỏi user:

### 1. Chủ đề / Topic của landing page
> "Chủ đề landing page lần này là gì? (VD: khóa học AI, sản phẩm SaaS, sự kiện, dịch vụ...)"

Ghi lại: tên sản phẩm, tagline, mô tả ngắn, đối tượng target, benefit chính.

### 2. Màu sắc chủ đạo (Primary Color)
> "Màu chủ đạo (primary color) là gì? Nếu chưa có, tôi đề xuất dùng mã hex."

Default: `#DF6B33` (cam nâu — chuyển thành complementary color nếu user chọn màu khác).

Lưu ý: cần chọn thêm:
- **Secondary / Muted** — màu chữ phụ (default `#A0A0B0`)
- **Background chính** — (default `#090A14`)
- **Background card** — (default `#13141F`)
- **Border** — (default `#1F2030`)

### 3. Nguồn hình ảnh
> "Hình ảnh / icon lấy từ nguồn nào?"
- **Icons**: Lucide (`https://unpkg.com/lucide@latest`) — pattern trong file mẫu
- **Images**: CDN nào? (Unsplash, Pexels, ảnh local trong `/assets`)?
- **Illustrations**: SVG tự vẽ, hoặc dùng `https://storyset.illustrations/`?

---

## Bước 2 — Cấu trúc Landing Page chuẩn

### Thứ tự các section (theo index.html mẫu)

```
1. NAVIGATION      — Navbar cố định, scroll effect, mobile menu
2. HERO            — Headline + subheadline + CTA buttons + price badge + visual + stats bar
3. PROBLEM         — 4 cards vấn đề pain points
4. SOLUTION        — 6 cards giải pháp / features
5. AUDIENCE        — 4 cards đối tượng target
6. CURRICULUM      — Timeline 8 buổi (hoặc 4-6 steps tùy project)
7. SOCIAL PROOF    — Highlight project + quote + stats
8. CTA + FORM      — Form đăng ký / liên hệ + hotline
9. FAQ             — Accordion 5-6 câu hỏi
10. FOOTER         — Brand + contact + social + newsletter
```

### Tailwind Config (luôn dùng)

```js
tailwind.config = {
  theme: {
    extend: {
      colors: {
        bg: '[PRIMARY_BG]',
        'bg-card': '[CARD_BG]',
        'border-color': '[BORDER_COLOR]',
        primary: '[PRIMARY_COLOR]',
        'primary-hover': '[DARKER_PRIMARY]',
        'text-main': '#FFFFFF',
        'text-muted': '[MUTED_COLOR]',
        'footer-bg': '[DARKER_BG]',
      },
      fontFamily: {
        heading: ['"Plus Jakarta Sans"', 'sans-serif'],
        body: ['Inter', 'sans-serif'],
      },
    }
  }
}
```

### CSS Utilities chuẩn

```css
/* Gradient text */
.gradient-text {
  background: linear-gradient(135deg, [PRIMARY_COLOR], [LIGHTER_TINT]);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Glow box */
.glow-box {
  box-shadow: 0 0 80px rgba([PRIMARY_RGB], 0.3);
}

/* Scroll reveal */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Nav scroll effect */
.nav-scrolled {
  background: rgba([PRIMARY_BG], 0.98) !important;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
}

/* Card hover */
.card-hover {
  transition: border-color 0.3s ease, transform 0.3s ease, box-shadow 0.3s ease;
}
.card-hover:hover {
  border-color: [PRIMARY_COLOR];
  transform: translateY(-4px);
  box-shadow: 0 8px 30px rgba([PRIMARY_RGB], 0.15);
}

/* FAQ accordion */
details[open] summary .chevron {
  transform: rotate(180deg);
}
.faq-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease, opacity 0.3s ease;
  opacity: 0;
}
details[open] .faq-content {
  max-height: 500px;
  opacity: 1;
}
```

---

## Bước 3 — Các Component Template

### Navbar
- Logo bên trái (text logo hoặc SVG)
- Menu links giữa (desktop: flex, mobile: hamburger)
- CTA button bên phải (desktop)
- `backdrop-filter: blur(12px)` + background rgba mờ
- Scroll effect: thêm `.nav-scrolled` khi `window.pageYOffset > 50`

### Hero Section
```
- Badge (khai giảng, sắp ra mắt...)
- H1 với gradient-text
- Subtitle (mô tả ngắn 1-2 dòng)
- 2 buttons: primary CTA + secondary outline
- Price display: giá gốc gạch ngang + giá sale + tag giảm giá
- Visual bên phải: icon/illustration trong glow-box
- Stats bar: 3 cột (tiết học, buổi, deploy...)
```

### Card Grid (Problem / Solution / Audience)
- Grid: `grid-cols-2` (mobile) → `gap-4 lg:gap-6`
- Card: `bg-card`, `border: 1px solid border-color`, `rounded-xl`, `card-hover`
- Icon: `w-12 h-12` hoặc `w-14 h-14`, rounded-xl/2xl, bg rgba(primary, 0.15), icon màu primary

### Timeline (Curriculum)
- Vertical line: gradient từ primary → transparent
- Mỗi item: circle number (`w-12 h-12 rounded-full`) + content
- Tag pill: `px-2 py-0.5 rounded-full text-xs` với số tiết

### CTA Form
- Inputs: `bg-card`, `border-1 border-color`, `rounded-xl`, text-white
- Validation: border đỏ + thông báo lỗi khi blur
- Submit: primary button, full width
- Success state: ẩn form, hiện thông báo thành công
- Divider "hoặc" + phương thức liên hệ thay thế

### FAQ Accordion
- Dùng `<details>` + `<summary>` (không cần JS)
- Chevron icon xoay 180deg khi open
- `faq-content` div với max-height transition

### Footer
- 4 columns: Brand | Contact | Social | Newsletter
- Newsletter: email input + button inline
- Border top divider
- Copyright

---

## Bước 4 — JavaScript Utilities chuẩn

### 1. Lucide icons init
```js
document.addEventListener('DOMContentLoaded', () => {
  lucide.createIcons();
});
```

### 2. Mobile menu toggle
- Toggle `.open` class
- Swap menu/x icon
- Đóng menu khi click link

### 3. Navbar scroll effect
```js
window.addEventListener('scroll', () => {
  navbar.classList.toggle('nav-scrolled', window.pageYOffset > 50);
}, { passive: true });
```

### 4. Scroll reveal (IntersectionObserver)
- `.reveal` elements fade + slide up khi vào viewport
- `threshold: 0.1`, stagger delay `index * 80ms`
- Unobserve sau khi animate

### 5. Counter animation
- `data-target` + `data-suffix` attributes
- Ease out cubic, duration 1500ms
- Trigger khi counter vào viewport (threshold 0.5)

### 6. Form validation
- Real-time: validate on blur
- Submit: full validation
- `showError(inputId, show)` helper — toggle error message + red border
- Email regex: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
- Phone regex (VN): `/^0\d{9,10}$/` (optional field)

### 7. Newsletter form
- Single email field, validate + show success + auto-hide

---

## Bước 5 — Checklist trước khi xong

- [ ] Responsive: mobile / tablet / desktop (dùng `lg:` breakpoints)
- [ ] Tailwind config đúng màu user chọn
- [ ] Form validation hoạt động (test thử từng field)
- [ ] Mobile menu đóng khi click link
- [ ] Scroll reveal animate đúng
- [ ] Counter numbers chạy animation
- [ ] FAQ accordion mở/đóng mượt
- [ ] Navbar có scroll effect
- [ ] Hotline / email links đúng
- [ ] OG meta tags cho social sharing
- [ ] `aria-label`, `aria-required`, `role="alert"` đầy đủ
- [ ] Scrollbar custom style
- [ ] Icon Lucide init sau khi DOM load
- [ ] Favicon + theme-color meta

---

## Biến số thay đổi theo từng project

| Biến | Ví dụ từ index.html |
|-------|---------------------|
| `[TOPIC]` | Khóa học Claude Code |
| `[TAGLINE]` | Xây dựng ứng dụng với AI |
| `[DESCRIPTION]` | 16 tiết thực chiến, deploy thực tế |
| `[PRIMARY_COLOR]` | `#DF6B33` |
| `[PRIMARY_HOVER]` | `#C55A28` (tối hơn ~15%) |
| `[LIGHT_TINT]` | `#F4A261` (gradient text) |
| `[MUTED_COLOR]` | `#A0A0B0` |
| `[BG_MAIN]` | `#090A14` |
| `[BG_CARD]` | `#13141F` |
| `[BG_FOOTER]` | `#050610` |
| `[BORDER]` | `#1F2030` |
| `[PRIMARY_RGB]` | `223, 107, 51` (cho box-shadow rgba) |
| `[LOGO]` | Claude Code |
| `[CTA_TEXT]` | Đăng Ký Ngay |
| `[PRICE_ORIGINAL]` | 5.000.000đ |
| `[PRICE_SALE]` | 3.500.000đ |
| `[DISCOUNT]` | Giảm 30% |
| `[SECTIONS_COUNT]` | 8 buổi / 16 tiết / 1 deploy |
| `[SITE_NAME]` | Softech Aptech Đà Nẵng |
| `[HOTLINE]` | 0236.3.779.779 |
| `[EMAIL]` | info@softech.vn |
| `[ADDRESS]` | 24 Lê Thánh Tôn, Đà Nẵng |
| `[BADGE]` | Khai giảng tháng 6/2026 |
| `[TIMELINE_ITEMS]` | 8 buổi xây dựng từ Firebase → Frontend → Vercel |
| `[FAQ_COUNT]` | 5-6 câu |
