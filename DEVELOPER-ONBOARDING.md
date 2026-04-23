# TGLabs Developer Onboarding Guide
## คู่มือสำหรับ Developer คนใหม่ — TopGame Thailand

---

## 📌 ภาพรวมโปรเจค

| หัวข้อ | รายละเอียด |
|---|---|
| **ชื่อ** | TGLabs (เดิมชื่อ MobiArena) |
| **เว็บไซต์** | https://topgameteam.com (กำลังพัฒนา) |
| **Repository** | https://github.com/topgamelabs/TGLabs |
| **Stack** | Next.js 16 (App Router), TypeScript, Tailwind CSS, Framer Motion |
| **Hosting** | VPS Ubuntu 8GB RAM at 156.67.217.207:3000 |
| **Deploy Path** | `/root/tglabs/` บน VPS |
| **Workspace Copy** | `/data/.openclaw/workspace/TGLabs/` |
| **สถานะ** | MVP ✅ (คะแนน 7/10) |

---

## 🎯 วิสัยทัศน์

เว็บรวมเทคนิคและข่าวสารเกมมือถือสำหรับเกมเมอร์ไทย
- **กลุ่มเป้าหมาย:** มือใหม่ / Rank Grinder / Casual Player
- **เกมหลัก:** ROV, MLBB, PUBG Mobile, Free Fire, Tree of Savior M
- **Design DNA:** Dark Mode, Minimal, Luxurious, Gaming Community vibe

---

## 🗂️ โครงสร้างโปรเจค

```
TGLabs/
├── content/                    # 📦 Game Data (JSON)
│   └── tos-m/                 # Tree of Savior M data
│       ├── fellows-db.json     # Fellow (companion) database
│       ├── fellows-db-full.json
│       ├── fellows-db-new.json
│       └── parse-fellows.js   # Parser script
│
├── src/
│   ├── app/                   # Next.js App Router
│   │   ├── page.tsx           # Home page
│   │   ├── layout.tsx         # Root layout
│   │   └── game/[slug]/       # Dynamic game pages
│   │       └── page.tsx
│   │
│   ├── components/
│   │   ├── nav/               # Navigation components
│   │   │   └── Navbar.tsx
│   │   ├── home/              # Home page components
│   │   │   ├── Hero.tsx
│   │   │   └── GameCards.tsx
│   │   ├── game/              # Game page components
│   │   │   ├── FellowsPanel.tsx    # ✅ ทำงานแล้ว
│   │   │   ├── KupolePanel.tsx     # ✅ ทำงานแล้ว
│   │   │   ├── TierPanel.tsx       # ✅ ทำงานแล้ว
│   │   │   ├── PatchPanel.tsx      # ✅ ทำงานแล้ว
│   │   │   ├── TipsPanel.tsx       # ✅ ทำงานแล้ว
│   │   │   ├── CharsPanel.tsx      # ⚠️ ยังไม่ได้ใช้
│   │   │   └── GamePage.tsx        # Game page wrapper
│   │   └── ui/                # Shared UI components
│   │
│   └── lib/                   # Utilities
│
├── public/                    # Static assets (banners, icons)
├── tailwind.config.ts         # ⚠️ MISSING — ต้องสร้างใหม่
├── next.config.ts
└── package.json
```

---

## 🎨 Design System (DNA)

| หัวข้อ | ค่า |
|---|---|
| **Background** | `#020305` |
| **Accent/Glow** | `#9d6fff` (purple) |
| **Style** | Dark Mode, Minimal, Luxurious |
| **Font Headline** | Georgia |
| **Font Body** | Sarabun |
| **Font Labels/Code** | Monospace |

---

## 📊 สถานะ Features

### ✅ ที่ทำงานแล้ว
- Hero section สวยงาม + Game cards
- Tier List (S/A/B/C) + Modal ดูรายละเอียด
- Patch Notes + Tips & Guides
- **Fellow Database** (ToS M) — ค้นหา, filter, sort ได้
- **Kupole Database** (ToS M) — คล้ายกัน
- Mobile responsive + Dark theme
- Framer Motion animations

### ❌ ที่ต้องแก้เร็วๆ นี้

| Priority | ปัญหา |
|---|---|
| 🔴 **Critical** | `tailwind.config.ts` หายไป — ต้องสร้างใหม่ |
| 🔴 **Critical** | Code duplication (Fellows modal ซ้ำ 2 ที่) |
| 🔴 **Critical** | ไม่มี banner image สำหรับ ROV, MLBB, PUBG, Free Fire |
| 🟡 **Medium** | ไม่มี SEO, Loading States, Error Boundaries |
| 🟡 **Medium** | Patch Notes + Tips ของ 4 เกมยัง Hardcoded |
| 🟢 **Low** | CharsPanel สร้างไว้แต่ไม่ได้ใช้ |

---

