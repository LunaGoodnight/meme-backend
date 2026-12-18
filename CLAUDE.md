# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

**Local Development:**
```bash
# Run the application locally
dotnet run --project MemeService/MemeService.csproj

# Build the project
dotnet build MemeService/MemeService.csproj

# Create and apply database migrations
dotnet ef migrations add <MigrationName> --project MemeService
dotnet ef database update --project MemeService
```

**Docker Development:**
```bash
# Run with Docker Compose (includes MySQL database)
docker compose up --build

# Access API at http://localhost:5001
# MySQL accessible at localhost:3307
```

## Architecture Overview

This is a .NET 9 ASP.NET Core Web API for meme image CRUD operations with the following key components:

**Data Layer:**
- Entity Framework Core with MySQL via Pomelo provider
- `MemeContext` handles database operations for the `Meme` entity
- Database connection configured through `ConnectionStrings:DefaultConnection` in appsettings

**API Layer:**
- RESTful API with `MemesController` providing full CRUD operations
- Routes follow `/api/memes` pattern with standard HTTP verbs
- Model validation using DataAnnotations on the `Meme` model

**External Services:**
- AWS S3 integration for image storage (configured for DigitalOcean Spaces)
- S3 credentials and service URL configured via `AWS` section in appsettings

**Key Configuration:**
- Database connection string format: `server=host;database=MemeDB;user=username;password=password`
- AWS S3 configuration includes AccessKey, SecretKey, and ServiceURL
- Docker Compose provides complete development environment with MySQL

**Model Structure:**
The `Meme` entity includes validation for ImageUrl (required, valid URL, max 2000 chars) and Keywords (max 10 items).

## Important Notes

- Entity Framework is configured to use MySQL Server version 8.0.21
- Docker Compose uses different database credentials than local development
- S3 client is configured for DigitalOcean Spaces with force path style enabled
- Application runs on ports 5073 (HTTP) and 7205 (HTTPS) in development, port 5001 in Docker

## Luna 規則（2026-12-18，AI 必讀）

1. **大檔案放 Spaces**：影片、圖片、音檔等媒體檔案一律放 DigitalOcean Spaces bucket `cute33`，不要放 VPS 本機 disk；資料庫裡的連結用 Spaces URL，不要用本機連結（api.*/本機路徑）。
2. **短劇不上小說**：短劇只上唱秋短劇頁（novel.vividcats.org/zht/dramas），永遠不要上成小說或小說章節；既有短劇小說頁保持未發布。
3. **GA 統整一個**：Google Analytics 只用統整資源 `G-BVEHLK2T7L`，新站/改站都用這個，不要新開 GA 資源或帳號。
4. **手機遊戲 UI 極簡**：中央不要有字/UI 擋住遊戲畫面；提示與任務收進小圓按鈕、點了才展開；HUD 貼邊縮小，大部分畫面留給遊戲本體。
5. **部署方式**：GitHub Actions build → GHCR → VPS pull，不要在 VPS 上 build 重型 image；改伺服器前先備份、改後驗證；計畫性維護要事前在遊戲內公告。
