[Sumber Artikel](https://nickjanetakis.com/blog/docker-tip-27-setting-a-password-on-redis-without-a-custom-config)

Here’s how you would normally use the official Redis image:
```
  redis:
    image: 'redis:4-alpine'
    ports:
      - '6379:6379'
```
And here’s all you need to change to set a custom password:
```
  redis:
    image: 'redis:4-alpine'
    command: redis-server --requirepass yourpassword
    ports:
      - '6379:6379'
```

login ke redis-server dengan password

```
 redis-cli -h nominatim.aerogpstrack.com -p 6379 -a xxxxx
xxxx adalah password
```