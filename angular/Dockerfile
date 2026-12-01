FROM node:14 AS build
WORKDIR /app

COPY package*.json ./
RUN npm install --no-audit --no-fund

COPY . .
ENV NODE_OPTIONS=--max_old_space_size=2048
RUN npm run build -- --prod

FROM nginx:alpine
COPY --from=build /app/dist/angular /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
