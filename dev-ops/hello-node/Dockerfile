# Use official Node.js image as the base
FROM node:18

# Create app directory inside container
WORKDIR /app

# Copy package.json and package-lock.json (if exists)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy all files to container
COPY . .

# Expose port 5000
EXPOSE 5000

# Command to run the app
CMD ["npm", "start"]
