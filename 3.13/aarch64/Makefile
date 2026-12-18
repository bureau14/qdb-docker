#
# NOTE: THIS MAKEFILE IS GENERATED VIA "apply-templates.sh"
#
# PLEASE DO NOT EDIT IT DIRECTLY.
#
SUBDIRS              := $(shell find . -mindepth 1 -maxdepth 1 -type d)
version              := 3.13.7
variant              := aarch64
build-tag            := $(version)-$(variant)
target-base          := base:$(build-tag)
target-qdb           := build-qdb:$(build-tag)
target-qdb-dashboard := build-qdb-dashboard:$(build-tag)
target-qdbsh         := build-qdbsh:$(build-tag)
target-qdb-import    := build-qdb-import:$(build-tag)

build-base:	Dockerfile
	docker build \
                --squash \
		--tag $(target-base) \
		-f Dockerfile \
		.

clean-base:
	docker rmi \
		--force \
                $(target-base)

build:	build-base $(SUBDIRS)

clean-test:
	docker rm --force test-qdb-server test-qdbsh test-qdb-dashboard

clean:  clean-base clean-test $(SUBDIRS)

tag:	$(SUBDIRS)

push:	$(SUBDIRS)

$(SUBDIRS):
	$(MAKE) -C $@ $(MAKECMDGOALS)

test:   clean-test
	docker run --detach --network=host -e QDB_BIND_ADDRESS="127.0.0.1"  --rm --name test-qdb-server $(target-qdb)
	../../scripts/retry.sh 10 docker run --rm --name test-qdbsh --network=host $(target-qdbsh) --command cluster_trim
	@if [ -d qdb-dashboard ]; then \
		docker run --pull=never --detach --network=host -e QDB_URI="qdb://127.0.0.1:2836" --rm --name test-qdb-dashboard $(target-qdb-dashboard) || exit 1; \
		trap 'docker rm --force test-qdb-dashboard > /dev/null 2>&1 || true' EXIT; \
		attempts=0; \
		until docker exec test-qdb-server curl --fail --silent --show-error --output /dev/null \
			-H 'Content-Type: application/json' \
			-H 'Origin: http://localhost:40000' -H 'Referer: http://localhost:40000/' \
			--data-raw '{"username":"anonymous","secret_key":""}' http://localhost:40000/api/login; do \
			attempts=$$((attempts + 1)); \
			[ $$attempts -lt 10 ] || exit 1; \
			sleep 1; \
		done; \
	else \
		echo "No REST image configured for $(build-tag), skipping login test.";\
	fi
	docker rm --force test-qdbsh test-qdb-server

.PHONY: clean build tag test push $(SUBDIRS)
