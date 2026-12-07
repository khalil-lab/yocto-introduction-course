CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc

CFLAGS ?= -O2 -Wall -Wextra
CPPFLAGS ?=
LDFLAGS ?=
LDLIBS ?=

LIBRARY := libmessage.so
EXECUTABLE := hello

SOURCES := main.c message.c
HEADER := message.h

.PHONY: all clean

all: $(EXECUTABLE)

$(LIBRARY): message.c $(HEADER)
	$(CC) $(CPPFLAGS) $(CFLAGS) -fPIC -shared \
		$(LDFLAGS) -o $@ message.c $(LDLIBS)

$(EXECUTABLE): main.c $(HEADER) $(LIBRARY)
	$(CC) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) \
		-o $@ main.c -L. -lmessage \
		-Wl,-rpath,'$$ORIGIN' $(LDLIBS)

clean:
	rm -f $(LIBRARY) $(EXECUTABLE)