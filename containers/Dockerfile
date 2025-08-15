# containers/Dockerfile
FROM mambaorg/micromamba:1.5.10

# --- OCI labels (good for provenance) ---
LABEL org.opencontainers.image.title="teloria" \
      org.opencontainers.image.description="Telomere annotation and assembly QC (tidk/barrnap/gfastats wrapper)" \
      org.opencontainers.image.authors="Yangzi <wangyz.benniao@gmail.com>" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.source="https://github.com/yz42/teloria" \
      org.opencontainers.image.version="0.2.1"

# Ensure automatic env activation in RUN layers
ARG MAMBA_DOCKERFILE_ACTIVATE=1

# Install tools into base env
COPY --chown=$MAMBA_USER:$MAMBA_USER containers/environment.yml /tmp/environment.yml
RUN micromamba install -y -n base -f /tmp/environment.yml && \
    micromamba clean -a -y

# Put conda on PATH and set sane locales
ENV PATH=/opt/conda/bin:$PATH \
    LC_ALL=C.UTF-8 \
    LANG=C.UTF-8

# Copy the CLI into the image
# Build from repo root so this path exists:
#   ./bin/teloria  ->  /usr/local/bin/teloria
COPY --chown=$MAMBA_USER:$MAMBA_USER bin/teloria /usr/local/bin/teloria
RUN chmod +x /usr/local/bin/teloria

# Default working directory
WORKDIR /work

# Important: NO ENTRYPOINT for Nextflow friendliness.
# Users will run either:
#   docker run --rm -v $PWD:/work IMAGE teloria --help
# or Nextflow processes will call `teloria` directly.
