FROM nginx:alpine

# Copy portfolio site into nginx web root
COPY index.html /usr/share/nginx/html/index.html

# Optional: copy custom nginx config
# COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
