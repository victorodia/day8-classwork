FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]

# This Dockerfile sets up a Node.js backend application using the official Node.js 18 Alpine image. It installs the necessary dependencies and starts the server on port 3000.