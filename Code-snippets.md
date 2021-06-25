Welcome to the nestjs-microservice-pattern wiki!

Sample Code

```javascript
app.listen(() => {
    (app as any).server.channel.addSetup(async function (channel) {
      await Promise.all([
        channel.assertExchange('amq.fanout', 'fanout', {
          durable: true,
        }),
        channel.bindQueue(transportOptions.options.queue, 'amq.fanout'),
      ]);
    });
    console.log('Email microservice is listening');
  });
```