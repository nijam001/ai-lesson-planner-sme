# Repository: <INSERT_YOUR_REPOSITORY_LINK_HERE> (e.g., https://github.com/yourname/yourproject)

# Build Stage
FROM node:20-alpine

WORKDIR /app

# Copy dependency definitions
# We copy from backend/ because we are building from the root context
COPY backend/package*.json ./

# Install dependencies
RUN npm install --legacy-peer-deps

# Copy source code
COPY backend/ .

# Expose port
EXPOSE 5000

# Start the application
CMD ["npm", "start"]
