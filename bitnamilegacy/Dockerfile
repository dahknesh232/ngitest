FROM bitnamilegacy/nginx:1.29.1-debian-12-r0


EXPOSE 8080 8443

STOPSIGNAL SIGQUIT
WORKDIR /app
USER 1001
ENTRYPOINT [ "/opt/bitnami/scripts/nginx/entrypoint.sh" ]
CMD [ "/opt/bitnami/scripts/nginx/run.sh" ]