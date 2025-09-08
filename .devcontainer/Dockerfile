FROM mcr.microsoft.com/devcontainers/python:3.11

# Ensure predictable Python behavior
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# Install Python dependencies
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt \
 && rm -rf /root/.cache/pip

# Jupyter kernel registration happens in postCreateCommand

