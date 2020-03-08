# Subscribe to script events

This library uses ```pyee``` - port of NodeJS ```EventEmitter``` with some improvements for Python.
You can subscribe to certain events that come from the script. Events can be very different - new messages in the log, notifications about the start and stop of threads and browsers etc. 

To do this, you can add event handler using some options to choose from:
- Add handler using method ```client.once('message_received', callback_function)``` (One-time handler).
- Add handler using method ```client.on('message_received', callback_function)``` (Default handler).
- Add handler using methods described above as decorators for functions.

Take a look at the example:
```python
import asyncio

from bas_remote import BasRemoteClient, Options


async def main():
    client = BasRemoteClient(Options(script_name='TestRemoteControl'))

    def callback1(message):
        # Retrieve log text.
        text = message.data
        # Process only log event.
        if message.type_ == 'log':
            # Output text to the console.
            print(f'[Log] - {text}')

    # Add event handler for log messages.
    client.on('message_received', callback1)

    def callback2(message):
        if message.type_ == 'thread_start':
            print('[Thread] - started')
        if message.type_ == 'thread_end':
            print('[Thread] - ended')

    # Add event handler for threads.
    client.on('message_received', callback2)

    await client.start()
    # Perform any actions here.
    await client.close()


if __name__ == '__main__':
    event_loop = asyncio.get_event_loop()
    event_loop.run_until_complete(main())
```
You can also track message sending using ```client.on('message_sent', callback_function)```:
```python
# Add event handler for outgoing messages.
def callback(message):
    print(f'Message [{message.type_}]: {message.data}')
client.on('message_sent', callback)
```