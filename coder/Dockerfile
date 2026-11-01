FROM alpine/k8s:1.34.13

RUN apk add --no-cache \
        openssh-client \
        shadow \
        && rm -rf /var/cache/apk/*
 
ARG USER=coder
ARG UID=1000
ARG GID=1000

RUN addgroup -g ${GID} ${USER} \
    && adduser -D -u ${UID} -G ${USER} -s /bin/bash -h /home/${USER} ${USER} \
    && mkdir -p /home/${USER} \
    && chown -R ${USER}:${USER} /home/${USER}

ENV USER=${USER} \
    LOGNAME=${USER} \
    HOME=/home/${USER} \
    SHELL=/bin/bash \
    PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

RUN cp -a /etc/skel/. /home/${USER}/ || true \
    && chown -R ${USER}:${USER} /home/${USER}

USER ${USER}
WORKDIR /home/${USER}

CMD ["/bin/bash"]
