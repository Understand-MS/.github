# Understand-MS

> Empowering people affected by Multiple Sclerosis (MS) through AI-driven tools and services.

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Architecture](#architecture)  
3. [Dependencies](#dependencies)  
4. [Docker & Local Development](#docker--local-development)  
5. [CI/CD Workflows](#cicd-workflows)  
6. [Azure Deployment](#azure-deployment)  
7. [Folder Structure](#folder-structure)  

---

## Project Overview

`understand-ms` is a modular ecosystem designed to provide:

- **API service** – handles chat routes, user management, and integration logic.  
- **RAG service** – (future) retrieval-augmented generation for knowledge and context.  
- **Infrastructure** – provisioned with Terraform, deployable on Azure Container Apps.  

The architecture is **scalable, maintainable, and cloud-ready**, with each service running in its own Docker container.

---

## Architecture

```mermaid
flowchart TD
    UserClient[User Client\n(Mobile/Web)] -->|HTTP/HTTPS| APIService[API Service\nFastAPI + Uvicorn]
    APIService -->|Internal API call| RAGService[RAG Service\nLLM + Vector DB]
    APIService --> Azure[Azure Container Apps Environment]
    RAGService --> Azure
