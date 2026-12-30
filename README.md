# Thi Nào TOEIC — Website (GitHub Pages)

Repository này tách biệt hoàn toàn khỏi mã nguồn iOS (`thinaotoeic/`), chứa các trang tĩnh cho **GitHub Pages** và **App Store Connect**:

- `/` — Trang giới thiệu ứng dụng
- `/support/` — Hỗ trợ & FAQ (Support URL)
- `/privacy/` — Chính sách quyền riêng tư song ngữ Việt + tóm tắt Anh (Privacy Policy URL)
- `/terms/` — Điều khoản sử dụng

## Xem thử trên máy

```bash
python3 -m http.server 8080
```
Mở `http://127.0.0.1:8080/`.

## Xuất bản lên GitHub Pages

```bash
git push -u origin main
```

Sau khi push, vào **GitHub Repo → Settings → Pages → Source**, chọn **GitHub Actions** (workflow có sẵn trong `.github/workflows/pages.yml`).

### URL điền vào App Store Connect
- **Marketing URL:** `https://app-works-247.github.io/thinaotoeic-web/`
- **Support URL:** `https://app-works-247.github.io/thinaotoeic-web/support/`
- **Privacy Policy URL:** `https://app-works-247.github.io/thinaotoeic-web/privacy/`
