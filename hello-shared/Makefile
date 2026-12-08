CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall -Wextra -O2
# -Wl,-rpath,'$$ORIGIN' tells the runtime dynamic loader to check the executable's own directory first
LDFLAGS = -L. -Wl,-rpath,'$$ORIGIN'
LDLIBS = -lmessage

TARGET = hello
LIB = libmessage.so

all: $(TARGET) $(LIB)

# 1. Compile shared library object with Position-Independent Code (-fPIC)
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

# 2. Link object into a shared library (-shared)
$(LIB): message.o
	$(CC) -shared $< -o $@

# 3. Compile main application object
main.o: main.c message.h
	$(CC) $(CFLAGS) -c $< -o $@

# 4. Link executable dynamically against libmessage.so (-L. -lmessage)
$(TARGET): main.o $(LIB)
	$(CC) $< $(LDFLAGS) $(LDLIBS) -o $@

clean:
	rm -f $(TARGET) $(LIB) *.o

.PHONY: all clean