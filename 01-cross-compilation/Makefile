
CC = aarch64-buildroot-linux-gnu-gcc

CFLAGS = -Wall -Wextra
LDFLAGS = -Wl,-z,max-page-size=16384

ifndef SRC
$(error SRC is not set)
endif

ifndef TARGET
$(error TARGET is not set)
endif   

all: $(TARGET)

$(TARGET): $(SRC)
	$(CC) $(CFLAGS) $(SRC) $(LDFLAGS) -o $(TARGET)

clean:
	rm -f $(TARGET)

.PHONY: all clean

