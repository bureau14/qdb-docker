#
# NOTE: THIS DOCKERFILE IS GENERATED VIA "apply-templates.sh"
#
# PLEASE DO NOT EDIT IT DIRECTLY.
#
ARG        BASE
FROM       ${BASE}

# REST 3.13 loads libqdb_api.so at runtime. REST 3.14 links the C API statically.
ADD --chown=${QDB_USER}:${QDB_GROUP} https://download.quasar.ai/quasardb/3.13/3.13.7/api/c/qdb-3.13.7-linux-64bit-core2-c-api.tar.gz /opt/qdb/
ADD --chown=${QDB_USER}:${QDB_GROUP} https://download.quasar.ai/quasardb/3.13/3.13.7/rest/qdb-3.13.7-linux-64bit-rest.tar.gz /opt/qdb/
RUN    cd /opt/qdb                    \
    && find . -name "*.tar.gz" -exec tar -xvzf {} \; \
    && rm -f ./*.tar.gz

COPY docker-wrapper.sh /docker-wrapper.sh

ENTRYPOINT ["/docker-wrapper.sh"]
