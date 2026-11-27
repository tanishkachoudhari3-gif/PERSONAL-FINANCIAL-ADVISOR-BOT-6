FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=3000

RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libc6-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py finance_engine.c finance_engine.h ./
COPY migrations ./migrations
COPY static ./static
RUN gcc -O2 -Wall -Wextra -Werror -std=c11 -fPIC -shared finance_engine.c -o finance_engine.so -lm \
    && mkdir -p /app/data

EXPOSE 3000
CMD ["sh", "-c", "waitress-serve --listen=0.0.0.0:${PORT:-3000} app:app"]
