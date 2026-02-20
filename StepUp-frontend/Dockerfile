# ---------- Stage 1: Build Angular ----------
FROM node:18-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build -- --configuration production

# ---------- Stage 2: Serve with nginx ----------
FROM nginx:alpine

# remove default nginx files
RUN rm -rf /usr/share/nginx/html/*

# ✅ correct dist folder for your app
COPY --from=build /app/dist/step-up /usr/share/nginx/html

# SPA routing fix
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
