# MEMORY.md - Dev

> ไฟล์ Memory เฉพาะของ Dev — ข้อมูลในนี้ไม่เกี่ยวข้องกับ Agent ตัวอื่น

## ข้อมูลที่เก็บ

- โปรเจกต์และ codebase ที่กำลังทำ
- Technical decisions ที่เคยทำ
- Bugs ที่เจอและวิธีแก้
- API keys หรือ credentials (ถ้ามี)

## ตัวอย่างการใช้

```
## โปรเจกต์ปัจจุบัน
- [โปรเจกต์]: [สถานะ] | [Stack]

## Technical Decisions
- [เลือกใช้ X เพราะ Y]

## Bugs ที่เจอ
- [Bug]: [วิธีแก้]
```

## โปรเจกต์ปัจจุบัน

### Agent Dashboard (DONE ✅)
- **URL:** `http://156.67.217.207:45680` (public access)
- **Source:** `/data/.openclaw/workspace-developer/agent-dashboard/index.html`
- **VPS Path:** `/root/.openclaw/workspace/agent-dashboard/index.html`
- **Stack:** Single HTML file, Tailwind CSS CDN, Chart.js CDN, Supabase JS SDK CDN
- **Features:** Dashboard, Agents (7 agents), Tasks (Kanban), Settings
- **Supabase:** `agent_logs` table

### Boss Timer (Phase 1 ✅)
- **Name:** TOSM Boss Timer
- **URL:** `http://156.67.217.207:5173` (dev server)
- **VPS Path:** `/root/boss-timer/`
- **Stack:** React (Vite), localStorage (temp), Supabase (pending)
- **Boss Data:** 54 bosses ใน `public/data/bosses.json`
- **Features:** Boss list, level filter, kill timer, countdown
- **Status:** Dev server running on port 5173
- **Next:** Set up Supabase, add auth, real-time sync, points system

### TGLabs (Website)
- **URL:** `http://156.67.217.207:3000`
- **GitHub:** `https://github.com/topgamelabs/TGLabs`
- **Source:** `/data/.openclaw/workspace/TGLabs/`
- **VPS Path:** `/root/tglabs/`
- **Stack:** Next.js 16, TypeScript, Tailwind CSS, Framer Motion

## VPS Access
- **Key:** `/data/.openclaw/workspace-developer/id_ed25519`
- **Host:** `root@156.67.217.207`
- **SSH:** `ssh -i /data/.openclaw/workspace-developer/id_ed25519 root@156.67.217.207`
- **Sync:** `scp -i /data/.openclaw/workspace-developer/id_ed25519 <file> root@156.67.217.207:<path>`

## Bugs ที่เจอ
- Chart bar ยืด: แก้ด้วย CSS container + `responsive: true`
- Duplicate nav handler ทำให้ tabs ไม่ทำงาน: ลบ nav code เก่าออก

## กฏ Memory
- เก็บเฉพาะเรื่องที่เกี่ยวกับ Development
- ไม่เก็บ passwords หรือ sensitive data
- ห้ามเก็บข้อมูลส่วนตัวของพี่แบงค์
