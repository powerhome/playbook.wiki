## ERROR: Missing Manifest error in browser

#### Error:
```ruby
# Error displayed in browser
Description:
Webpacker::Manifest::MissingEntryError at /kits/button
Webpacker can't find main in /home/app/src/lib/../public/packs/manifest.json.
```

![Missing Manifest Error](https://d2rsw2kbemic8w.cloudfront.net/items/112K220w0b1M0k0F1X1B/Image%202019-08-20%20at%2012.53.39%20PM.png)

#### Solution #1
This error is most often seen if you try to load [http://localhost:8089](http://localhost:8089) in the browser before webpacker has finished compiling assets.

Make sure to wait for your terminal to display `Compiled Successfully` as the last line before loading in browser window.


#### Solution #2
If you are waiting for `Compiled Successfully`, but instead see:
```bash
webpacker_1  | bash: line 1:     9 Killed                  ./bin/webpack-dev-server
playbook_webpacker_1 exited with code 137
```
You may need to [increase your docker memory allocation](https://github.com/benweet/stackedit/issues/1177) from the default.  Suggested is to increase to 6GB.

#### Solution #3
If you did wait for terminal to display `Compiled Successfully`, but still see the error in your browser...

Open terminal, and scroll up. Do you see a lot of SCSS errors referring to `node-sass` requiring a rebuild or Node Sass could not find a binding?

```bash
# In terminal run the following commands
$ docker-compose run web npm rebuild node-sass
```

## ERROR: Rebuild Node-Sass error

#### Error:

```bash
# Error displayed in terminal
$ webpacker_1  | Node Sass could not find a binding for your current environment: Linux 64-bit with Node.js 8.x
$ webpacker_1  |
$ webpacker_1  | Found bindings for the following environments:
$ webpacker_1  |   - OS X 64-bit with Node.js 8.x
$ webpacker_1  |
$ webpacker_1  | This usually happens because your environment has changed since running `npm install`.
$ webpacker_1  | Run `npm rebuild node-sass` to download the binding for your current environment.
```

#### Solution: 

```bash
# In terminal run the following commands
$ docker-compose run web npm rebuild node-sass
```

## ERROR: Server Already Running, PID error

#### Solution:

```bash
# In terminal run the following commands
$ make shell
$ rm /home/app/src/spec/dummy/tmp/pids/server.pid
$ exit
$ make start
```

## ERROR: Can't find clean-webpack-plugin or can't find webpack-dev-server

```bash
# Error displayed in terminal
$ webpacker_1  | can't find clean-webpack-plugin
```

```bash
# Error displayed in terminal
$ webpacker_1  | can't find webpack-dev-server
```

#### Solution

```bash
# In terminal run the following commands
$ docker-compose run web yarn
```

## Error: No space left on device

```bash
# Error displayed in terminal
ERROR: Service 'web' failed to build: Error processing (...): no space left on device
```

#### Solution

```bash
# In terminal run the following commands
$ docker system prune
```

```bash
WARNING! This will remove:
        - all stopped containers
        - all networks not used by at least one container
        - all dangling images
        - all dangling build cache
Are you sure you want to continue? [y/N]
```

Type "y" and enter


## ERROR: webpack-dev-server not found

```bash
# Error displayed in terminal
$ webpack-dev-server not found
```

#### Solution

```bash
# In terminal run the following commands
$ yarn && bundle install
```



## Error Corrupted Database
```bash
FATAL:  database files are incompatible with server
DETAIL:  The data directory was initialized by PostgreSQL version 11, which is not compatible with this version 10.6 (Debian 10.6-1.pgdg90+1)
```
![Corrupted Database Error](https://d36przsyicg9u7.cloudfront.net/items/2r1B0T2x3f2B0j430916/Screen%20Shot%202019-09-18%20at%203.02.16%20PM.png)

#### Solution
```bash
docker-compose down —volume
docker volume rm playbook_database
docker-compose up —build
```

Open a new tab and run 
```bash
docker-compose run —rm web bin/rails db:create db:migrate
```



## Application/ Packs responds with 404
![Application Packs 404](https://d36przsyicg9u7.cloudfront.net/items/3K2n0D10461W0Z3U2U41/Screen%20Shot%202019-10-04%20at%2011.46.55%20AM.png?X-CloudApp-Visitor-Id=3179107)

If you already tried removing your node modules, clearing cache, and reinstalling
```
rm -rf node_modules && yarn cache clean
```
 You most likely have a Web-Pack server running that didn't close.

#### Solution
Kill your PIDs runnning on port:3035 

```bash
lsof -wni tcp:3035
kill -9 [PID Number without brackets]
```


## Webpacker cannot create container
```bash
Creating playbook_webpacker_1 ... error

Recreating playbook_web_1     ... done
available

ERROR: for webpacker  Cannot create container for service webpacker: Range of CPUs is from 0.01 to 3.00, as there are only 3 CPUs available
ERROR: Encountered errors while bringing up the project.
make[1]: *** [start] Error 1
make: *** [it] Error 2
```

#### Solution
Run `make stop`, `docker system prune`, then `make it`