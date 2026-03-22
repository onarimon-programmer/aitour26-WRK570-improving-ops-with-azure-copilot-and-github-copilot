# Use the official Python image as the base image
FROM python:3.12.7-alpine

# Set the working directory to /app
WORKDIR /app

# Set the build argument for the app version number
ARG APP_VERSION=0.1.0

# Set runtime environment variables
ENV APP_VERSION=$APP_VERSION \
	PYTHONDONTWRITEBYTECODE=1 \
	PYTHONUNBUFFERED=1

# Create a non-root user for the application
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy the requirements file into the container
COPY requirements.txt ./requirements.txt

# Install the dependencies
RUN python -m pip install --no-cache-dir --disable-pip-version-check -r requirements.txt

# Copy only the runtime application code into the container
COPY --chown=appuser:appgroup main.py ./main.py
COPY --chown=appuser:appgroup routers ./routers

# Expose port 5001 for the FastAPI application
EXPOSE 5001

# Run the application as a non-root user
USER appuser

# Start the FastAPI application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5001"]