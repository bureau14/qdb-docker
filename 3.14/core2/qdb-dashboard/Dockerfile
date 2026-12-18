#
# NOTE: THIS DOCKERFILE IS GENERATED VIA "apply-templates.sh"
#
# PLEASE DO NOT EDIT IT DIRECTLY.
#
ARG        BASE
FROM       ${BASE}

# REST 3.13 loads libqdb_api.so at runtime. REST 3.14 links the C API statically.
ADD --chown=${QDB_USER}:${QDB_GROUP} https://download.quasar.ai/quasardb/3.14/3.14.4/rest/core2/qdb-3.14.4-linux-amd64-rest.tar.gz /opt/qdb/
RUN    cd /opt/qdb                    \
    && find . -name "*.tar.gz" -exec tar -xvzf {} \; \
    && rm -f ./*.tar.gz

COPY docker-wrapper.sh /docker-wrapper.sh

ENTRYPOINT ["/docker-wrapper.sh"]
