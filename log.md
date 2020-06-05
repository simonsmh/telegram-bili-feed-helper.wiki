```
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper2020-06-05 15:57:29,182 - ERROR - An uncaught error was raised while running the promise
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helperTraceback (most recent call last):
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "/usr/local/lib/python3.8/site-packages/telegram/utils/promise.py", line 57, in run
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper self._result = self.pooled_function(*self.args, **self.kwargs)
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "main.py", line 236, in fetch
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper loop.run_until_complete(asyncio.gather(*tasks, loop=loop))
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "/usr/local/lib/python3.8/asyncio/base_events.py", line 616, in run_until_complete
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper return future.result()
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "main.py", line 223, in fetch_queue
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper medias = await asyncio.gather(*tasks)
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "main.py", line 90, in get_media
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper media = BytesIO(await resp.read())
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "/usr/local/lib/python3.8/site-packages/aiohttp/client_reqrep.py", line 973, in read
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper self._body = await self.content.read()
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "/usr/local/lib/python3.8/site-packages/aiohttp/streams.py", line 358, in read
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper block = await self.readany()
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "/usr/local/lib/python3.8/site-packages/aiohttp/streams.py", line 380, in readany
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper await self._wait('readany')
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper File "/usr/local/lib/python3.8/site-packages/aiohttp/streams.py", line 296, in _wait
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helper await waiter
telegram-bili-feed-helper-ff58bc7bf-zjrvztelegram-bili-feed-helperaiohttp.client_exceptions.ClientPayloadError: Response payload is not completed
```