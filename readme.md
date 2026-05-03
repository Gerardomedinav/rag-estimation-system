# 🤖 RAG Estimation System

[![Ruby](https://img.shields.io/badge/Ruby-3.4.4-red.svg)](https://www.ruby-lang.org/)
[![Rails](https://img.shields.io/badge/Rails-8.0.4-red.svg)](https://rubyonrails.org/)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green.svg)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue.svg)](https://www.postgresql.org/)

> **Generador inteligente de estimaciones de software asistido por IA.**

Este proyecto es una plataforma completa que genera estimaciones de esfuerzo, coste y planificación para proyectos tecnológicos a partir de transcripciones de reuniones. Utiliza la arquitectura **RAG (Retrieval-Augmented Generation)** sobre un corpus de presupuestos históricos vectorizados para fundamentar los cálculos en datos reales y no en alucinaciones del modelo.

---

## 🏗 Arquitectura del Sistema (Monorepo)

Este repositorio funciona como un **Monorepo** que consolida dos servicios independientes pero altamente integrados. El objetivo de esta estructura es simplificar el despliegue y mantener el versionado sincronizado.

### 1. Plataforma Web (Frontend & Gestión)
Ubicada en la carpeta `rag-estimation-platform/`.
*   **Rol:** La "cara" del sistema. Interfaz de usuario, gestión de clientes, autenticación y despliegue de resultados.
*   **Stack:** Ruby on Rails 8, Hotwire (Turbo + Stimulus), Tailwind CSS, PostgreSQL.
*   **Background Jobs:** Solid Queue para procesamiento asíncrono.

### 2. Servicio RAG (Backend & Inteligencia Artificial)
Ubicada en la carpeta `rag-estimation-service/`.
*   **Rol:** El "cerebro" del sistema. Se encarga de la vectorización de texto, búsqueda semántica y la interacción directa con OpenAI.
*   **Stack:** Python 3.11+, FastAPI, SQLAlchemy, PostgreSQL con extensión `pgvector`.
*   **Modelos LLM:** OpenAI `text-embedding-3-small` (Embeddings) y `o4-mini` (Generación RAG y razonamiento).

---

## ⚙️ Diagrama de Flujo Rápido

1. **Ingesta:** El usuario sube un presupuesto histórico a la Plataforma Web (Rails).
2. **Vectorización:** Rails envía los datos al Servicio RAG (FastAPI) donde se "trocean" (chunking) y se guardan en vectores matemáticos usando `pgvector`.
3. **Consulta:** El usuario pega las notas o transcripciones de un nuevo cliente.
4. **Recuperación (RAG):** El Servicio RAG busca en milisegundos los 10 presupuestos más parecidos en la base de datos vectorial.
5. **Generación:** Se envía el nuevo proyecto junto con el historial al modelo de OpenAI (`o4-mini`) para generar una propuesta precisa, detallada y presupuestada en base a la experiencia pasada de la empresa.

---

## 🚀 Guía de Instalación Local

Para ejecutar el proyecto de manera local, se recomienda levantar los servicios en el siguiente orden, garantizando que la plataforma web tenga disponible el servicio de IA.

### Requisitos Previos
*   Docker y Docker Compose (Recomendado para manejar PostgreSQL y Pgvector sin conflictos).
*   Ruby 3.4.4
*   Python 3.11+
*   Una API Key de OpenAI válida.

### Paso 1: Configurar el Servicio RAG (El Cerebro)

1. Navega a la carpeta del servicio:
   `cd rag-estimation-service`

2. Configura las variables de entorno:
   `cp .env.example .env`
   > **Importante:** Edita el archivo `.env` recién creado y añade tu `OPENAI_API_KEY`.

3. Levanta el servicio y la base de datos vectorial con Docker:
   `docker compose up --build`
   *El servicio estará corriendo en http://localhost:8000*

### Paso 2: Configurar la Plataforma Web (La Cara)

Abre una nueva pestaña en tu terminal y sigue estos pasos:

1. Navega a la carpeta de la plataforma:
   `cd rag-estimation-platform`

2. Levanta la base de datos de Rails (Correrá en el puerto 5433 para no chocar con FastAPI):
   `docker compose -f docker-compose.dev.yml up db`

3. Instala dependencias y prepara la base de datos:
   `bin/setup`

4. Carga datos de prueba (presupuestos históricos y un usuario demo demo@lidr.co / password123):
   `bin/rails db:seed`

5. Inicia el servidor de desarrollo:
   `bin/dev`
   *La plataforma web estará disponible en http://localhost:3000*

---

## 👨‍💻 Autor

**Gerardo Medina Villalba**  
*Técnico Analista de Sistemas / Backend Developer*  
* [GitHub](https://github.com/Gerardomedinav)

---
*Desarrollado como proyecto de arquitectura LLM y Retrieval-Augmented Generation.*