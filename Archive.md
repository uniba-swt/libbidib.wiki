This wiki page serves to document some refactored/removed code that, while not used anymore, might be useful in the future.


## Byte-per-byte Flush
Flushing the send buffer byte-per-byte (`bidib_transmission_send.c`):
```
static void bidib_flush_impl(void) {
	if (buffer_index > 0) {
		uint8_t crc = 0;
		bidib_send_delimiter();
		for (size_t i = 0; i < buffer_index; i++) {
			bidib_send_byte(buffer[i]);
			crc = bidib_crc_array[buffer[i] ^ crc];
		}
		bidib_send_byte(crc);
		bidib_send_delimiter();
		// Could be optimized to use end-delimiter of last message also as
		// start-delimiter for next one
		buffer_index = 0;
	}
	syslog_libbidib(LOG_DEBUG, "Cache flushed");
}
```