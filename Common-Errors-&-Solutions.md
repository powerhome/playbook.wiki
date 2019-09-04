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
This error is most often seen if you try to load [http://localhost:8080](http://localhost:8080) in the browser before webpacker has finished compiling assets.

Make sure to wait for your terminal to display `Compiled Successfully` as the last line before loading in browser window.


#### Solution #2
If you did wait for terminal to display `Compiled Successfully`, but still see the error in your browser...

Open terminal, and scroll up. Do you see a lot of SCSS errors referring to `node-sass` requiring a rebuild or Node Sass could not find a binding?

```bash
# In terminal run the following commands
$ make shell
$ yarn add --force node-sass
$ exit
$ make start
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
$ docker-compose run web yarn add --force node-sass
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
ERROR: Service 'web' failed to build: Error processing tar file(exit status 1): mkdir /usr/local/share/.cache/yarn/v4/npm-babel-plugin-transform-es2015-function-name-6.24.1-834c89853bc36b1af0f3a4c5dbaa94fd8eacaa8b/node_modules/babel-plugin-transform-es2015-function-name: no space left on device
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