ifeq ($(CONFIG),)
$(error CONFIG not set)
endif

all: driver

include config.$(CONFIG).mk

DRIVERTOP := $(shell pwd)/..

# If packaging/ is missing this is a build from released sources, so
# build in-place.
ifeq ($(shell test -d $(DRIVERTOP)/packaging && echo y),y)
BUILDDIR := $(DRIVERTOP)/../builds/$(CONFIG)
else
BUILDDIR := $(DRIVERTOP)
endif

driver: buildtree modules

install: install_driver post_install_hook

install_driver: driver install_modules

clean: clean_modules

buildtree: $(BUILDDIR)

$(BUILDDIR):
	mkdir -p $(BUILDDIR)
	find $(BUILDDIR) -type l -exec rm '{}' ';'
	set -e ; for d in . ; do \
		mkdir -p $(BUILDDIR)/$$d ; \
		( cd $(BUILDDIR)/$$d && $(DRIVERTOP)/scripts/lndir $(DRIVERTOP)/$$d ) ; \
	done

.PHONY: post_install_hook
