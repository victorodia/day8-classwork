FROM nginx:alpine
WORKDIR /usr/share/nginx/html
COPY index.html ./index.html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

# This Dockerfile sets up a simple Nginx server to serve a static HTML file.