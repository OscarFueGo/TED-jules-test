FROM logstash:9.1.4

# The base image already creates a 'logstash' user.
# We just need to create the necessary directories and ensure the permissions are correct.
RUN mkdir -p /db/sincedb /db/completed && \
    chown -R logstash:logstash /db && \
    chmod 770 /db
