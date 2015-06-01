# overview

The feeds website can be set up to display various live data in the browser. See also [live camera data](https://github.com/acfr/snark/wiki/get-started-with-image-data#wiki-live_camera_data).

## backend

`snark-webframes` is a http server which can connect to various data streams and return a snapshot of data in different formats such as: text/plain and image/jpg.

It takes 3 json configuration files:
* robot config: defines raw sensor streams - host, port, data size (bytes) and binary format
* publish config: defines how to consume raw sensor data
* web backend config: defines how to output a sensor frame and its content type

### streaming

Streaming images is supported through the use of websockets. This project uses [websocketd](http://websocketd.com).

The `snark-frames` websocketd endpoint uses the same 3 configuration files above to connect and stream live data.

## frontend

The frontend config specifies which sensor frames to display and how to connect to them. Different backends can be specified to retrieve sensor frames. 

The frontend requires a simple http file server to be installed. It is installed to `<web_root>/feeds` (this path can be configured through the cmake setting `snark_web_frontend_dir` default: `/var/www/html/feeds`). The frontend configuration files should be placed in the directory: `<web_root>/feeds/config`.

# build instructions

    src_dir=~/src/snark
    build_dir=~/build/snark
    mkdir -p $build_dir
    cd $build_dir
    cmake $src_dir
    
    # enable the cmake option snark_build_web
    # enable the cmake option snark_build_web_frontend
    # enable the cmake option snark_build_web_websocket
    # configure the cmake option snark_web_frontend_dir

    make
    sudo make install

# example setup

## backend

/usr/local/etc/example/robot.json

    {
        "ir":
        {
            "address": "localhost",
            "port": 10000,
            "binary": "t,3ui,304128ub",
            "size": 304148
        }
    }

/usr/local/etc/example/publish.json

    {
        "ir":
        {
            "command": "cv-cat --id=3"
        }
    }

/usr/local/etc/example/web.backend.json

    {
        "ir":
        {
            "content-type": "image/jpg",
            "command": "cv-cat 'timestamp;encode=jpg;head=1' --output=no-header"
        }
    }

Start snark-webframes:

    snark-webframes --config=/usr/local/etc/example/web.backend.json --publish-config=/usr/local/etc/example/publish.json --robot-config=/usr/local/etc/example/robot.json --port=7000

### streaming through websocketd

/usr/local/etc/websocketd/snark-frames.json

    {
        "config":
        {
            "backend": "/usr/local/etc/example/web.backend.json",
            "robot": "/usr/local/etc/example/robot.json",
            "publish": "/usr/local/etc/example/publish.json"
        }
    }

Start websocketd:

    sudo service websocketd start

### data stream

Simulate IR feed if required:

    ir_format=$( name-value-get ir/binary < /usr/local/etc/example/robot.json )
    ir_size=$( name-value-get ir/size < /usr/local/etc/example/robot.json )
    ir_port=$( name-value-get ir/port < /usr/local/etc/example/robot.json )
    cat ir.bin | csv-play --binary $ir_format | io-publish --size $ir_size tcp:$ir_port

## frontend

\<web_root>/feeds/config/web.frontend.json

    {
        "host": "http://localhost:7000",
        "ir":
        {
            "type": "image"
        }
    }

\<web_root>/feeds/config/stream.web.frontend.json

    {
        "websocket": "ws://localhost:8888/snark-frames",
        "ir":
        {
            "type": "stream"
        }
    }

## view

Start a simple http server if none is installed:

    cd <web_root>
    sudo python -m SimpleHTTPServer 80

Go to <http://localhost/feeds>.

See also:

* frontend config description: `<source>/web/frontend/readme.txt`
* frontend config example: `<source>/web/frontend/examples/web.frontend.json`

# point clouds

The feeds website also has a page to view point clouds: <http://localhost/feeds/point-cloud.html>.

This page requires `tcp-ws-server` (streams tcp data over websockets) to be running. An init script is provided for this service (`/etc/init.d/tcp-ws-server`).

It has a dependency on [Autobahn|Python](http://autobahn.ws/python/) which can be installed by:

    sudo pip install autobahn[twisted]

The page can be configured to connect to any tcp data stream of points where each point consists of 3 32-bit floats: x,y,z.