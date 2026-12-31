# EHAZOP Backend Dockerfile

FROM python:3.16-rc-alpine3.24

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Set work directory
WORKDIR /app

# Install system dependencies for WeasyPrint.
#
# `build-essential` is required because some transitive dependencies (e.g.
# brotli, pulled in via weasyprint -> fonttools[woff]) do not yet ship
# prebuilt wheels for this Python version and therefore have to be compiled
# from source during `pip install`.
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpango-1.0-0 \
    libpangocairo-1.0-0 \
    libgdk-pixbuf-2.0-0 \
    libcairo2 \
    libjpeg62-turbo \
    libopenjp2-7 \
    libwebp7 \
    fonts-dejavu-core \
    fonts-liberation \
    fontconfig \
    curl \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY app/ ./app/
COPY alembic/ ./alembic/
COPY alembic.ini .

# Create storage directory
RUN mkdir -p /app/storage

# Create and use non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Run the application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
