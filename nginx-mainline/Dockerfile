FROM nginx:mainline-alpine3.22-slim
EXPOSE 80
STOPSIGNAL SIGQUIT
ENTRYPOINT [ "/docker-entrypoint.sh" ]
CMD [ "nginx", "-g", "daemon off;" ]