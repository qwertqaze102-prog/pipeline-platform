FROM python:3.15-alpine
WORKDIR /app
COPY app.py .
CMD ["python", "-c", "from app import health; print(health())"]
