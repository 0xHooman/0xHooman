<h1 align="center">Suryanshu Yadav</h1>

<p align="center">
  <b>Applied AI Engineer · Agentic AI &amp; LLM Systems · Full-Stack</b><br/>
  Founding Engineer at Adsdial Private Limited, building <a href="https://connectdial.com">ConnectDial</a> and <a href="https://adsdial.com">AdsDial</a>
</p>

<p align="center">
  <a href="https://linkedin.com/in/suryanshu-yadav"><img src="https://img.shields.io/badge/LinkedIn-suryanshu--yadav-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:suryanshuyadav666@gmail.com"><img src="https://img.shields.io/badge/Email-suryanshuyadav666%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://connectdial.com"><img src="https://img.shields.io/badge/ConnectDial-AI%20WhatsApp%20CRM-25D366?style=flat&logo=whatsapp&logoColor=white" alt="ConnectDial"/></a>
  <a href="https://adsdial.com"><img src="https://img.shields.io/badge/AdsDial-Ad%20Production%20ERP-1F6FEB?style=flat" alt="AdsDial"/></a>
  <img src="https://img.shields.io/badge/Based%20in-India-FF9933?style=flat" alt="India"/>
</p>

---

## About me

I build AI products that run real businesses, not demos. I'm the founding engineer behind two live multi-tenant SaaS platforms, and I own them end to end: architecture, backend, web, mobile, infrastructure and the AI layer on top.

My focus is **agentic AI in production**: agents that take actions through tools, understand images and voice notes, remember each customer, hand off to a human at the right moment, and stay within budget.

- 🤖 Built an autonomous **WhatsApp sales agent** and in-app assistant (~17,000 lines) on Anthropic, OpenAI and Google models
- 📈 These platforms have **processed US$18,000 in three months** and handle **200–300 inbound leads a day**
- 🧠 I care about the unglamorous parts: prompt caching, cost per reply, tenant isolation, idempotency, and rolling back safely
- 🎓 MCA (2024–2026) · BCA (2021–2024)

## What I've built

> The product code lives in private company repositories, so it shows on my contribution graph rather than here. The case studies below explain what I built, and the open-source repos show how I write code.

| Product | What it is | My role |
|---|---|---|
| [**ConnectDial**](https://github.com/0xHooman/connectdial) · [connectdial.com](https://connectdial.com) | AI WhatsApp CRM: autonomous sales agent, multimodal understanding, natural-language analytics, calling, campaigns. Live on Google Play. | Architected and built it end to end |
| [**AdsDial**](https://github.com/0xHooman/adsdial) · [adsdial.com](https://adsdial.com) | ERP and creator platform for an ad-production agency: order-to-delivery workflow, payments and payouts, payroll, LLM project copilot | Owned the Go backend, Next.js web and React Native app |
| **Osenro** · [osenro.com](https://osenro.com) | Laboratory operating system: multi-centre workflows, barcoded samples, analyzer integration, signed PDF reports with QR verification | Independent project |

## Open source

Production-tested pieces extracted from these platforms, each rewritten to stand alone, with tests:

| | Repo | Why it's interesting |
|---|---|---|
| 🧠 | [**safe-text-to-sql**](https://github.com/0xHooman/safe-text-to-sql) | Lets an LLM query a multi-tenant Postgres DB without writing data or crossing tenants: CTE shadowing, nulled secret columns, read-only transactions, and an adversarial review of every answer |
| 🔌 | [**llm-provider-adapter**](https://github.com/0xHooman/llm-provider-adapter) | One tool-calling interface over Claude, OpenAI and Gemini, with prompt caching, image input, a safe tool loop and fallback models |
| 📣 | [**meta-capi-ctwa**](https://github.com/0xHooman/meta-capi-ctwa) | Meta Conversions API with click-to-WhatsApp attribution, deduplication and part-payment handling, built from real API rejections |
| 💳 | [**razorpay-lite**](https://github.com/0xHooman/razorpay-lite) | A dependency-free Razorpay client whose signature checks never crash and where the server, not the browser, decides "paid" |
| 🚀 | [**docker-ota-deploy**](https://github.com/0xHooman/docker-ota-deploy) | Ships a frontend into a running container in seconds, with guard rails, image snapshots and one-command rollback |
| 🎨 | [**react-ui-bits**](https://github.com/0xHooman/react-ui-bits) | Accessible React + Tailwind components: star rating, status pill, skeletons |

## Tech I work with

**AI & LLM:** agentic AI · function calling · multimodal · context engineering · prompt caching · human-in-the-loop · Text-to-SQL

<p>
  <img src="https://img.shields.io/badge/Anthropic-191919?style=flat&logo=anthropic&logoColor=white" alt="Anthropic"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Groq-F55036?style=flat" alt="Groq"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black" alt="Hugging Face"/>
</p>

**Backend & data**

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white" alt="Prisma"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB"/>
</p>

**Frontend & mobile**

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React%20Native-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React Native"/>
  <img src="https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white" alt="Expo"/>
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
</p>

**Infrastructure & integrations**

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white" alt="Nginx"/>
  <img src="https://img.shields.io/badge/Caddy-1F88C0?style=flat&logo=caddy&logoColor=white" alt="Caddy"/>
  <img src="https://img.shields.io/badge/Cloudflare%20R2-F38020?style=flat&logo=cloudflare&logoColor=white" alt="Cloudflare R2"/>
  <img src="https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=flat&logo=whatsapp&logoColor=white" alt="WhatsApp Cloud API"/>
  <img src="https://img.shields.io/badge/Meta%20CAPI-0866FF?style=flat&logo=meta&logoColor=white" alt="Meta Conversions API"/>
  <img src="https://img.shields.io/badge/Razorpay-0C2451?style=flat&logo=razorpay&logoColor=white" alt="Razorpay"/>
  <img src="https://img.shields.io/badge/Twilio-F22F46?style=flat&logo=twilio&logoColor=white" alt="Twilio"/>
  <img src="https://img.shields.io/badge/ffmpeg-007808?style=flat&logo=ffmpeg&logoColor=white" alt="ffmpeg"/>
</p>

## Experience

- **Founding Engineer / Full-Stack Lead**, Adsdial Private Limited · Feb 2024 – present
- **Junior Software Engineer**, E-ChatBook Production · Nov 2022 – Feb 2024 (hospitality apps; OpenAI customer-service automation)
- **Python Developer Intern**, SSIT Services (hotel booking and guest-service workflows)

**Certifications:** OpenAI Prompt Engineering for Developers · DeepLearning.AI ChatGPT Prompt Engineering · LangChain Bootcamp · Hugging Face Transformers 101

---

<p align="center">
  Open to <b>Applied AI / LLM engineering</b> roles. Reach me on <a href="https://linkedin.com/in/suryanshu-yadav">LinkedIn</a> or by <a href="mailto:suryanshuyadav666@gmail.com">email</a>.
</p>
