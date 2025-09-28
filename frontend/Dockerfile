FROM node:22-alpine

WORKDIR /app

ENV CYPRESS_INSTALL_BINARY=0

COPY package.json .

RUN npm install

EXPOSE 5173

COPY . .

CMD ["npm", "run", "dev"]
