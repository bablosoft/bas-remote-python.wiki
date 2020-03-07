# Subscribe to script events

This library uses ```pyee``` - port of NodeJS ```EventEmitter``` with some improvements for Python.
You can subscribe to certain events that come from the script. Events can be very different - new messages in the log, notifications about the start and stop of threads and browsers etc. 

To do this, you can add event handler using some options to choose from:
- Add handler using method ```client.once('message_received', callback_function)```.
- Add handler using method ```client.on('message_received', callback_function)```.
- Add handler using methods described above as decorators for functions.

```python
const BasRemoteClient = require('bas-remote-node');

const client = new BasRemoteClient({scriptName: 'TestRemoteControl'});

// Add event handler for log messages.
client.on('messageReceived', ({ type, data }) => {
    // Process only log event
    if (type === 'log') {
        // Retrieve log text.
        const { text } = data;

        // Output text to the console
        console.log(`[Log] - ${text}`);
    }
});

// Add event handler for threads.
client.on('messageReceived', ({ type, data }) => {
    if (type === 'thread_start') {
        console.log('[Thread] - started');
    }
    if (type === 'thread_end') {
        console.log('[Thread] - ended');
    }
});

await client.start();
// Perform any actions here
```
You can also track message sending using ```client.on('message_sent', callback_function)```:
```python
# Add event handler for outgoing messages.
client.on('message_sent', ({ type, data }) => {
    console.log(`Message [${type}]: ${JSON.stringify(data)}`);
});
```