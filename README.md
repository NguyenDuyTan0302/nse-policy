# nse-policy

Static pages cho **NSE — NewSkyExpress** iOS app:
- `index.html` — landing / marketing page
- `privacy.html` — privacy policy (vi + en)

Hosted free trên GitHub Pages.

## Setup GitHub Pages (1 lần, ~3 phút)

1. Tạo public repo trên GitHub tên `nse-policy` (hoặc tên khác bạn thích)
2. Push folder này lên repo
3. Repo settings → **Pages** → Source: `Deploy from a branch` → Branch: `main` / `/` (root) → Save
4. Đợi 1-2 phút build → URL active:
   - `https://<username>.github.io/nse-policy/`
   - `https://<username>.github.io/nse-policy/privacy.html`

## Push lần đầu

```bash
cd /Users/Shared/Source2026/nse-policy
git init
git add .
git commit -m "Initial: landing + privacy policy for NSE"
git branch -M main
git remote add origin https://github.com/<your-username>/nse-policy.git
git push -u origin main
```

Sau đó enable Pages trong Settings → Pages tab.
