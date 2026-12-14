FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY *.py ./

# Student database and profile pictures live in /app/data, which is mounted as a volume.
ENV STUDENT_DB_PATH=/app/data/students.sqlite3 \
    STUDENT_UPLOAD_DIR=/app/data/uploads/profile_pictures

RUN useradd --system --no-create-home appuser && mkdir -p /app/data && chown -R appuser /app
USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)" || exit 1

# --no-proxy-headers: client IPs are resolved only by our own TRUSTED_PROXY_COUNT logic.
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--no-proxy-headers"]
