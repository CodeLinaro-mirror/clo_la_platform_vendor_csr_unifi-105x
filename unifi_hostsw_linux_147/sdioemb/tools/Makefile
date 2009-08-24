CC := $(CROSS_COMPILE)gcc
AR := $(CROSS_COMPILE)ar

CFLAGS  := -Wall -g -O2 -I../include
LDFLAGS := -g
LDLIBS  := -L../libsdio -lsdio -lpthread

UTILS := \
	sdio-cmd52 		\
	sdio-dump-cis		\
	sdio-freq-ctrl 		\
	sdio-reinsert 		\
	sdio-set-bus-width

all: $(UTILS)

sdio-cmd52: sdio-cmd52.o
	$(CC) $(LDFLAGS) -o $@ $< $(LDLIBS)

sdio-cmd52.o: sdio-cmd52.c ../include/sdioemb/libsdio.h ../include/linux/sdioemb/uif.h
	$(CC) $(CFLAGS) -o $@ -c $<

sdio-dump-cis: sdio-dump-cis.o
	$(CC) $(LDFLAGS) -o $@ $< $(LDLIBS)

sdio-dump-cis.o: sdio-dump-cis.c ../include/sdioemb/libsdio.h ../include/linux/sdioemb/uif.h \
		../include/sdioemb/sdio.h ../include/sdioemb/sdio_cis.h
	$(CC) $(CFLAGS) -o $@ -c $<

sdio-reinsert: sdio-reinsert.o
	$(CC) $(LDFLAGS) -o $@ $< $(LDLIBS)

sdio-reinsert.o: sdio-reinsert.c ../include/sdioemb/libsdio.h ../include/linux/sdioemb/uif.h
	$(CC) $(CFLAGS) -o $@ -c $<

sdio-freq-ctrl: sdio-freq-ctrl.o
	$(CC) $(LDFLAGS) -o $@ $< $(LDLIBS)

sdio-freq-ctrl.o: sdio-freq-ctrl.c ../include/sdioemb/libsdio.h ../include/linux/sdioemb/uif.h
	$(CC) $(CFLAGS) -o $@ -c $<

sdio-set-bus-width: sdio-set-bus-width.o
	$(CC) $(LDFLAGS) -o $@ $< $(LDLIBS)

sdio-set-bus-width.o: sdio-set-bus-width.c ../include/sdioemb/libsdio.h ../include/linux/sdioemb/uif.h
	$(CC) $(CFLAGS) -o $@ -c $<

install:
	install -d $(DESTDIR)$(prefix)/bin
	install sdio-log-decode $(UTILS) \
		$(DESTDIR)$(prefix)/bin

clean:
	rm -f *.o $(UTILS)
