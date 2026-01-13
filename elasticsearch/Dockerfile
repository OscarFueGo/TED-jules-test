FROM elasticsearch:9.1.4

# The base image already creates an 'elasticsearch' user, so we don't need to.
# We just need to ensure the permissions are correct for the data directory.
RUN chown -R elasticsearch:elasticsearch /usr/share/elasticsearch/data
