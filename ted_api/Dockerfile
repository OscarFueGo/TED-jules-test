# Use a more recent and secure Python base image
FROM python:3.12-slim

# Set the working directory
WORKDIR /ted_api

# Create a non-root user
RUN useradd -m -d /home/tedapi -s /bin/bash tedapi

# Copy the requirements file and install dependencies
COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy the application code
COPY . .

# Change the ownership of the application files
RUN chown -R tedapi:tedapi /ted_api

# Switch to the non-root user
USER tedapi
