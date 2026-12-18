FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir flask mysql-connector-python
COPY primario/app1.py ./app.py
COPY templates ./templates

CMD ["python", "app.py"]