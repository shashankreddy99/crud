#Stage 1

FROM python:3.11-alpine AS builder

WORKDIR /app

RUN apk add --no-cache gcc musl-dev libpq-dev

COPY requirements.txt .

RUN pip install --user --no-cache-dir -r requirements.txt

#Stage 

FROM python:3.11-alpine

WORKDIR /app

# Copy installed packages from builder
COPY --from=builder /root/.local /root/.local

# Copy app code
COPY . .

# Make sure PATH includes pip-installed packages
ENV PATH=/root/.local/bin:$PATH

EXPOSE 3000

CMD ["python", "app.py"]
