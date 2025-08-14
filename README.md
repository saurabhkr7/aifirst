# AI-First Web App
🚀 **A reference implementation of an AI-ready web application** — built to serve both humans and AI agents equally well.  
This project demonstrates how to design APIs, metadata, and interactions so AI agents can seamlessly search, retrieve, and act on data without fragile scraping.

---

## **Why This Project?**
Most web apps today are designed only for human users.  
But in the near future, **AI agents will be primary consumers of web content** — making purchases, booking services, and retrieving data on behalf of humans.

This repo shows **how to make your app AI-friendly from day one**, with:
- Clear, structured, machine-readable APIs
- AI-specific metadata and schemas
- Dual delivery: HTML for humans, JSON for agents
- Agent-friendly authentication and actions

---

## **Features**
✅ `/ai-manifest.json` — machine-readable description of all AI endpoints  
✅ Content negotiation (`Accept` header) for HTML vs JSON responses  
✅ Self-describing API responses with schema references  
✅ Agent-friendly actions (`add_to_cart`, `checkout`, etc.)  
✅ AI-specific analytics tracking  
✅ Example AI agent scripts in **Python** and **JavaScript**  
✅ Human-friendly frontend (React + Tailwind)  

---

## **Architecture**
```
frontend/   → Human-facing UI (React)
backend/    → REST API + AI endpoints (Node.js + Express)
ai/         → Manifests, JSON Schemas, and AI agent examples
docs/       → AI manifest spec, API reference, guides
```

---

## **Tech Stack**
- **Backend**: Node.js + Express  
- **Frontend**: React + TailwindCSS  
- **Database**: PostgreSQL + Prisma ORM  
- **Auth**: JWT + API keys for agents  
- **Testing**: Jest + Supertest  
- **Container**: Docker Compose for local dev  

---

## **Getting Started**
### **1. Clone the repo**
```bash
git clone https://github.com/yourusername/ai-first-webapp.git
cd ai-first-webapp
```

### **2. Install dependencies**
```bash
npm install
```

### **3. Start backend**
```bash
cd backend
npm run dev
```

### **4. Start frontend**
```bash
cd frontend
npm run dev
```

---

## **Example AI Agent Workflow**
1. Fetch `/ai-manifest.json` to understand endpoints.  
2. Call `/search?q=shoes` with `Accept: application/json+agent`.  
3. Receive structured product list.  
4. POST `{ "product_id": "123" }` to `/cart`.  
5. Receive checkout link and confirmation.

---

## **Roadmap**
- [ ] Initial backend with `/search` + `/cart` endpoints  
- [ ] AI manifest spec + JSON schema  
- [ ] Example AI scripts (Python, Node.js)  
- [ ] Basic React frontend for humans  
- [ ] AI analytics tracking  
- [ ] Deploy demo app on Render/Vercel  

---

## **Contributing**
We welcome contributions!  
Check out:
- `docs/AI_MANIFEST_SPEC.md` for AI agent guidelines
- `docs/API_DESIGN.md` for endpoint conventions

---

## **License**
MIT License — free to use, modify, and share.

---

## **Live Demo**
🔗 Coming soon…  

---

If you’re interested in AI-first web design, join us in building the **future agent-friendly internet**.  
