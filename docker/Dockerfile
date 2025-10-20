
FROM python:3.11-slim
WORKDIR /app
COPY . /app
RUN pip install --no-cache-dir -e .[dev]
EXPOSE 8100 8601
CMD ["bash", "-lc", "uvicorn sc_drl.app.api_server:app --host 0.0.0.0 --port 8100"]
