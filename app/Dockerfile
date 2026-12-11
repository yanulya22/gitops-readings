FROM node:20-alpine
LABEL org.opencontainers.image.source="https://github.com/yanulya22/gitops-readings"
WORKDIR /app
COPY package.json ./
COPY server.js ./
ENV PORT=8089
EXPOSE 8089
USER node
CMD ["node", "server.js"]