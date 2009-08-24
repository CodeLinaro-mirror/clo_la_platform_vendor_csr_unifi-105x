CC := $(CROSS_COMPILE)gcc
AR := $(CROSS_COMPILE)ar

CFLAGS  := -Wall -g -O2 -I../include
LDFLAGS := -g
LDLIBS  := -L. -lsdio -lpthread

%.a: %.o
	$(AR) r $@ $^

%.o: %.c
	$(CC) $(CFLAGS) -o $@ -c $<

all: libsdio.a

libsdio.a: libsdio.o libsdio_async.o

libsdio.o: libsdio.c libsdio_internal.h \
		../include/sdioemb/libsdio.h ../include/linux/sdioemb/uif.h

libsdio_async.o: libsdio_async.c libsdio_internal.h \
		../include/sdioemb/libsdio.h ../include/linux/sdioemb/uif.h

install:
	install	-m 0644 -D libsdio.a \
		$(DESTDIR)$(prefix)/lib/libsdio.a
	install -m 0644 -D ../include/sdioemb/sdio.h \
		$(DESTDIR)$(prefix)/include/sdioemb/sdio.h
	install -m 0644 -D ../include/sdioemb/sdio_csr.h \
		$(DESTDIR)$(prefix)/include/sdioemb/sdio_csr.h
	install -m 0644 -D ../include/sdioemb/libsdio.h \
		$(DESTDIR)$(prefix)/include/sdioemb/libsdio.h

clean:
	rm -f *.o libsdio.a
