
CC = aarch64-buildroot-linux-gnu-gcc

CFLAGS = -Wall -Wextra
PICFLAGS = -fPIC
LDFLAGS = -Wl,-z,max-page-size=16384

TARGET = hello
LIBRARY = libmessage.so


all: ${TARGET} ${LIBRARY}

# compile shared library source
message.o : message.c message.h
	${CC} $(CFLAGS) $(PICFLAGS) -c message.c -o message.o

#build shared library
$(LIBRARY): message.o 
	$(CC) -shared $(LDFLAGS) -o $(LIBRARY) message.o

#compile application
main.o: main.c message.h
	$(CC)  $(CFLAGS) -c main.c -o main.o

#link application against the shred library
$(TARGET): main.o $(LIBRARY)
	$(CC) $(LDFLAGS) -o $(TARGET) main.o -L. -lmessage \
			-Wl,-rpath,'$$ORIGIN'


clean:
	rm -f $(TARGET) $(LIBRARY) *.o


.PHONY: all clean

