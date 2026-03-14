# ═══════════════════════════════════════════════════════════════════════════
# Stage 1: Python dependency builder
# ═══════════════════════════════════════════════════════════════════════════
FROM python:3.11-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential gcc curl \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN python -m venv /build/venv && \
    /build/venv/bin/pip install --upgrade pip && \
    /build/venv/bin/pip install -r requirements.txt


# ═══════════════════════════════════════════════════════════════════════════
# Stage 2: Final production image (Playwright base for Chromium)
# ═══════════════════════════════════════════════════════════════════════════
FROM mcr.microsoft.com/playwright/python:v1.44.0-jammy AS production

LABEL maintainer="PeaceShield BD <ops@peaceshield.bd>" \
      version="1.0.0"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/venv/bin:$PATH" \
    PLAYWRIGHT_BROWSERS_PATH=/ms-playwright \
    TRANSFORMERS_CACHE=/app/.model_cache \
    HF_HOME=/app/.model_cache \
    ENVIRONMENT=production

# Non-root user
RUN groupadd --gid 1001 shield && \
    useradd --uid 1001 --gid shield --shell /bin/bash --create-home shield

WORKDIR /app

# Copy Python venv from builder
COPY --from=builder /build/venv /venv

# Install Chromium for Playwright
RUN /venv/bin/playwright install chromium --with-deps

# Copy source
COPY --chown=shield:shield app/ ./app/

# Create required dirs
RUN mkdir -p /app/.model_cache /app/logs && \
    chown -R shield:shield /app

USER shield

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=15s --start-period=120s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# 2 workers optimal for VPS (1 vCPU / 2–4 GB RAM)
CMD ["uvicorn", "app.main:app", \
     "--host", "0.0.0.0", \
     "--port", "8000", \
     "--workers", "2", \
     "--loop", "uvloop", \
     "--http", "httptools", \
     "--log-level", "info", \
     "--proxy-headers"]
