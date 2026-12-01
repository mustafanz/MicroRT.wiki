# Examples

## Repository firmware

Run `make examples test-examples` to build and observe both images in simavr. Both examples toggle AVR port B output latches by writing a one to the corresponding `PINB` bit.

- **Blink** registers one task with a 112-byte stack and toggles PB5 every 500 ticks at the default rate. The delay allows idle to run between toggles. [Source](https://github.com/mustafanz/MicroRT/blob/v0.1.0/examples/blink/main.c)
- **Multitasking** registers two instances of the same entry function with separate stacks and arguments. PB5 toggles every 500 ticks and PB4 every 250 ticks by default. The periods are relative delays, rounded up from half and one quarter of the configured ticks per second. [Source](https://github.com/mustafanz/MicroRT/blob/v0.1.0/examples/multitasking/main.c)
- **CPU-bound preemption** is demonstrated by the scheduling fixture. Two workers spin without yielding while the controller delays. The fixture checks that both make progress and receive equal slice counts in the default run. Execute it with `make test-avr`. [Source](https://github.com/mustafanz/MicroRT/blob/v0.1.0/tests/avr/scheduling.c)

For a physical LED, consult the board pinout and use an appropriate series resistor. PB5 drives an onboard LED on some boards. The verification reported here uses simulator GPIO events.

## Build a standalone example

Save a complete example as `app.c` in the source root and build against the default archive. For a custom build, change the Make inputs and application definitions together.

```sh
make
avr-gcc -mmcu=atmega328p -DF_CPU=16000000 -DMRT_TICK_HZ=1000 \
    -DMRT_MAX_TASKS=4 -std=c11 -Os -g -Iinclude \
    -ffunction-sections -fdata-sections app.c build/libmicrort.a \
    -Wl,--gc-sections -o build/app.elf
simavr -m atmega328p -f 16000000 build/app.elf
```

## Single-slot producer and consumer

The producer publishes one byte per iteration. The consumer writes the byte's low bit to PB5. The two semaphores protect the slot's lifetime across preemption. A signal from the producer grants the consumer permission to read, and the consumer releases the slot only after reading.

```c
#include <avr/io.h>
#include "micrort.h"

static mrt_sem_t free_slot;
static mrt_sem_t ready_item;
static volatile uint8_t item;
static uint8_t producer_stack[112];
static uint8_t consumer_stack[112];

static void produce(void *arg)
{
    (void)arg;
    uint8_t next = 0;
    for (;;) {
        (void)mrt_sem_wait(&free_slot);
        item = next++;
        (void)mrt_sem_signal(&ready_item);
        (void)mrt_delay((MRT_TICK_HZ + 1UL) / 2UL);
    }
}

static void consume(void *arg)
{
    (void)arg;
    for (;;) {
        (void)mrt_sem_wait(&ready_item);
        if ((item & 1u) != 0) {
            PORTB |= _BV(PB5);
        } else {
            PORTB &= (uint8_t)~_BV(PB5);
        }
        (void)mrt_sem_signal(&free_slot);
    }
}

int main(void)
{
    DDRB |= _BV(DDB5);
    if (mrt_init() != MRT_OK ||
        mrt_sem_init(&free_slot, 1) != MRT_OK ||
        mrt_sem_init(&ready_item, 0) != MRT_OK ||
        mrt_task_create(produce, 0, producer_stack, sizeof producer_stack, 0) != MRT_OK ||
        mrt_task_create(consume, 0, consumer_stack, sizeof consumer_stack, 0) != MRT_OK) {
        return 1;
    }
    return mrt_start();
}
```

With the default build, save this listing as `app.c`, link it using the command above, then run the GPIO harness. The initial item is zero, so the first observable transition occurs after the initial delay.

```sh
make test-examples
timeout 15s build/sim-run atmega328p 16000000 build/app.elf 24132000 8000000 0
```
