# NativeGeniI2c

NativeGeniI2c provides serialized seven-bit I2C writes, reads and repeated-start
write/read transactions for UniXNU. Board configuration supplies the GENI engine
and wrapper resources after preparing clocks and pinmux. The controller reads
the firmware protocol and FIFO capability before selecting its transfer method.

The FIFO implementation configures four packed bytes per word, uses the vendor
19.2-MHz timing tables for 100 kHz, 400 kHz and 1 MHz, and handles NACK, bus
protocol errors, arbitration loss and bounded command cancellation/abort.
The CPU polls status during a transaction; the controller does not request a
GIC interrupt or program a DMA descriptor.

When the engine firmware has no FIFO interface, optional board callbacks
provide the same physical SDA/SCL pins as open-drain GPIOs. Line 0 is SDA and
line 1 is SCL. `gpioDriveLow(..., false)` must release a line to input;
`gpioDriveLow(..., true)` must drive only zero. The software host supplies
START, repeated START, ACK/NACK, STOP, clock stretching and initial bus recovery
at a maximum 100 kHz. The board callback changes mux only after ensuring it owns
both pins. A board without those callbacks receives an unsupported result.

For an unclocked engine, `native_geni_i2c_start_gpio` selects the GPIO host
explicitly. The board owns both pins and supplies all three callbacks, zero
register ranges, zero source clock and a 50 or 100 kHz bus limit. The GPIO host
uses a 10 or 5 microsecond half-period respectively. Initialization
releases both lines and requires both to read high. It never maps the engine
or wrapper, pulses a busy bus or issues an I2C command. The board restores
its mux if setup fails. The normal GENI initialization and its fallback
continue to use `native_geni_i2c_start`.

One `NativeGeniI2c` object owns its transaction lock and any boot-lifetime mappings.
Callers must invoke it from thread context. The SM-T733 display board uses this
interface to program MAX77816 on SE10 after enabling its boost supply.

The FIFO path checks the number of words against the command length and
limits the final word to four bytes. A premature write completion cannot
feed the next command. A failed command is reusable only after a fresh
cancel or abort completion, idle status and empty FIFOs. Otherwise the
bus stays offline until the next boot.

On GPIO, invalid pin samples are I/O failures. Only an observed high ACK
bit yields an address or data NACK. A failed repeated START or lost
arbitration leaves both pins released. An unsuccessful STOP supersedes
the transfer result and the error record includes both. No transaction
is retried by the controller. `native_geni_i2c_dump` uses a try-lock to
sample the cached result without a new transfer or register access. The
transaction counter counts FIFO command phases or whole GPIO transfers.

License: BSD-2-Clause-Patent. Source references are listed in NOTICE.
