FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

ENV VITE_API_URL=http://localhost:3000/api

RUN npm run build

EXPOSE 9000

CMD ["npm", "run", "preview"]