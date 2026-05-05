# Skill Creator Web App - Setup Guide

## Quick Start (15 minutes)

### 1. Create Next.js Project
```bash
npx create-next-app@latest skill-creator --typescript --tailwind
cd skill-creator
```

### 2. Install Dependencies
```bash
npm install @anthropic-ai/sdk lucide-react
```

### 3. Environment Variables
Create `.env.local`:
```
ANTHROPIC_API_KEY=sk-ant-...
NEXT_PUBLIC_API_URL=http://localhost:3000
```

### 4. Copy Files to Project

**Create `lib/anthropic.ts`** - Use the anthropic-wrapper.ts content

**Create `pages/api/create-skill.ts`** - Use the api-routes.ts content

**Create `components/SkillCreator.tsx`** - Use the SkillCreatorComponent.tsx content

**Update `pages/index.tsx`**:
```tsx
import SkillCreator from '@/components/SkillCreator';

export default function Home() {
  return <SkillCreator />;
}
```

### 5. Run Development Server
```bash
npm run dev
```
Open http://localhost:3000

---

## Features Breakdown

### ✅ Current Features (Implemented)
- **Skill Draft Generation** - Create initial SKILL.md from requirements
- **Skill Testing** - Test skill against sample prompts
- **Skill Refinement** - Iteratively improve based on feedback
- **Description Optimization** - Improve triggering descriptions
- **Copy/Download** - Export skills as .md files
- **Chat Interface** - Intuitive multi-turn conversation

### 🚀 Optional Enhancements

#### 1. Persistent Storage (Database)
```typescript
// lib/storage.ts
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(url, key);

export async function saveSkill(userId: string, skill: {
  name: string;
  md: string;
  createdAt: Date;
  status: 'draft' | 'tested' | 'published';
}) {
  return supabase
    .from('skills')
    .insert([{ user_id: userId, ...skill }]);
}

export async function listUserSkills(userId: string) {
  return supabase
    .from('skills')
    .select('*')
    .eq('user_id', userId);
}
```

#### 2. Authentication (NextAuth.js)
```bash
npm install next-auth
```

```typescript
// pages/api/auth/[...nextauth].ts
import NextAuth from "next-auth"
import GoogleProvider from "next-auth/providers/google"

export default NextAuth({
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID || "",
      clientSecret: process.env.GOOGLE_CLIENT_SECRET || "",
    }),
  ],
})
```

#### 3. Team Collaboration
```typescript
// pages/api/share-skill.ts
export async function shareSkill(skillId: string, teamId: string) {
  // Share skill with entire team
  // Update DB with team access
}

export async function listTeamSkills(teamId: string) {
  // List all skills shared with team
}
```

#### 4. Skill Version Control
```typescript
// Track skill versions, compare changes, rollback if needed
interface SkillVersion {
  id: string;
  skillId: string;
  version: number;
  md: string;
  createdAt: Date;
  createdBy: string;
  changelog: string;
}
```

#### 5. Approval Workflow
```typescript
// For regulated environments - require approval before publishing
interface SkillApproval {
  id: string;
  skillId: string;
  status: 'pending' | 'approved' | 'rejected';
  requestedBy: string;
  approvedBy?: string;
  feedback?: string;
}
```

---

## Deployment Options

### Option A: Vercel (Easiest)
```bash
npm install -g vercel
vercel
# Follow prompts, add ANTHROPIC_API_KEY to environment
```

### Option B: AWS (Self-Hosted)
```bash
# Build for production
npm run build

# Deploy to EC2/ECS with Node.js
npm start
```

Nginx reverse proxy:
```nginx
server {
    listen 443 ssl;
    server_name skill-creator.company.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Option C: Docker (Any Infrastructure)
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["npm", "start"]
```

```bash
docker build -t skill-creator .
docker run -p 3000:3000 -e ANTHROPIC_API_KEY=sk-ant-... skill-creator
```

---

## API Reference

### POST /api/create-skill
**Request:**
```json
{
  "usecase": "Extract structured data from documents",
  "targetAudience": "Data engineers",
  "successCriteria": "Accurately extracts fields with >95% accuracy",
  "examples": "PDF invoices, contracts, forms"
}
```

**Response:**
```json
{
  "status": "draft",
  "skillMd": "---\nname: document-extractor\n...",
  "iterations": 1
}
```

### POST /api/test-skill
**Request:**
```json
{
  "skillMd": "---\nname: document-extractor\n...",
  "testPrompt": "Extract all line items from this invoice"
}
```

**Response:**
```json
{
  "status": "tested",
  "testResults": "✓ Successfully extracted...",
  "skillMd": "..."
}
```

### POST /api/refine-skill
**Request:**
```json
{
  "skillMd": "---\nname: document-extractor\n...",
  "feedback": "Should also handle tables",
  "testPrompt": "Extract data from tables"
}
```

**Response:**
```json
{
  "status": "refined",
  "skillMd": "---\nname: document-extractor\n...",
  "iterations": 2
}
```

---

## Customization Examples

### Add Email Notifications
```typescript
// pages/api/notify-team.ts
import nodemailer from 'nodemailer';

export async function notifyTeam(skillName: string, creatorEmail: string) {
  const transporter = nodemailer.createTransport({...});
  
  await transporter.sendMail({
    to: 'team@company.com',
    subject: `New skill created: ${skillName}`,
    html: `<p>Check out the new skill: ${skillName}</p>`
  });
}
```

### Add Rate Limiting
```typescript
// lib/rateLimit.ts
import Bottleneck from "bottleneck";

const limiter = new Bottleneck({
  maxConcurrent: 1,
  minTime: 1000 // 1 second between requests
});

export async function rateLimitedSkillCreation(input: any) {
  return limiter.schedule(() => generateSkillDraft(input));
}
```

### Add Skill Marketplace
```typescript
// pages/skills/marketplace.tsx
export async function getPublicSkills() {
  const { data } = await supabase
    .from('skills')
    .select('*')
    .eq('is_public', true)
    .order('downloads', { ascending: false });
  
  return data;
}
```

---

## Security Best Practices

1. **API Key Management**
   - Never commit .env.local
   - Use environment variable system for production
   - Rotate keys regularly

2. **Rate Limiting**
   - Limit requests per user per minute
   - Prevent abuse of Claude API calls

3. **Input Validation**
   - Validate all user inputs
   - Sanitize skill content before storing

4. **Access Control**
   - Require authentication for skill creation
   - Team-based permissions for sharing

5. **Audit Logging**
   ```typescript
   // Log all skill creation/updates
   await db.auditLog.create({
     action: 'skill_created',
     userId: user.id,
     skillName: skill.name,
     timestamp: new Date()
   });
   ```

---

## Troubleshooting

### "API key not found"
- Check `.env.local` has `ANTHROPIC_API_KEY`
- Ensure key starts with `sk-ant-`

### "Skill generation timeout"
- Increase `max_tokens` if needed
- Check network connectivity
- Verify Claude API status

### "Preview not showing"
- Clear browser cache
- Check browser console for errors
- Verify skillMd is not empty

---

## Next Steps

1. **Deploy to your infrastructure**
2. **Add team authentication**
3. **Connect to skill storage system**
4. **Set up skill approval workflow**
5. **Create skill marketplace/library**
6. **Add analytics/usage tracking**

Questions? Check [Anthropic documentation](https://docs.anthropic.com)
