ifeq ($(CONFIG),)
$(error CONFIG not set)
endif

all: driver libsdio tools

include config.$(CONFIG).mk

DRIVERTOP := $(shell pwd)

ifeq ($(OSKADIR),)
OSKADIR := $(DRIVERTOP)/../../oska/main
export OSKADIR
endif

# If packaging/ is missing this is a build from released sources, so
# build in-place.
ifeq ($(shell test -d $(DRIVERTOP)/packaging && echo y),y)
BUILDDIR := $(DRIVERTOP)/../builds/$(CONFIG)
else
BUILDDIR := $(DRIVERTOP)
endif

driver: buildtree version modules

libsdio: buildtree
	$(MAKE) -C $(BUILDDIR)/libsdio

tools: buildtree
	$(MAKE) -C $(BUILDDIR)/tools

install: install_driver install_libsdio install_tools post_install_hook

install_libsdio: libsdio
	$(MAKE) -C $(BUILDDIR)/libsdio install

install_driver: driver install_modules

install_tools: tools
	$(MAKE) -C $(BUILDDIR)/tools install

clean: clean_modules clean_tools

clean_tools:
	$(MAKE) -C $(BUILDDIR)/tools clean

buildtree: $(BUILDDIR)

$(BUILDDIR):
	mkdir -p $(BUILDDIR)
	find $(BUILDDIR) -type l -exec rm '{}' ';'
	set -e ; for d in . ; do \
		mkdir -p $(BUILDDIR)/$$d ; \
		( cd $(BUILDDIR)/$$d && $(DRIVERTOP)/scripts/lndir $(DRIVERTOP)/$$d ) ; \
	done

VERSION_H := $(BUILDDIR)/sdio_version.h

version:
	echo "#define SDD_BUILD_DATE \"$$(date +'%d %b %Y %H:%M:%S')\"" > $(VERSION_H)
	echo "#define SDD_BUILDID $$(cat .buildid)" >> $(VERSION_H)
	if [ -d packaging ]; then \
		echo "#define SDD_BUILDID_EXTRA \"*\"" >> $(VERSION_H) ; \
	else \
		echo "#define SDD_BUILDID_EXTRA \"\"" >> $(VERSION_H) ; \
	fi

.PHONY: post_install_hook