## 🔧 วิธีรันโปรเจค

### Local Development
```bash
cd /data/.openclaw/workspace/TGLabs
npm install
npm run dev
# ⚠️ Note: Dev server has Tailwind oxide issues
# If error: use npm run build && npm start instead
```

### Production (VPS)
```bash
cd /root/tglabs
git pull origin main
npm run build
npm start
# Website: http://156.67.217.207:3000
```

---

## 📋 Development Phases

### Phase 1 (1-2 วัน) — MVP Cleanup
1. ✅ Push git commits ขึ้น origin — **เสร็จแล้ว**
2. [ ] สร้าง `tailwind.config.ts`
3. [ ] แก้ Duplicate Fellows/Kupole Modal → extract เป็น shared component
4. [ ] ลบ CharsPanel ที่ไม่ได้ใช้

### Phase 2 (3-5 วัน) — Content Expansion
5. [ ] เพิ่ม banner images สำหรับทุกเกม
6. [ ] สร้าง data pipeline สำหรับ patch notes ของทุกเกม
7. [ ] Implement pagination

### Phase 3 (1-2 สัปดาห์) — Scale
8. [ ] แยก Game data ออกจาก hardcoded
9. [ ] เพิ่ม API routes
10. [ ] เพิ่ม Error Boundaries + Loading States
11. [ ] SEO optimization

---

## 📁 Database & Data Management

### Google Sheets Source
- **URL:** https://docs.google.com/spreadsheets/d/1rvPMfWew4v1P_HAfhsCXs-q_2srBDH6uv8TcKtMe2mA
- **Tab:** Fellow (character/companion data for Tree of Savior M)

### Current Data Files
```
content/tos-m/
├── fellows-db.json       # Partial data (2 characters)
├── fellows-db-full.json  # Full data
├── fellows-db-new.json   # New/updated data
└── parse-fellows.js     # Parser script
```

### Data Update Workflow
1. Export CSV from Google Sheets
2. Run parser: `node parse-fellows.js`
3. Commit & push to GitHub
4. Pull on VPS & rebuild

### Future: Google Sheets Integration
CEO (พี่แบงค์) ต้องการให้ data อยู่ใน Google Sheets เพื่อจะได้แก้ไขง่าย
- Plan: JSON files first, scale to SQLite later
- Consider: Google Sheets API integration

---

## 👥 Team Structure

| ชื่อ | บทบาท | Channel |
|---|---|---|
| 👑 พี่แบงค์ (CEO) | Decisions, Direction | — |
| 🦐 กุ้ง (Coordinator) | Orchestrates agents, Main assistant | #general |
| 🎨 Designer | UI/UX, Design System | #designer |
| 💻 Developer (คุณ) | Coding, Database | #developer |
| 📝 Editor | Content Quality | #editor |
| 🔍 SEO Specialist | On-page SEO | #seo |
| 📱 Social | Social Media | #social |
| 🗺️ Planner | Content Planning | #planner |

---

## 🔗 Useful Links

- **GitHub Repo:** https://github.com/topgamelabs/TGLabs
- **VPS:** 156.67.217.207:3000
- **Google Sheets (Data Source):** https://docs.google.com/spreadsheets/d/1rvPMfWew4v1P_HAfhsCXs-q_2srBDH6uv8TcKtMe2mA
- **Discord Channels:**
  - #general (กุ้ง + ประสานงาน)
  - #planner → #writer → #editor → #seo → #social
  - #developer (Development tasks)
  - #designer (Design tasks)

---

## ⚠️ Important Notes

1. **Git Workflow:**
   - Branch: `main` (protected)
   - ก่อน push: `git pull origin main` เสมอ
   - Commit message: ชัดเจน, อธิบายว่าทำอะไร

2. **VPS Access:**
   - SSH: `root@156.67.217.207`
   - Path: `/root/tglabs/`
   - Port: 3000

3. **Design Confirm:**
   - ก่อน implement design ใหม่ → confirm กับ Designer ก่อนเสมอ

4. **Mobile-First:**
   - ทุก feature ต้อง test บน mobile ก่อน
   - Priority: Page Speed > Animation > Visual Effect

---

## 🚀 Quick Start Checklist

- [ ] Clone repo: `git clone https://github.com/topgamelabs/TGLabs`
- [ ] อ่าน Design DNA
- [ ] Run `npm install` && `npm run dev`
- [ ] เปิด http://localhost:3000 ดูว่ารันได้ไหม
- [ ] ดูโครงสร้าง components ที่ `src/components/game/`
- [ ] ดู data files ที่ `content/tos-m/`
- [ ] ติดต่อกุ้ง (🦐) ผ่าน #general ถ้ามีคำถาม

---

**สร้างโดย:** กุ้ง 🦐  
**วันที่:** 3 เมษายน 2569  
**อัปเดต:** 2026-04-03
