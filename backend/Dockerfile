# o contexto do build e a raiz do repositorio
FROM node:20-alpine AS frontend
WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ .
# VITE_API_URL vazia: o frontend chama a API no mesmo endereco
RUN VITE_API_URL= npm run build

FROM python:3.12-slim
WORKDIR /app
COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY backend/app.py backend/carregar.py ./
COPY --from=frontend /app/dist ./static
EXPOSE 5000
CMD ["gunicorn", "--workers=1", "--threads=8", "--timeout", "15", "-b", "0.0.0.0:5000", "app:app"]
