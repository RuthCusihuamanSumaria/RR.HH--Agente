# RR.HH--Agente
agente de IA para una agencia de Recursos Humanos que automatiza el proceso de reclutamiento

# 🤖 AI HR Agent — TalentAI Recruiter

## 📌 Descripción General
Sistema completo de agente de IA para una agencia de Recursos Humanos que **automatiza el proceso de reclutamiento**:

- 📄 **Revisión de CVs** — Carga y análisis inteligente de hojas de vida  
- 🎯 **Filtrado de Candidatos** — Evaluación y ranking por idoneidad para el puesto  
- 📧 **Contacto al Candidato** — Generación de correos y mensajes personalizados  
- 📅 **Reserva de Entrevistas** — Agendamiento automatizado con calendario integrado  

---

## 🏗️ Arquitectura del Sistema
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React/Vite)                 │
│  - Dashboard de Reclutador                               │
│  - Upload de CVs / Gestión de Candidatos                 │
│  - Chat con el Agente IA                                 │
│  - Calendario de Entrevistas                             │
└──────────────────────┬──────────────────────────────────┘
│ REST API
┌──────────────────────▼──────────────────────────────────┐
│                    BACKEND (FastAPI)                     │
│  - /api/jobs        → Gestión de puestos                 │
│  - /api/candidates  → CRUD candidatos + CVs              │
│  - /api/analyze     → Análisis IA del CV                 │
│  - /api/filter      → Filtrado y ranking                 │
│  - /api/contact     → Envío de notificaciones            │
│  - /api/interviews  → Agendamiento                       │
│  - /api/chat        → Chat con el agente                 │
└──────────────────────┬──────────────────────────────────┘
│
┌──────────────┼──────────────┐
▼              ▼              ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│ SQLite   │  │ Gemini   │  │ Local    │
│ Database │  │ AI API   │  │ SMTP/    │
│          │  │ (LLM)    │  │ Email    │
└──────────┘  └──────────┘  └──────────┘
---

## ⚙️ Stack Tecnológico

| Capa          | Tecnología               | Propósito                        |
|---------------|--------------------------|----------------------------------|
| Frontend      | React + Vite + CSS       | UI del reclutador                |
| Backend       | FastAPI (Python)         | API REST del agente              |
| Base de datos | SQLite + SQLAlchemy      | Persistencia de datos            |
| IA / LLM      | Google Gemini API        | Análisis de CVs y chat           |
| PDF Parser    | PyMuPDF / pdfplumber     | Extracción de texto de CVs       |
| Email         | smtplib (Python)         | Contacto a candidatos            |
| Deploy        | Docker + Docker Compose  | Contenedores unificados          |
| CI/CD         | GitHub Actions           | Pipeline automatizado            |

---

## 📂 Estructura de Archivos
RR.HH--Agente/
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
├── .github/workflows/ci.yml
│
├── backend/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models/
│   ├── routers/
│   ├── services/
│   └── uploads/
│
└── frontend/
├── index.html
└── src/
├── components/
└── pages/

---

## 🔄 Flujo del Agente IA

1. **CV PDF subido**  
2. `cv_parser.py` → extracción de texto  
3. `ai_service.py` → análisis con Gemini (skills, experiencia, formación, score)  
4. **Filtrado** → candidatos con score ≥ umbral  
5. `email_service.py` → correo personalizado al candidato  
6. `scheduler.py` → reserva de entrevista  
7. **Dashboard actualizado en tiempo real**

---

## 🚀 Deployment

### Local (desarrollo)
```bash
git clone https://github.com/tu-usuario/RR.HH--Agente
cd RR.HH--Agente
cp .env.example .env    # configurar GEMINI_API_KEY, SMTP, etc.
docker-compose up --build
Frontend: http://localhost:5173

Backend:  http://localhost:8000/docs

Producción (Railway / Render / VPS)
Docker Compose para VPS

Variables de entorno en panel del proveedor

GitHub Actions para CI/CD automático

GEMINI_API_KEY=your_gemini_api_key_here
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
DB_PATH=./data/hr_agent.db
CORS_ORIGINS=http://localhost:5173

Verificación
Automated Tests
pytest backend/tests/ — Tests de API y servicios

npm test — Tests de componentes React

Manual Verification
Subir un PDF de CV y verificar análisis IA

Revisar ranking de candidatos por score

Confirmar envío de email de contacto

Verificar agendamiento en calendario

Probar chat conversacional con el agente



