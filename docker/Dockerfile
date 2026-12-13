FROM rhysd/actionlint:1.7.12@sha256:b1934ee5f1c509618f2508e6eb47ee0d3520686341fec936f3b79331f9315667 AS actionlint

FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       clang-21 llvm-21 make python3 python3-yaml git shellcheck ruby ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY --from=actionlint /usr/local/bin/actionlint /usr/local/bin/actionlint
ENV PATH="/usr/lib/llvm-21/bin:${PATH}"
WORKDIR /src
