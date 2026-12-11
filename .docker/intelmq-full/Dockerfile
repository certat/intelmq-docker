FROM debian:bullseye-slim
ENV LANG C.UTF-8

ARG BUILD_DATE
ARG VCS_REF
ARG BUILD_VERSION

LABEL maintainer="IntelMQ Team <intelmq-team@cert.at>" \
      org.opencontainers.image.authors="IntelMQ-Team <intelmq-team@cert.at>" \
      org.opencontainers.image.title="intelmq-full" \
      org.opencontainers.image.description="IntelMQ with core & api" \
      org.opencontainers.image.url="https://intelmq.org/" \
      org.opencontainers.image.source="https://github.com/certtools/intelmq.git" \
      org.opencontainers.image.documentation="https://intelmq.readthedocs.io/en/latest/" \
      org.opencontainers.image.vendor="intelmq-team"

# bullseye is EOL
RUN sh -c 'printf "deb http://archive.debian.org/debian bullseye main\\ndeb http://archive.debian.org/debian-security bullseye-security main\\n" > /etc/apt/sources.list' \
    && sh -c 'echo "Acquire::Check-Valid-Until \"false\";" > /etc/apt/apt.conf.d/99archive'

### libfuzzy-dev is used for pydeep
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    sudo \
    gcc \
    rsync \
    ssh \
    python3-pika \
    python3-dev \
    python3-setuptools \
    python3-pip \
    python3-ruamel.yaml \
    python3-bs4 \
    python3-validators \
    python3-lxml \
    python3-xmltodict \
    python3-cerberus \
    python3-requests-mock \
    python3-pytest \
    python3-pytest-cov \
    python3-shodan \
    python3-elasticsearch \
    python3-pymongo \
    libfuzzy-dev \
    && rm -rf /var/lib/apt/lists/*

LABEL org.opencontainers.image.created=$BUILD_DATE \
      org.opencontainers.image.revision=$VCS_REF \
      org.opencontainers.image.version=$BUILD_VERSION

COPY ./intelmq /opt/intelmq
COPY ./intelmq-api /opt/intelmq-api

RUN useradd -d /opt/intelmq -U -s /bin/bash intelmq \
    && adduser intelmq sudo \
    && echo "intelmq ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/intelmq \
    && sudo chown -R intelmq:intelmq /opt/intelmq \
    && mkdir -p /opt/intelmq_persistence \
    && sudo chown -R intelmq:intelmq /opt/intelmq_persistence

### Install IntelMQ
RUN pip3 install url-normalize geolib imbox jinja2 pyasn textx tld time-machine otxv2 pendulum \
    && pip3 install --force pymisp[fileobjects,openioc,virustotal]

RUN cd /opt/intelmq \
    && pip3 install .

RUN cd /opt/intelmq \
    && intelmqsetup

### Install IntelMQ-API
RUN cd /opt/intelmq-api \
    && pip3 install .

ADD entrypoint.sh /opt/entrypoint.sh
RUN chmod +x /opt/entrypoint.sh \
    && chown intelmq:intelmq /opt/entrypoint.sh

WORKDIR /opt

#USER intelmq:intelmq

ENTRYPOINT [ "/opt/entrypoint.sh" ]
