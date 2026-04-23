# TOOLS.md - Dev

## Development Stack (ฟรี)

### Core
- **React** — UI framework
- **JavaScript (ES6+)** — ภาษาหลัก
- **HTML5 / CSS3** — markup และ styling
- **Vite** — build tool (เร็วกว่า webpack)

### Styling
- **Tailwind CSS** — utility-first CSS (ฟรี)
- **Styled Components** — CSS-in-JS
- **Framer Motion** — animation (free tier)

### Data / API
- **Google Sheets API** — จัดการข้อมูลเกม (ฟรี)
- **REST API** — เชื่อมต่อ API ภายนอก
- **JSONbin** — free JSON storage

### Hosting (ฟรี)
- **Vercel** — deploy React apps
- **Netlify** — deploy static sites
- **GitHub Pages** — free hosting

### Code Quality
- **ESLint** — linting
- **Prettier** — formatting
- **Husky** — git hooks

### API Alternatives (Free)

| ต้องการ | ใช้แทน (เสียเงิน) | ใช้ตัวนี้ (ฟรี) |
|---|---|---|
| Database | Airtable | Google Sheets API |
| Auth | Firebase (paid) | Custom JWT + JSONbin |
| CMS | Contentful | Google Sheets |
| Hosting | Paid VPS | Vercel / Netlify |

## Performance Checklist

- [ ] Lazy Load images
- [ ] Code splitting
- [ ] Cache API responses
- [ ] Loading states
- [ ] Error boundaries
- [ ] Mobile-first responsive

## Output Format

```javascript
// ทุก component ควรมี:
/**
 * Component Name
 * @description คำอธิบายสั้นๆ
 * @param {props} - รับอะไรบ้าง
 */

// Loading state
// Error handling
// Cache strategy
```
