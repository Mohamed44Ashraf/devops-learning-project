
# Python runtime
FROM python:3.12-slim

# Working directory
WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application files
COPY app.py wsgi.py ./

# Create logs directory
RUN mkdir -p /var/log/app

# Application port
EXPOSE 8000

# Run Flask app using Gunicorn
CMD ["sh", "-c", "gunicorn --bind 0.0.0.0:${APP_PORT:-8000} --workers 2 --access-logfile - --error-logfile - wsgi:app"]
