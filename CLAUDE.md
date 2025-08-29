# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

InemecTest Web is an intelligent question generation system for operational procedures that uses OpenAI GPT-4 and automated validation. It consists of a React frontend with Vite and a FastAPI Python backend, orchestrated via Docker Compose.

## Development Commands

### Frontend (React + Vite)
```bash
cd frontend
npm run dev          # Start development server
npm run build        # Build for production 
npm run preview      # Preview production build
npm run lint         # Lint check (placeholder)
```

### Backend (FastAPI + Python)
```bash
cd backend
pip install -r requirements.txt
python main.py       # Start development server
```

### Docker Development
```bash
docker-compose build              # Build backend service
docker-compose up -d             # Start in detached mode
docker-compose logs -f           # View logs
docker-compose logs -f backend   # View backend logs
docker-compose ps                # Check container status
docker-compose down -v           # Stop and remove volumes

# Note: Frontend is served through API-FR-deepface Nginx on dicacocu.inemec.com:4500
```

### Debugging Commands
```bash
# Production URLs (domain configuration)
curl https://dicacocu.inemec.com:4500/api/v1/admin/status  # Check backend health
curl https://dicacocu.inemec.com:4500/docs                # API documentation

# Local development URLs
curl http://localhost:8001/api/v1/admin/status  # Check backend health (local)
curl http://localhost:8001/docs                # API documentation (local)
```

## Architecture Overview

### Tech Stack
- **Frontend**: React 18 + Vite + React Router DOM
- **Backend**: FastAPI + Python 3.9+ + Asyncio
- **Storage**: Excel files (openpyxl/pandas) + JSON tracking
- **AI**: OpenAI GPT-4 integration
- **Deployment**: Docker + Docker Compose

### Key Components

#### Backend Structure (`backend/src/`)
- **Main API** (`api.py`): Core REST endpoints for evaluations, procedures, questions
- **Admin Module** (`admin/`): AI-powered question generation system
  - `workflow_engine.py`: Orchestrates the complete generation process
  - `procedure_scanner.py`: Scans and processes DOCX procedure files
  - `question_generator.py`: OpenAI GPT-4 integration for question creation
  - `validators.py`: 4-level validation system (structure, technical, difficulty, clarity)
  - `corrector.py`: Automatic question correction using AI feedback
  - `excel_sync.py`: Excel file synchronization and management
- **Excel Handler** (`excel_handler.py`): Main data persistence layer
- **Models** (`models.py`): Pydantic data models for API validation

#### Frontend Structure (`frontend/src/`)
- **App.jsx**: Main routing configuration
- **Components**: React components for evaluation forms and admin interface
- **Hooks**: Custom React hooks for admin status, polling, workflow progress
- **Pages**: Admin dashboard pages (overview, queue, monitor, config, evaluations)

### Data Flow Architecture

1. **Document Processing**: DOCX files → Scanner → Metadata extraction → Queue
2. **AI Generation**: Queue → GPT-4 Analysis → 5 Questions → JSON format → Validation
3. **Quality Control**: Multi-level validation → Auto-correction → Re-validation → Final storage
4. **Data Persistence**: Excel files + JSON tracking + Admin monitoring

### File Organization

#### Critical Data Files (`backend/data/`)
- `procedures_source/`: Source DOCX procedure files
- `procedimientos_y_preguntas.xlsx`: Main Excel file with procedures and questions
- `resultados_evaluaciones.xlsx`: Evaluation results storage
- `generated_questions.json`: AI-generated questions (API format)
- `question_generation_tracking.json`: Processing state tracking
- `admin_temp/`: Temporary batch processing files

#### Configuration
- **Environment**: Docker Compose handles environment variables
- **OpenAI**: Requires `OPENAI_API_KEY` environment variable
- **Admin Module**: Controlled by `ADMIN_ENABLED=true`

### Key Workflows

#### Question Generation Process
1. Scan `procedures_source/` directory for DOCX files
2. Extract procedure code and version from filename format: `CODE V.VERSION.docx`
3. Analyze document content with GPT-4 specialized prompts
4. Generate 5 multiple-choice questions per procedure
5. Apply 4-level validation system
6. Auto-correct failed questions (up to 2 attempts)
7. Sync to Excel files and update tracking

#### Evaluation Workflow
1. Present randomized questions to users
2. Capture user responses with session mapping
3. Calculate scores against original correct answers
4. Store detailed results in Excel format
5. Provide comprehensive feedback and analytics

## Development Guidelines

### Code Patterns
- **Backend**: Async/await pattern throughout FastAPI
- **Frontend**: Functional React components with hooks
- **Error Handling**: Structured HTTP exceptions with detailed messages
- **Data Validation**: Pydantic models for all API data

### File Naming Conventions
- **Procedure Files**: `CODE V.VERSION.docx` (e.g., `PEP-PRO-1141 V.2.docx`)
- **Batch Files**: `batch_CODE_VERSION_TIMESTAMP_*.json`
- **Component Files**: PascalCase with `.jsx` extension

### Important Notes
- OpenAI API key is required for question generation functionality
- Excel files serve as the primary data store (no traditional database)
- The system maintains session state for question randomization
- Admin module can be disabled via environment variables
- All file paths use forward slashes and are relative to project root

### Common Development Tasks
- **Add new validation rule**: Modify `validators.py` and update validation levels
- **Extend question format**: Update models in both `admin/models.py` and main `models.py`
- **Add new admin endpoint**: Extend `admin/api.py` with proper error handling
- **Modify Excel schema**: Update `excel_handler.py` and sync methods
- **Frontend admin features**: Add to `components/admin/` with corresponding hooks

### Testing and Verification
- Use `/api/v1/admin/status` to verify system health
- Check Docker logs for detailed error information
- Validate Excel file format using built-in validation endpoints
- Monitor workflow progress via admin dashboard real-time updates