# The published image is multi-arch (amd64, arm64), so the add-on builds from it
# instead of from a Home Assistant base image. renovate: keep in sync with the
# version in config.yaml.
FROM ghcr.io/fclairamb/solidping:0.65.0

# The Supervisor mounts the add-on's /data owned by root; the image's nonroot
# user could not write the SQLite database there.
USER 0:0

ENV SP_DB_TYPE=sqlite \
    SP_DB_DIR=/data \
    SP_FILESTORAGE_LOCAL_ROOT=/data/files
