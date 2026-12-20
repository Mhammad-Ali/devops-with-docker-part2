FROM ubuntu:24.04

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y curl

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash - && apt-get install -y nodejs

COPY package*.json ./
RUN npm install

COPY . .

# Baked in at build time: where the browser finds the backend
ENV REACT_APP_BACKEND_URL=http://localhost:8000/api

RUN npm run build

RUN npm install -g serve

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]