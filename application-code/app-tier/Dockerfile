FROM node:18-bookworm-slim
RUN apt-get update && apt-get install -y default-mysql-client
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
RUN echo "module.exports = { DB_HOST: process.env.DB_HOST, DB_USER: process.env.DB_USER, DB_PWD: process.env.DB_PASSWORD, DB_DATABASE: 'webappdb' };" > DbConfig.js
EXPOSE 4000
CMD MYSQL_PWD="$DB_PASSWORD" mysql -h "$DB_HOST" -u "$DB_USER" -e "CREATE DATABASE IF NOT EXISTS webappdb; CREATE TABLE IF NOT EXISTS webappdb.transactions (id INT AUTO_INCREMENT PRIMARY KEY, amount DECIMAL(10,2), description VARCHAR(100));" && exec node index.js
