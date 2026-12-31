FROM node:26-trixie-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends openjdk-25-jdk-headless \
    && rm -rf /var/lib/apt/lists/* \
    && npm install --global firebase-tools && \
    firebase "setup:emulators:firestore"

RUN mkdir /work
WORKDIR /work

ADD data /work/data


RUN echo 'export PS1="FB-local [\w] \\$ "' >> /root/.bashrc


CMD cd data && firebase emulators:start

