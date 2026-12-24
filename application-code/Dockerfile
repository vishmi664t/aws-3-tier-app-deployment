FROM node:18-bookworm-slim AS build
WORKDIR /app
COPY web-tier/ .
RUN npm install && npm run build

FROM nginx:alpine
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=build /app/build /usr/share/nginx/html   
