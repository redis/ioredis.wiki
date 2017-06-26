## Parser
ioredis supports two parsers, "hiredis" and "javascript".

1. hiredis: [hiredis](https://github.com/redis/hiredis/issues/421) is a native C module that is used by redis-cli. It's very fast and stable. To use hiredis as the parser, install "hiredis" module in your project (`npm install hiredis`) and ioredis will use it by default.

  However since it's a binary addons, it requires compilation which can fail if no c++ compiler is installed on the host system.
  
  What's more, hiredis has a [limitation](https://github.com/redis/hiredis/issues/421) on the depth (<= 7) of the replies, and a fatal error would be caused if the depth reaches the limitation. That should not be a problem for the Redis builtin commands, however if you are using lua scripts, you should pay attention to this limitation:

  ```javascript
  var redis = new Redis();
  redis.defineCommand('nested', {
    numberOfKeys: 0,
    lua: 'return {{{{{{{{{"nested array"}}}}}}}}}'
  })
  redis.nested() // causing a fatal error
  ```

  In this case, you may use the javascript parser to parse the nested lua replies.

2. javascript: javascript parser is a built-in parser, so you don't need to install any dependencies to use it. It'll be used if hiredis module is not installed or it's specified explicitly:

  ```javascript
  var redis = new Redis({ parser: 'javascript' });
  ```

  Thanks to the V8 engine, javascript parser is almost as fast as hiredis parser in many cases. However, when it comes to large replies, javascript parser will be very slow. It may block your application when fetching a list with two million members using `lrange` command which shouldn't be a problem for hiredis parser.

## dropBufferSupport option

**Update** ioredis v3 uses a faster JavaScript parser and drop the support of hiredis, so you don't need to set this option if you're using v3. 😆 

ioredis gives every command a binary version (`getBuffer` for `get`) to let user deal with binary replies easier. When you are using the javascript parser, both non-binary methods and binary methods are efficient.

However, if you are using the hiredis parser, it will cause more memory to pass buffers between the native module and your JavaScript code, which is not GC friendly.

So ioredis support `dropBufferSupport` option since v2.0.0. By default it's disabled. When it's enabled, ioredis will force the parser to return strings instead of buffers. However, that means all binary methods will not work anymore. You will get an error when using them:

```javascript
var redis = new Redis({ dropBufferSupport: true });
redis.getBuffer('foo', function (err) {
  // err will be "*Buffer methods are not available..."
});
```

If you are using the hiredis parser, it's highly recommended to enable this option. Create another instance with `dropBufferSupport` disabled for other commands that you want to return binary instead of string:

```javascript
var redis = new Redis({ dropBufferSupport: true });
var redisBinary = new Redis();
redis.get('foo', function (err, res) {
  // `res` is a string
});
redisBinary.getBuffer('foo', function (err, res) {
  // `res` is a buffer
});
```

Here's a benchmark result:

```
                      SET foo bar
         104,224 op/s » javascript parser + dropBufferSupport: true
         109,902 op/s » javascript parser
         112,765 op/s » hiredis parser + dropBufferSupport: true
          90,053 op/s » hiredis parser

                      LRANGE foo 0 99
          17,649 op/s » javascript parser + dropBufferSupport: true
          12,615 op/s » javascript parser
          29,876 op/s » hiredis parser + dropBufferSupport: true
           6,637 op/s » hiredis parser
``` 

You can run `npm run bench` to get the result yourself.