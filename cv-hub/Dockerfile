FROM nginx:alpine
ENV PORT=8080
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
COPY index.html /usr/share/nginx/html/index.html
COPY og.jpg.b64 /tmp/og.jpg.b64
RUN base64 -d /tmp/og.jpg.b64 > /usr/share/nginx/html/og.jpg && rm /tmp/og.jpg.b64
EXPOSE 8080
