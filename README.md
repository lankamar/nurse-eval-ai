# NurseEval AI: evaluación de desempeño de enfermería asistida por un chatbot

**Prototipo para que la evaluación anual del personal de enfermería se haga con una rúbrica explícita, un puntaje calculado igual para todos y un documento firmado y verificable.**

[![Pruebas](https://github.com/lankamar/nurse-eval-ai/actions/workflows/tests.yml/badge.svg?branch=SIMULADOR)](https://github.com/lankamar/nurse-eval-ai/actions/workflows/tests.yml)
[![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-green.svg)](LICENSE)
![Estado](https://img.shields.io/badge/Estado-prototipo-yellow)

## El problema

En un servicio hospitalario, la evaluación de desempeño suele hacerse en papel. Lleva mucho tiempo por persona, depende de cómo cada evaluador interpreta los criterios y deja poco rastro de cómo se llegó a cada nota. Quien es evaluado tampoco tiene una forma simple de ver el detalle y pedir una revisión.

## La propuesta

Un asistente conversacional guía al jefe de sala por los **25 ítems de la rúbrica**: 11 técnicos (cuidado de heridas, administración de medicamentos, control de signos vitales, prevención de infecciones, entre otros) y 14 actitudinales. El sistema calcula el puntaje con la misma fórmula para todos y genera un PDF con código QR para verificarlo.

- **Puntaje:** promedio técnico × 60 % + promedio actitudinal × 40 %, en una escala de 1 a 5.
- **Clasificación:** Insuficiente, Regular, Bueno, Muy Bueno o Excelente.

La rúbrica completa está en [docs/RUBRICA_EVALUACION.md](docs/RUBRICA_EVALUACION.md).

## Qué hay implementado

**Backend** (FastAPI y SQLAlchemy, en `backend/`):
- Registro, inicio de sesión con JWT, renovación de sesión y consulta del usuario. Los usuarios tienen un campo para el segundo factor TOTP.
- Evaluaciones que se crean, se editan y se firman. El cálculo del puntaje y la clasificación están en `app/constants/rubric.py` y `app/api/evaluations.py`.
- Importación del personal desde un CSV. Hay un ejemplo con datos ficticios en `docs/staff_import_example.csv`.
- Generación del PDF con QR (`app/services/pdf_generator.py`).
- Migraciones con Alembic.

**Frontend** (React, Vite y Tailwind, en `frontend/`): pantalla de inicio de sesión, chatbot de evaluación, visor del PDF y panel de administración.

**Pruebas:** la clasificación del puntaje tiene pruebas automáticas que corren en cada cambio.

## Estado y límites

- Es un **prototipo en desarrollo**. Este repositorio no documenta una implementación en producción.
- Parte de lo que describen los documentos de `docs/` es **diseño, todavía no código**: cifrado en reposo, auditoría inmutable, aplicación móvil y despliegue en la nube. Los documentos de planificación (`PROJECT_CHARTER`, `PRD_COMPLETE`, `DEPLOYMENT_PLAN`) se conservan como registro del proceso.
- El chatbot sigue un guion basado en la rúbrica y no usa un modelo de lenguaje externo.
- Usa solo datos de prueba. Antes de cargar datos reales del personal, hace falta cumplir la Ley 25.326 de Protección de Datos Personales y contar con la autorización institucional. El análisis normativo está en [docs/COMPLIANCE_ARGENTINA.md](docs/COMPLIANCE_ARGENTINA.md).

## Cómo probarlo localmente

```bash
# Backend
cd backend
cp .env.example .env
pip install -r requirements.txt
alembic upgrade head
uvicorn main:app --reload

# Frontend, en otra terminal
cd frontend
cp .env.example .env
npm install
npm run dev
```

También hay un `docker-compose.yml` para levantar todo junto.

## Documentación

- [Rúbrica de evaluación](docs/RUBRICA_EVALUACION.md)
- [Especificaciones técnicas](docs/ESPECIFICACIONES_TECNICAS.md)
- [Marco normativo argentino](docs/COMPLIANCE_ARGENTINA.md) y [normativas éticas](docs/NORMATIVAS_ETICAS.md)
- [Guía para desarrolladores](docs/DEVELOPER_GUIDE.md)
- [Auditoría del proyecto, diciembre de 2025](AUDIT_REPORT_20251219.md)

## Autoría

Marcelo Omar Lancry Kamycki (LANKAMAR), Jefe de Enfermería del Hospital de Clínicas «José de San Martín», UBA. Diseño del problema, la rúbrica y los criterios del autor. El código se desarrolló con asistencia de IA (GitHub Copilot).

*Investigación de Marcelo, basada en evidencia y a la espera de la revisión de sus pares.*
