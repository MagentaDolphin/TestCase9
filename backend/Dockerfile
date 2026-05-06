FROM python:3.11-slim AS base

WORKDIR /app

COPY app.py .

RUN apt-get update && \
	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends curl && \
	rm -rf /var/lib/apt/lists/*

RUN useradd -m -u 10001 appuser && \
	chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
	CMD curl -f http://localhost:8080/ || exit 1

CMD ["python", "-u", "app.py"]
