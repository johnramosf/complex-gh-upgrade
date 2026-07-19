FROM node:22-alpine AS builder
WORKDIR '/app'
COPY ./package.json ./
RUN npm install
COPY . .
# Add this environment variable right before npm run build
ENV DISABLE_ESLINT_PLUGIN=true
RUN npm run build

FROM nginx:1.30-alpine
EXPOSE 3000
COPY ./nginx/default.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/build /usr/share/nginx/html