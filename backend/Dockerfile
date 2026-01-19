# Github repo: https://github.com/nijam001/ai-lesson-planner-sme
# take a look at branch: alternativeassesment_alnijam

# Build Stage
FROM node:20-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install --legacy-peer-deps

# Copy source code
COPY . .

# Expose port
EXPOSE 5000

# Start the application
CMD ["npm", "start"]
